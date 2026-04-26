# reCamera Hardware Notes

Confirmed specifications for the Seeed Studio reCamera platform as used in the Mood Mirror project. Verified against Seeed Studio official wiki and third-party sources (April 2026).

---

## Key Clarification

> **The reCamera does NOT use a Grove Vision AI V2 module.** These are two entirely separate Seeed Studio product lines.
>
> - **Grove Vision AI V2** — MCU-based AI accelerator stick (Himax WiseEye2), plugs into Grove/XIAO ecosystems, no Linux OS, very limited compute.
> - **reCamera** — standalone Linux-based AI camera system with SG2002 RISC-V SoC, 1 TOPS NPU, Node-RED, and YOLO11 pre-installed.
>
> For the Mood Mirror use case, the reCamera is the correct and significantly more capable platform.

---

## reCamera Core Specifications

| Spec | Detail |
|---|---|
| Processor | SOPHGO SG2002 (also referred to as SG200X) |
| Architecture | RISC-V SoC |
| AI Performance | 1 TOPS (INT8) on-device NPU |
| CPU | Dual-core + MCU with 8KB SRAM |
| OS | reCamera OS (Linux buildroot, custom RISC-V optimised) |
| Form Factor | 40mm × 40mm |
| Pre-installed Framework | Ultralytics YOLO11n |
| Flow Engine | Node-RED (on-device) |
| Video Encoding | H.264 / H.265, HDR, 3D noise reduction |
| Preview Resolution | 720p (up to 2K pipeline support) |

---

## Modular Board Architecture

The reCamera is split into three interchangeable boards:

### Core Board
| Component | Detail |
|---|---|
| Processor | SG2002 RISC-V SoC |
| Storage | 8GB eMMC (C1_2002) / 64GB eMMC (C1_2002w) |
| Wireless | Wi-Fi + BLE on C1_2002w variant; absent on C1_2002 |

### Sensor Board
| Sensor | Type | Resolution |
|---|---|---|
| OV5647 (S1) | Rolling shutter | 5MP @ 30FPS |
| IMX335 (S2) | Sony, rolling shutter | 5MP |
| SC130GS (S3) | SmartSens, global shutter | 1MP |
| GC2053 | CMOS (HQ PoE variant) | 2MP, 1/2.9-inch |

> **Note:** For the Mood Mirror restaurant entry use case, the **OV5647 (5MP)** sensor is the recommended choice for face detection range and resolution. The SC130GS global shutter is better for fast-moving subjects but lower resolution.

### Base Board Options
| Variant | Connectivity |
|---|---|
| Standard | USB Type-C, UART, microSD, Ethernet |
| B2 | Vertical-mount USB Type-C |
| B3_POE | PoE Ethernet (802.3af), drops USB + microSD |

---

## AI Framework Support

| Framework | Status |
|---|---|
| Ultralytics YOLO11n | Pre-installed, 4 models available via Node-RED |
| TensorFlow | Supported |
| PyTorch | Supported |
| ONNX (via SOPHGO SDK) | For INT8 quantisation to SG2002 NPU format |

---

## Connectivity for Mood Mirror Pipeline

| Interface | Use in Mood Mirror |
|---|---|
| Wi-Fi (C1_2002w) | MQTT publish to Home Assistant broker |
| Ethernet / PoE (B3_POE) | Wired alternative — preferred for reliability in restaurant |
| Node-RED (on-device) | Flow-based processing and MQTT publish logic |
| UART / GPIO | Potential trigger for ePaper display or RGB lighting |
| Microphone | Available — potential future use for audio mood cues |
| Speaker | Available — potential for TTS staff alerts |

---

## Pricing (as of launch)

| Variant | Price (USD) |
|---|---|
| C1_2002 (no Wi-Fi, 8GB eMMC) | ~$34.90 |
| C1_2002w (Wi-Fi/BLE, 64GB eMMC) | ~$54.90 |

---

## References

- Seeed Studio Wiki — Hardware and Specs: https://wiki.seeedstudio.com/recamera_hardware_and_specs/
- Seeed Studio GitHub (OSHW): https://github.com/Seeed-Studio/OSHW-reCamera-Series
- Ultralytics Integration Guide: https://docs.ultralytics.com/integrations/seeedstudio-recamera/
- CNX Software review: https://www.cnx-software.com/2024/08/27/recamera-modular-ai-camera-features-sg2002-risc-v-ai-soc-supports-interchangeable-image-sensors-and-baseboards/
- Hackster.io overview: https://www.hackster.io/news/seeed-studio-s-recamera-is-a-modular-edge-ai-smart-camera-powered-by-sophgo-s-sg2002-0c68986121d0

---

*See also: [Model Notes](../models/model_notes.md) · [Decision Matrix](../demographics/decision_matrix.md)*
