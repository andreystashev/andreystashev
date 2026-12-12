# Project guide

A guide to my public repositories, grouped by what you can explore or run. Each project's README is the starting point for setup, dependencies, validation, and current limitations.

## Applications and backend services

| Repository | What to explore | Scope and starting point |
| --- | --- | --- |
| [Scenario Runner](https://github.com/andreystashev/scenario-runner) | A browser dashboard for reusable Bash workflows, workspace variables, and process tracking. | Local application for macOS/Linux with optional Docker execution. Start with the [usage guide](https://github.com/andreystashev/scenario-runner/blob/main/docs/usage.md). |
| [Sensor Data Manager](https://github.com/andreystashev/sensor-data-manager) | S3/MinIO dataset browsing, category downloads, Parquet trimming, and metadata recovery. | FastAPI/React application with a synthetic Docker demo. Read the [data format](https://github.com/andreystashev/sensor-data-manager/blob/main/docs/data-format.md); demo JSON payloads are not playable ROS2 CDR recordings. |
| [Trading Robot](https://github.com/andreystashev/trading-robot) | Backtests, paper trading, and T-Invest Sandbox execution experiments. | Research application with live trading disabled. See the [architecture](https://github.com/andreystashev/trading-robot/blob/main/docs/architecture.md) and [usage guide](https://github.com/andreystashev/trading-robot/blob/main/docs/usage.md). Detailed guides are in Russian. |
| [Video Language Manager](https://github.com/andreystashev/video-language-manager) | Media downloads and English vocabulary extraction with IPA pronunciation and Russian translations. | Tkinter prototype using Whisper, FFmpeg, and external translation services. |

## Desktop and embedded device communication

| Repository | Focus | Scope |
| --- | --- | --- |
| [Device Control Hub](https://github.com/andreystashev/device-control-hub) | TCP, UDP, and serial telemetry; charts, maps, recording, and playback. | C++/Qt integration prototype requiring compatible devices and custom packets. |
| [Serial Port Commander](https://github.com/andreystashev/serial-port-commander) | Send file-management commands and inspect binary device replies. | Qt prototype using a custom serial protocol; requires matching firmware. |
| [SSH XML Manager](https://github.com/andreystashev/ssh-xml-manager) | Download, inspect, compare, and update remote XML configuration files. | Qt prototype using OpenSSH SCP; connection settings are configured in source. |
| [STM32 Card Logger](https://github.com/andreystashev/stm32-card-logger) | Log framed UART commands to an SD card using SPI and FatFs. | STM32F103C8T6 firmware prototype; board wiring, toolchain setup, and physical validation are required. |

## Research and coursework

| Repository | Contents | Context |
| --- | --- | --- |
| [Local Estimates Lighting](https://github.com/andreystashev/local-estimates-lighting) | Illumination experiments, numerical comparisons, denoising, and a thesis report. | Master's thesis prototypes in Python, C++, and MATLAB. Numerical models and rendering backends have separate assumptions and dependencies. |

## Games and VR releases

| Repository | What is public | Status |
| --- | --- | --- |
| [Hitman: Blood Money VR](https://github.com/andreystashev/hitman-blood-money-vr) | MIT-licensed source, installers, and player guides. | Beta. See [releases](https://github.com/andreystashev/hitman-blood-money-vr/releases) and [installation](https://github.com/andreystashev/hitman-blood-money-vr/blob/main/INSTALLATION.md). |
| [Kane & Lynch VR](https://github.com/andreystashev/kane-lynch-vr) | Public source, installer and portable downloads, and player guides. | See [releases](https://github.com/andreystashev/kane-lynch-vr/releases). |
| [Kane & Lynch 2 VR](https://github.com/andreystashev/kane-lynch2-vr-showcase) | Downloads, setup instructions, and controls. | See [releases](https://github.com/andreystashev/kane-lynch2-vr-showcase/releases). |
| [Hitman: Contracts VR](https://github.com/andreystashev/hitman-contracts-vr-showcase) | Installers, setup instructions, controls, and support information. | Experimental review releases. See [releases](https://github.com/andreystashev/hitman-contracts-vr-showcase/releases) and [controls](https://github.com/andreystashev/hitman-contracts-vr-showcase/blob/main/CONTROLS.md). |
| [Hitman 2: Silent Assassin VR](https://github.com/andreystashev/hitman-2-silent-assassin-vr-showcase) | Installers, setup instructions, controls, and support information. | Experimental alpha preview. See [releases](https://github.com/andreystashev/hitman-2-silent-assassin-vr-showcase/releases) and [known issues](https://github.com/andreystashev/hitman-2-silent-assassin-vr-showcase/blob/main/KNOWN-ISSUES.md). |
| [Honor in Law](https://github.com/andreystashev/honor-in-law) | Editable Ren'Py scripts and assets for a Russian-language visual novel with three genre-parody chapters. | Source project; no verified packaged release or current engine compatibility. |

Each adaptation requires the corresponding original game. The release pages list the available builds and compatibility notes.

## Archived examples

- [Big Data Applied Problems](https://github.com/andreystashev/big-data-applied-problems) — Boyer–Moore string search in Scala, with tests and a reference implementation.
- [Dialogue Service API](https://github.com/andreystashev/dialogue-service-api) — FastAPI coursework with authentication, queued jobs, and request history.
- [UDP Transmission](https://github.com/andreystashev/udp-transmission) — C++/Qt telemetry sender and receiver demo.

[Back to profile](README.md)
