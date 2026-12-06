# OWN Jetson Monitoring and GPU Frequency Tools

This directory contains lightweight utilities used by the OWN prototype to monitor NVIDIA Jetson devices and set a GPU frequency. The scripts are intended to be run on the Jetson device itself. They provide monitoring and actuation primitives; they do not implement the complete split fine-tuning pipeline or the online OWN scheduler.

## Contents

| File | Purpose | Target platform |
|---|---|---|
| `Jetson_AGX_Orin_monitor.py` | Starts `tegrastats` once and exposes parsed power, temperature, and GPU-frequency measurements through `get_jetson_stats()`. | Jetson AGX Orin |
| `Jetson_Orin_NX_monitor.py` | Runs `tegrastats`, reads one output line, parses selected GPU/temperature/power fields, then stops the process. | Jetson Orin NX |
| `Jetson_Orin_NX_monitor_voltage.py` | Reads two voltage inputs from the configured `hwmon` sysfs directory. | Jetson Orin NX; requires checking the device's hwmon mapping |
| `Set_GPU_freq.py` | Sets the Jetson Orin NX GPU maximum frequency by writing the requested MHz value, converted to Hz, to a devfreq sysfs node. | Jetson Orin NX with the configured sysfs path |

## Requirements

- NVIDIA Jetson device with NVIDIA's `tegrastats` utility available for the monitoring scripts.
- Python 3. The scripts use the system Python installed with the Jetson software image.
- `pexpect` for `Jetson_AGX_Orin_monitor.py` and `Jetson_Orin_NX_monitor.py`:

  ```bash
  python3 -m pip install pexpect
  ```

- `sudo` access for operations that read privileged telemetry or write GPU configuration.
- The NVIDIA Jetson device tree, JetPack version, and power mode must expose the expected telemetry labels and sysfs nodes. Paths and supported frequencies can differ between devices and software releases.

## Important: credentials before publishing

The scripts currently contain hard-coded sudo password values (`"password"` and `"123"`). Treat these as placeholders and do not replace them with a real account password before committing or uploading the files. If a real password has ever been inserted, remove it from the source and repository history before publishing, and rotate that password.

For deployment, prefer configuring a narrowly scoped `sudoers` rule for the required command or sysfs helper, or use an interactive authentication mechanism. Do not store account credentials in source code. The AGX Orin monitor includes an example comment for allowing passwordless execution of `/usr/bin/tegrastats`; review local security policy before applying such a rule.

## 1. Monitor Jetson AGX Orin

`Jetson_AGX_Orin_monitor.py` maintains a single `tegrastats` subprocess while the Python process is alive. It requests a sample every 500 ms by default. `get_jetson_stats()` reads the next line, parses recognized fields, and returns a dictionary. If the subprocess stops or returns an empty line, the function attempts to restart it. An `atexit` handler terminates the subprocess when the Python process exits.

Run the built-in ten-sample demonstration:

```bash
python3 Jetson_AGX_Orin_monitor.py
```

The returned dictionary can include:

- `timestamp`
- `gpu_freq_min (MHz)` and `gpu_freq_max (MHz)` parsed from `GR3D_FREQ`
- GPU, CPU, SOC, board, and diode temperatures when the corresponding labels appear in `tegrastats`
- `power_VDD_GPU_SOC (mW)`, `power_VDD_CPU_CV (mW)`, and `power_VIN_SYS_5V0 (mW)` when reported

To use it from another Python program, import `get_jetson_stats()` and call it during training to collect samples. The calling program is responsible for synchronizing samples with training events and calculating per-epoch energy. This script reports instantaneous telemetry; it does not integrate power over time.

The main settings are near the top of the file: `INTERVAL_MS`, `USE_SUDO`, `USE_STDBUF`, `USE_SUDO_PASSWORD`, and the executable paths for `sudo`, `stdbuf`, and `tegrastats`. Set the interval and authentication mode for the target device. The configured password value must remain a non-secret placeholder in any public copy.

## 2. Monitor Jetson Orin NX

`Jetson_Orin_NX_monitor.py` starts `sudo tegrastats --interval 500`, reads a line, parses the available fields, and terminates the subprocess. Run its one-sample demonstration with:

```bash
python3 Jetson_Orin_NX_monitor.py
```

It returns a dictionary that may contain:

- `timestamp`
- `gpu_freq_min (MHz)`
- `temp_GPU (°C)`
- `power_VDD_CPU_GPU_CV (mW)`
- `power_VDD_IN (mW)`
- `power_VDD_SOC (mW)`

Import and call `get_jetson_stats()` to collect individual readings from another program. This implementation starts and stops `tegrastats` on every call, unlike the persistent AGX Orin monitor. It therefore has additional process-start overhead and should be sampled at a suitable rate. The script currently contains a placeholder sudo password in its authentication branch; do not put a real password into a public source file.

## 3. Read Jetson Orin NX voltage inputs

`Jetson_Orin_NX_monitor_voltage.py` reads two voltage values and returns them in millivolts:

- `voltage_in1 (mV)` from `/sys/class/hwmon/hwmon3/in1_input`
- `voltage_in2 (mV)` from `/sys/class/hwmon/hwmon3/in2_input`

Run the one-reading demonstration with:

```bash
python3 Jetson_Orin_NX_monitor_voltage.py
```

The main block prints `voltage_in1 (mV)`. For programmatic use, import and call `get_jetson_voltage()`, which returns a dictionary containing both inputs and a timestamp. A failed read is reported and the corresponding value is set to `None`.

Before using this script on a different Jetson image, identify the correct `hwmon` device and input channels. The hard-coded `hwmon3` number is not guaranteed to remain stable across boots, kernels, or device configurations. The script uses `sudo -S cat` and currently includes a placeholder password; replace this authentication design before deployment, not with a real password committed to GitHub.

## 4. Set the Jetson Orin NX GPU maximum frequency

`Set_GPU_freq.py` converts `TARGET_FREQ_MHZ` to Hz and writes it to:

```text
/sys/devices/17000000.ga10b/devfreq/17000000.ga10b/max_freq
```

The default requested value is 502 MHz. To change it, edit `TARGET_FREQ_MHZ` in the configuration section, then run:

```bash
python3 Set_GPU_freq.py
```

The script prints whether the write succeeded and exits with status `0` on success or `2` on failure. Its function `set_gpu_max_freq(freq_mhz, timeout=8.0, verbose=False)` can also be imported and called by a scheduler at the beginning of each training epoch.

This script changes the GPU **maximum** frequency limit; it does not read or verify the current frequency, and it does not confirm that the requested value is supported by the active power mode. Before running it, verify the sysfs path and the device's supported operating points. The configured path is specific to the target Orin NX setup and may not work on AGX Orin or on a different JetPack/device-tree configuration. The current implementation passes a placeholder sudo password through standard input and should not be published with real credentials.

## Suggested integration with OWN

1. Run the monitoring and control utilities on the Jetson device that performs the device-side fine-tuning. The edge server does not need these Jetson-specific tools.
2. Import the appropriate monitor function for the device. Call it around training events and associate each reading with a timestamp or epoch identifier.
3. Use the frequency scheduler to select a supported GPU frequency, then call `set_gpu_max_freq()` before the corresponding epoch starts.
4. Continue collecting telemetry while the epoch runs. Integrate measured power over the epoch duration in the training/measurement controller to estimate energy; the monitoring scripts themselves do not calculate energy consumption.
5. Keep the model split, HTTP activation/gradient exchange, LoRA training, batch-size policy, and online frequency-selection logic in the corresponding training/controller code. Those components are not included in these four utility scripts.

In the paper's testbed, the edge server uses four NVIDIA A100 GPUs, while Jetson Orin NX 16 GB and Jetson AGX Orin 64 GB devices run the device-side workload. The described software environment is Python 3.11 and PyTorch 2.6. The reported thermal thresholds are 85 °C for Orin NX and 80 °C for AGX Orin, with temperature margins of 3 °C and 5 °C, respectively. These are experimental settings, not values enforced by the utility scripts; configure thermal policy in the batch-size/training controller.

## Troubleshooting

- **`tegrastats` is not found:** check that the Jetson software image provides it and update `TEGRAS_BIN` in `Jetson_AGX_Orin_monitor.py` if it is installed outside `PATH` and `/usr/bin`.
- **Sudo authentication fails:** run the relevant command manually to confirm permissions. Configure the intended authentication policy without embedding a real password in source code.
- **Telemetry fields are missing:** `tegrastats` output varies by hardware/software version. Check the raw output and adjust the regular expressions for the labels on the device.
- **Voltage reads fail:** rediscover the appropriate `/sys/class/hwmon` device and channel names; do not assume `hwmon3` is stable.
- **GPU frequency write fails:** verify the sysfs path, permissions, active `nvpmodel` power mode, and supported frequency values. The script does not verify the resulting current frequency.

## Safety and operational notes

GPU frequency changes and sustained fine-tuning workloads can increase temperature and power draw. Test the tools with a short run, monitor temperature, and use a thermal policy appropriate for the device. The monitoring scripts expose measurements for a controller; they do not themselves prevent overheating or guarantee that a requested clock is applied.
