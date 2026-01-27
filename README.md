# HP OMEN 15-ek0xxx Hackintosh (macOS 13 Ventura)

这是一个针对 **惠普暗影精灵 6 (HP OMEN Laptop 15-ek0xxx)** 的黑苹果 OpenCore 配置项目。目前已基本满足日常办公使用。

![image-20260122200212998](img/image-20260122200212998.png)

## 💻 硬件配置

| 组件             | 型号                                   | 状态                              |
| :--------------- | :------------------------------------- | :-------------------------------- |
| **处理器 (CPU)** | Intel Core i5-10300H (Comet Lake)      | ✅ 正常                            |
| **核显 (iGPU)**  | Intel UHD Graphics 630 (1GB)           | ✅ 驱动正常，支持硬解              |
| **独显 (dGPU)**  | NVIDIA GeForce RTX 2060                | ❌ 无法驱动 (macOS 不支持，已屏蔽) |
| **内存 (RAM)**   | 32GB DDR4 3200MHz (16GB + 16GB)        | ✅ 正常识别                        |
| **声卡 (Audio)** | Realtek High Definition Audio (ALC245) | ⚠️ 输出正常 / 输入待优化           |
| **网卡 (Wi-Fi)** | Intel Wi-Fi 6 AX201 160MHz             | ✅ 正常                            |
| **蓝牙 (BT)**    | Intel Bluetooth                        | ✅ 正常                            |
| **电池 (Battery)**| 电池管理                               | ✅ 已驱动                          |
| **以太网**       | Realtek Gaming GbE Family Controller   | ✅ 正常                            |
| **硬盘**         | KIOXIA 512GB + Samsung 970 EVO 500GB   | ✅ 正常 (支持 NVMe)                |

## ✅ 工作状态 (What's working)

* **Wi-Fi & 蓝牙**：连接稳定，支持基础蓝牙设备连接。
* **USB 接口**：所有 USB Type-A 接口均已正常工作。
* **Type-C 接口**：数据传输正常。
* **音频输出**：内置扬声器和 3.5mm 耳机接口输出正常。
* **键盘 & 触摸板**：支持多指手势及系统快捷键调节。
* **电池**：已正常驱动，可识别电量百分比及充电状态。
* **睡眠/唤醒**：睡眠与唤醒功能正常，已添加以下 ACPI 补丁：
  - `SSDT-EXT3-WakeScreen-PowerAdapter.aml` - 电源适配器唤醒屏幕支持
  - `SSDT-GPRW.aml` - GPRW 补丁
  - `SSDT-NDGP_OFF.aml` - 独显关闭补丁
  - `SSDT-PTSWAKTTS.aml` - 睡眠唤醒补丁

## ❌ 不工作或存在问题 (Known Issues)

* **音频输入 (Internal Mic)**：内置麦克风暂时无法识别。
* **隔空投送 (AirDrop)**：受限于 Intel 原装网卡硬件，无法开启原生 AirDrop。
* **独显 (RTX 2060)**：已通过屏蔽处理以节省电量并减少发热。
* **视频输出**：HDMI/DP 接口因直连独显，在 macOS 下暂不可用。

## 📅 下一步计划

- [ ] 优化音频输入：测试不同的声卡 Layout ID。