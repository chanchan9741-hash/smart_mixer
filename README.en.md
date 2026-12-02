<p align="right">
  <a href="./README.md">🇰🇷 한국어</a> | <b>🇺🇸 English</b> | <a href="./README.ja.md">🇯🇵 日本語</a>
</p>

# Smart Audio Mixer — C++17 & Meta HTDemucs Hybrid System

> **A hybrid 5-channel real-time audio mixing system combining a pure C++17 DSP/WASAPI/Win32 GUI core, zero-heap STM32H743 embedded firmware (155.055 KB static SRAM), and Meta HTDemucs AI 4-stem separation.**

![C++17](https://img.shields.io/badge/C%2B%2B-17-00599C?logo=cplusplus&logoColor=white)
![STM32H743](https://img.shields.io/badge/MCU-STM32H743VIT6_(Cortex--M7)-03234B?logo=stmicroelectronics&logoColor=white)
![Zero Heap](https://img.shields.io/badge/SRAM-Zero--Heap_155KB-2E7D32)
![Audio](https://img.shields.io/badge/Audio-WASAPI_Low_Latency-6A1B9A)
![PyTorch](https://img.shields.io/badge/AI-Meta_HTDemucs_(PyTorch)-EE4C2C?logo=pytorch&logoColor=white)

---

## 1. System Architecture (C++17 Core + STM32H743 HIL + Python HTDemucs)

```mermaid
flowchart LR
    Mic["Mic / Line Input & Audio Files (MP3/WAV/FLAC/M4A)"] -->|"Media Foundation / WASAPI Capture"| Host["PC Host Console (smart_mixer_gui.exe · C++17)"]
    Host -->|"Background 4-Stem Separation"| Demucs["Meta HTDemucs AI Runner (scripts/demucs_runner.py)"]
    Demucs -->|"Synced Vocal · Beat · Inst Stems"| Host
    Host <-->|"USB VCP (115200bps) or UDP HIL Loopback"| Mcu["STM32H743VIT6 Onboard Firmware / Simulator (Zero-Heap 155KB SRAM)"]
    Mcu -->|"Radix-2 FFT AFS · 3-Band EQ · LUFS · STFT · 128x64 OLED"| Out["Virtual Speaker / Low-Latency WASAPI Output"]
```

---

## 2. Hardware (STM32) vs. PC Host Partitioning

| Role | Target | Responsibilities |
| :--- | :--- | :--- |
| **Embedded Firmware**<br>(`stm32_firmware/` & `hardware_sim_gui.exe`) | **STM32H743VIT6** (Cortex-M7)<br>**155.055 KB** static SRAM (Zero-Heap) | • I2S audio DMA buffering (`StaticRingBuffer`), 5-channel gain-ramp mixer, 3-band EQ<br>• Real-time onboard **AFS feedback suppression** (1024-pt Radix-2 FFT + up to 8 notch filters)<br>• **Loudness match** (ITU-R BS.1770 K-weighting LUFS + `-0.5 dBFS` peak limiter) & standalone 50% OLA STFT separation<br>• 12-bit ADC EMA smoothing (`alpha=0.3`), `25ms` switch debounce / `600ms` long-press, 128×64 OLED framebuffer |
| **PC Host Software**<br>(`cpp/` + `scripts/`) | **Windows PC**<br>(WASAPI + PyTorch) | • **Meta HTDemucs** (`htdemucs`) AI stem separation (`demucs_runner.py`)<br>• Media Foundation decoding & synchronized 3-way stem playback (`_ai_vocal/beat/inst.wav`)<br>• Low-latency WASAPI capture/render & 60 FPS Win32 GDI spectrum console<br>• Bidirectional USB VCP sync (`--com COMx`) or UDP HIL loopback (`hardware_ipc.hpp`) |

---

## 3. Specification Implementation (`S-FR-1` ~ `S-FR-7`)

| ID | Feature | Source Files | Technical Details |
| :--- | :--- | :--- | :--- |
| **S-FR-1** | Buffering & 5-Ch Mixing | [ring_buffer.hpp](cpp/include/ring_buffer.hpp), [mixer.hpp](cpp/include/mixer.hpp), [wasapi_capture.hpp](cpp/include/wasapi_capture.hpp), [wasapi_render.hpp](cpp/include/wasapi_render.hpp) | Thread-safe circular ring buffer, `EVENTCALLBACK` WASAPI rendering (`< 20ms`), independent 5-channel control |
| **S-FR-2** | Sensor Input Mapping | [controller_mapper.hpp](cpp/include/controller_mapper.hpp), [serial_port.hpp](cpp/include/serial_port.hpp), [hardware_ipc.hpp](cpp/include/hardware_ipc.hpp) | ADC EMA smoothing (`alpha=0.3`), log-scale dB fader mapping (`-60dB` to `+6dB`), USB VCP & UDP HIL sync |
| **S-FR-3** | Auto Feedback Suppression | [afs.hpp](cpp/include/afs.hpp), [biquad.hpp](cpp/include/biquad.hpp) | 1024-pt Cooley-Tukey Radix-2 FFT, `12dB` prominence + `persistence=3`, up to 8 notch filters (`Q=12.0`, `-18dB`) |
| **S-FR-4** | AI & Real-Time Stem Split | [demucs_runner.py](scripts/demucs_runner.py), [audio_file_player.hpp](cpp/include/audio_file_player.hpp), [stem_separator.hpp](cpp/include/stem_separator.hpp) | Background Meta HTDemucs 3-way stems + 50% Overlap-Add (sqrt-Hann COLA) real-time C++ STFT separator |
| **S-FR-5** | Loudness Matching | [loudness.hpp](cpp/include/loudness.hpp) | ITU-R BS.1770 K-weighting LUFS (`-14.0 LUFS` default), anti-pumping EMA smoothing, `-0.5 dBFS` peak limiter |
| **S-FR-6** | UI & OLED Rendering | [ui_renderer.hpp](cpp/include/ui_renderer.hpp), [gui_window.hpp](cpp/include/gui_window.hpp) | 60 FPS Win32 GDI double-buffered 16-band FFT spectrum, 5-ch VU meters, 128×64 SSD1306 OLED bitmap buffer |
| **S-FR-7** | Stability & Anti-Pop | [debouncer.hpp](cpp/include/debouncer.hpp), [mixer.hpp](cpp/include/mixer.hpp) | `25ms` switch debouncing, `600ms` long-press detection, per-sample linear gain ramping |

---

## 4. Problem Solving Highlights (STAR)

### Case 1. Zero-Heap Static SRAM DSP & Onboard Feedback Suppression on STM32H743
- **S (Situation):** Live 5-channel mixing requires suppressing microphone howling and fader/switch pop noise without jitter, while dynamic heap allocation (`malloc`/`new`) inside a `1MB` SRAM MCU risks fragmentation and missed audio DMA deadlines.
- **T (Task):** Fit the entire 5-channel mixer, FFT-based AFS, LUFS metering/limiting, 3-band EQ, 50% OLA STFT, and OLED rendering inside a **Zero-Heap static SRAM footprint**.
- **A (Action):** Implemented fixed-size `StaticRingBuffer`, 1024-point Radix-2 FFT + persistence-checked 8-notch dynamic assignment, per-sample linear gain ramps, and `25ms`/`600ms` tactile switch debouncing in [embedded_dsp.hpp](stm32_firmware/embedded_dsp.hpp) and PC C++ DSP headers.
- **R (Result):** Contained the complete onboard MCU DSP within **`155.055 KB` static SRAM (Zero-Heap)**, backed by an 8-module PC unit test suite ([test_main.cpp](cpp/tests/test_main.cpp)), a 6-case STM32 firmware test suite ([test_firmware.cpp](stm32_firmware/test_firmware.cpp)), and an ARM Cortex-M7 cross-compile target (`make arm`).

### Case 2. HW/SW Partitioning & HIL Simulation for AI Stem Separation (HTDemucs)
- **S (Situation):** PyTorch-based Meta `HTDemucs` cannot run on an MCU due to compute/memory scale, yet firmware DSP, tactile controls, and routing still needed full verification even without physical STM32 hardware attached.
- **T (Task):** Partition AI inference onto the PC host and real-time DSP onto the MCU while supporting identical firmware execution over both physical USB VCP and a virtual Hardware-in-the-Loop (HIL) simulator.
- **A (Action):** Assigned audio decoding, background `HTDemucs` stem separation (`demucs_runner.py`), and WASAPI routing to `smart_mixer_gui.exe`, and embedded the actual `Stm32MixerFirmware` class into `hardware_sim_gui.exe` synced via UDP loopback ([hardware_ipc.hpp](cpp/include/hardware_ipc.hpp)) or USB VCP (`--com COMx`, `115200 bps`).
- **R (Result):** Delivered seamless dual-mode operation where both real STM32 boards and two-window HIL simulation mix PC AI stems (`Vocal/Beat/Inst`) with hardware mic input (`CH 3`) in real time.

---

## 5. Build, Run & Unit Tests

```cmd
cd cpp
build.bat
```
- **Physical STM32 Board:** `.\smart_mixer_gui.exe --com COM3`
- **HIL Simulator Mode (2 Windows):** `start .\hardware_sim_gui.exe` + `start .\smart_mixer_gui.exe`
- **Unit Tests:** `.\test_suite.exe` (PC) and `cd ..\stm32_firmware && make test` / `make arm` (STM32)
