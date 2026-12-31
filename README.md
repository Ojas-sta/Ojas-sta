### Ojas Singh — Embedded Systems, Edge AI & Full-Stack Builder

Student engineer building deterministic microcontroller firmware, hardware-protocol drivers, containerized edge vision pipelines, and robotics software systems.

#### Upstream Open-Source Contributions

- **[betaflight/betaflight#16254](https://github.com/betaflight/betaflight/pull/16254)** *(Merged, Dec 2026)* — Fix SITL IMU mutex initialization during startup (`8028d13`).

#### Pinned Builds

| Repository | Domain | Verified Engineering Proof |
| :--- | :--- | :--- |
| [LFR-RRC-Noida](https://github.com/Ojas-sta/LFR-RRC-Noida) | STM32 Real-Time Firmware | Dual-core raw-C control engine: 1250 Hz (800 µs) loop on Core 1, zero heap allocation, 16-ch mux ADC, 20 kHz PWM, live Core 0 Wi-Fi/NVS tuning. |
| [DPSI_TinkerTek](https://github.com/Ojas-sta/DPSI_TinkerTek) | Hardware Reverse Engineering | MIT-licensed open drivers & I2C register maps (`0x0F`, `0x57`, `0x6F`, `0x3C`) for s4s ICRobot, ICBricks, ESP32-S3, and Arduino Uno R4 WiFi. |
| [autoguard-dms](https://github.com/Ojas-sta/autoguard-dms) | Edge Computer Vision | Shared HAL across macOS, ARM64/AMD64 Docker, and Raspberry Pi 4B; 478-pt MediaPipe FaceLandmarker + SolvePnP head pose, 71/71 unit tests passing. |
| [WheelStampFly-M5](https://github.com/Ojas-sta/WheelStampFly-M5) | Aerial Robotics / Flight Stack | Custom ESP32-S3 brushless drone avionics replacing STM32 FC: BMI270, BMP280, BMM150, PMW3901 optical flow, STP23L LiDAR, VL53L3CX ToF, Betaflight GUI. |
| [WorldXD](https://github.com/Ojas-sta/WorldXD) | Robotics Simulation / World Models | Meta JEPA-WMS + DINOv2 ViT-S/14 (`384-dim` latent) CEM planner + analytical IK on Apple Silicon MPS (`fp16`, <3.5 GB) with ROS 2 Humble/Iron & RViz2. |
| [SpaceSync](https://github.com/Ojas-sta/SpaceSync) | Full-Stack Web & Multimodal AI | Next.js 14 + Supabase lab inventory & check-out station with Gemini/OpenRouter vision ID, SSE live stream, and ISO/IEC 7810 ID-1 barcode print engine. |

#### Core Stack

- **Firmware / Hardware:** C, C++, MicroPython, PlatformIO, ESP-IDF, FreeRTOS, ESP32 / ESP32-S3, Renesas RA4M1, I2C/SPI/UART, PWM, RS485/register-map reverse engineering, sensor fusion (IMU, LiDAR, ToF, optical flow).
- **Edge AI / Robotics:** Python, PyTorch (Apple MPS), OpenCV, MediaPipe, Kendryte K210 (YOLOv2), Meta JEPA-WMS / DINOv2, ROS 2 (Humble/Iron), RViz2, MuJoCo, analytical IK, Docker ARM64/AMD64.
- **Web / Infra:** TypeScript, JavaScript, Next.js (App Router), React, Tailwind CSS, Three.js / R3F, Server-Sent Events (SSE), Supabase (PostgreSQL), Vercel, Cloudflare Pages, Firebase.

#### Links & Contact

- LinkedIn: [linkedin.com/in/ojas-sta](https://linkedin.com/in/ojas-sta)
- Email: [ojasctc@gmail.com](mailto:ojasctc@gmail.com)
