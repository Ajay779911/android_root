# Android Root Tool

A Python script to automate rooting of Android devices using various exploits based on the kernel version.

## Features

- **Automatic Kernel Detection**: Identifies the device's kernel version to select the appropriate exploit.
- **Dirty Pipe (CVE-2022-0847)**: Supports devices with Kernel 5.8+.
- **CVE-2019-2215**: Supports older devices with Kernel 3.18, 4.4, 4.9.
- **Automated Workflow**: Handles downloading, pushing, compiling (if needed), and executing the exploit.

## Usage

1.  Ensure you have `adb` installed and your device is connected with USB Debugging enabled.
2.  Run the script:
    ```bash
    python3 android_root.py
    ```

## Requirements

- Python 3
- ADB (Android Debug Bridge)
- `curl` and `git` installed on the host machine.
- An Android device (obviously).

## Disclaimer

This tool is for educational and research purposes only. Rooting your device may void your warranty and can potentially brick your device. Use at your own risk.
