## Overview
This repository provides an OpenCore-based Hackintosh configuration for the **HP OMEN Laptop 15-ek0xxx**. It is currently stable for daily use on **macOS 13 Ventura**.

![image-20260122200212998](img/image-20260122200212998.png)

## Status

| Component        | Status                                                       |
| :--------------- | :----------------------------------------------------------- |
| **CPU**          | Intel Core i5-10300H (Comet Lake) - Fully Working            |
| **Graphics**     | Intel UHD 630 (Internal) - Working w/ Metal Support; RTX 2060 - Disabled |
| **Connectivity** | Wi-Fi 6 (AX201) & Bluetooth - Working                        |
| **Ports**        | USB Type-A & Type-C (Data) - Working                         |
| **Audio**        | Output (Speakers/Jack) - Working; Mic Input - Issues         |
| **Peripherals**  | Keyboard & Trackpad (I2C) - Working with Gestures            |
| **Battery**      | ❌ Not working (Currently under debugging)                    |

## Known Issues
* **AirDrop**: Not supported on Intel wireless hardware.
* **Battery Status**: Battery percentage and charging status are not recognized yet.
* **Video Out**: HDMI/DP ports are likely wired to the dGPU and will not work.