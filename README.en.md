<p align="right">
  <a href="./README.md">🇰🇷 한국어</a> | <b>🇺🇸 English</b> | <a href="./README.ja.md">🇯🇵 日本語</a>
</p>

# Smart Audio Mixer — C++17 Real-Time DSP & HTDemucs Hybrid System

A hybrid real-time 5-channel audio mixing platform combining a **zero-heap C++17 embedded DSP firmware** for **NUCLEO-G474RE (`STM32G474RET6`)**, a **Win32 WASAPI desktop host & Hardware-in-the-Loop (HIL) board simulator**, and a **Meta HTDemucs AI 3-way stem separation pipeline**.

## Highlights
- **SW/HW Partitioning**: Heavy neural stem separation (`htdemucs`) runs on PC (`scripts/demucs_runner.py`), while real-time mixing, AFS feedback suppression, 3-band EQ, LUFS loudness matching, STFT separation, ADC smoothing, GPIO debouncing, and 128×64 OLED rendering run inside the **Zero-Heap STM32 firmware** (`stm32_firmware/`).
- **Verified Firmware Budget**: Fits comfortably inside **NUCLEO-G474RE 128 KB SRAM** using **`74,808 bytes` (`73.055 KB`) static SRAM and `0 bytes` heap**.
- **HIL Simulator (`hardware_sim_gui.exe`)**: Embeds the exact same `Stm32MixerFirmware` class alongside virtual mic/howling injection, OLED display, rotary encoder, tact switches, and UDP loopback streaming to `smart_mixer_gui.exe`.

## STAR Case Study — Zero-Heap Firmware Port (−52.9% SRAM)
- **Situation**: The original `STM32H743VIT6` firmware prototype used **155.055 KB** static SRAM, exceeding the **128 KB** limit (`96 KB Main + 32 KB CCM`) of the target **NUCLEO-G474RE (`STM32G474RET6`)**.
- **Task**: Keep zero dynamic heap allocation and preserve every DSP feature (1024-pt Radix-2 FFT AFS with up to 8 notch filters, 5-ch mixer, 3-band EQ, LUFS + `-0.5 dBFS` limiter, 50% OLA STFT separation, OLED buffer).
- **Action**: Consolidated redundant FFT/scratch buffers in `stm32_firmware/embedded_dsp.hpp` and `stm32_mixer_app.hpp`, retargeted `stm32_firmware/Makefile` to Cortex-M4F, and added a 7th unit test validating exact STFT COLA reconstruction.
- **Result**: Reduced static SRAM from **155.055 KB → 73.055 KB (−52.9%, `0` heap)**. All **7/7 MCU firmware tests pass** (AFS detected `2497.852 Hz`, STFT COLA `max_err = 0.000`).

## Quick Build & Verification
```powershell
# PC Host + HIL Simulator + Tests
cd cpp
.\build.bat

# STM32 Firmware Verification (7/7 tests)
cd ..\stm32_firmware
g++ -std=c++17 -O2 -I. test_firmware.cpp -o test_mcu_firmware.exe
.\test_mcu_firmware.exe
```

For full architecture tables and hardware wiring details, see the [Korean README](./README.md).
