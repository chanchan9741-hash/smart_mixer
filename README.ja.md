<p align="right">
  <a href="./README.md">🇰🇷 한국어</a> | <a href="./README.en.md">🇺🇸 English</a> | <b>🇯🇵 日本語</b>
</p>

# Smart Audio Mixer — C++17 & Meta HTDemucs ハイブリッドシステム

> **純粋C++17リアルタイムDSP/WASAPI/Win32 GUIコア、Zero-Heap設計のSTM32H743組込みファームウェア（155.055 KB 静的SRAM）、および Meta HTDemucs AI 4-Stem分離を統合した5チャンネルリアルタイムオーディオミキシングシステム**

![C++17](https://img.shields.io/badge/C%2B%2B-17-00599C?logo=cplusplus&logoColor=white)
![STM32H743](https://img.shields.io/badge/MCU-STM32H743VIT6_(Cortex--M7)-03234B?logo=stmicroelectronics&logoColor=white)
![Zero Heap](https://img.shields.io/badge/SRAM-Zero--Heap_155KB-2E7D32)
![Audio](https://img.shields.io/badge/Audio-WASAPI_Low_Latency-6A1B9A)
![PyTorch](https://img.shields.io/badge/AI-Meta_HTDemucs_(PyTorch)-EE4C2C?logo=pytorch&logoColor=white)

---

## 1. システムアーキテクチャ（C++17 Core + STM32H743 HIL + Python HTDemucs）

```mermaid
flowchart LR
    Mic["マイク / ライン入力 & 音源ファイル (MP3/WAV/FLAC/M4A)"] -->|"Media Foundation / WASAPI Capture"| Host["PCホストコンソール (smart_mixer_gui.exe · C++17)"]
    Host -->|"バックグラウンド 4-Stem 分離"| Demucs["Meta HTDemucs AI ランナー (scripts/demucs_runner.py)"]
    Demucs -->|"同期済み Vocal · Beat · Inst ステム"| Host
    Host <-->|"USB VCP (115200bps) または UDP HIL ループバック"| Mcu["STM32H743VIT6 オンボードFW / シミュレータ (Zero-Heap 155KB SRAM)"]
    Mcu -->|"Radix-2 FFT AFS · 3-Band EQ · LUFS · STFT · 128x64 OLED"| Out["仮想スピーカー / WASAPI 低遅延出力"]
```

---

## 2. ハードウェア（STM32）vs PCホスト 役割分割

| 区分 | 実行主体 | 担当機能 |
| :--- | :--- | :--- |
| **組込みファームウェア**<br>(`stm32_firmware/` & `hardware_sim_gui.exe`) | **STM32H743VIT6** (Cortex-M7)<br>**155.055 KB** 静的SRAM（Zero-Heap） | • I2SオーディオDMA入出力（`StaticRingBuffer`）、5chゲインランプミキサー、3-Band EQ<br>• マイク入力（CH3）オンボード **AFSハウリング抑制**（1024-pt Radix-2 FFT + 最大8ノッチフィルタ）<br>• **ラウドネスマッチ**（ITU-R BS.1770 K-weighting LUFS + `-0.5 dBFS` ピークリミッタ）＆ 50% OLA STFT分離<br>• 12-bit ADC EMAフィルタ（`alpha=0.3`）、`25ms` チャタリング除去/`600ms` 長押し、128×64 OLED描画 |
| **PCホストソフトウェア**<br>(`cpp/` + `scripts/`) | **Windows PC**<br>(WASAPI + PyTorch) | • **Meta HTDemucs**（`htdemucs`）AIステム分離（`demucs_runner.py`）<br>• Media Foundation デコード ＆ 3-Way AIステム（`_ai_vocal/beat/inst.wav`）同期再生<br>• WASAPI 低遅延入出力ルーティング ＆ 60 FPS Win32 GDI コンソールUI<br>• `--com COMx` 指定による実機STM32とのUSB VCP双方向同期 / UDP HIL連携 |

---

## 3. 要求仕様の実装詳細（`S-FR-1` ~ `S-FR-7`）

| 要件番号 | 要件名称 | 実装ファイル | 技術詳細 |
| :--- | :--- | :--- | :--- |
| **S-FR-1** | バッファ管理・5chミキシング | [ring_buffer.hpp](cpp/include/ring_buffer.hpp), [mixer.hpp](cpp/include/mixer.hpp), [wasapi_capture.hpp](cpp/include/wasapi_capture.hpp), [wasapi_render.hpp](cpp/include/wasapi_render.hpp) | スレッドセーフ循環リングバッファ、`EVENTCALLBACK` WASAPI出力（`< 20ms`）、5ch独立制御 |
| **S-FR-2** | センサー入力マッピング | [controller_mapper.hpp](cpp/include/controller_mapper.hpp), [serial_port.hpp](cpp/include/serial_port.hpp), [hardware_ipc.hpp](cpp/include/hardware_ipc.hpp) | ADC EMA平滑化（`alpha=0.3`）、対数スケールdBマッピング（`-60dB〜+6dB`）、USB VCP / UDP HIL同期 |
| **S-FR-3** | 自動フィードバック抑制（AFS） | [afs.hpp](cpp/include/afs.hpp), [biquad.hpp](cpp/include/biquad.hpp) | 1024-pt Radix-2 FFT、移動平均比 `12dB` 突出ピーク＆持続性（`persistence=3`）検査、最大8ノッチ動的割当 |
| **S-FR-4** | AI＆リアルタイムステム分離 | [demucs_runner.py](scripts/demucs_runner.py), [audio_file_player.hpp](cpp/include/audio_file_player.hpp), [stem_separator.hpp](cpp/include/stem_separator.hpp) | Meta HTDemucs 3-Wayステム分離 ＆ 50% Overlap-Add（平方根Hann COLA）C++ STFT分離 |
| **S-FR-5** | ラウドネスマッチ | [loudness.hpp](cpp/include/loudness.hpp) | ITU-R BS.1770 K-weighting LUFS（目標 `-14.0 LUFS`）、アンチポンピングEMA、`-0.5 dBFS` リミッタ |
| **S-FR-6** | UI＆OLEDレンダリング | [ui_renderer.hpp](cpp/include/ui_renderer.hpp), [gui_window.hpp](cpp/include/gui_window.hpp) | 60 FPS Win32 GDI ダブルバッファ 16バンドFFTスペクトラム、5ch VUメータ、128×64 OLEDバッファ生成 |
| **S-FR-7** | 安定化＆アンチポップ | [debouncer.hpp](cpp/include/debouncer.hpp), [mixer.hpp](cpp/include/mixer.hpp) | `25ms` チャタリング除去、`600ms` 長押し判定、サンプル単位線形ゲインランプ |

---

## 4. 問題解決事例（STAR）

### 事例 1. STM32H743 オンボードDSPの Zero-Heap 静的SRAM軽量化＆ハウリング抑制（AFS）
- **S (Situation · 状況):** 5チャンネルのライブミキシングではマイクのハウリングとフェーダー/スイッチ操作時のポップノイズ抑止が必須である一方、`1MB` SRAM環境のMCU上で動的ヒープ（`malloc`/`new`）を使うとメモリ断片化と音声ジッターのリスクがありました。
- **T (Task · 課題):** 動的メモリ確保を一切使わない **Zero-Heap 静的SRAM構造** 内に、5chミキシング・1024-pt FFT AFS・LUFS制御・3-Band EQ・50% OLA STFT・OLED描画までを完結させる必要がありました。
- **A (Action · 行動):** [embedded_dsp.hpp](stm32_firmware/embedded_dsp.hpp) 等に固定長 `StaticRingBuffer`、持続性判定付き8ノッチ動的AFS、サンプル別線形ゲインランプ、`25ms`/`600ms` デバウンサを実装しました。
- **R (Result · 結果):** MCUオンボードDSP全体を **`155.055 KB` 静的SRAM（Zero-Heap）** に収め、PC側8モジュール単体テスト（[test_main.cpp](cpp/tests/test_main.cpp)）およびSTM32側6項目単体テスト（[test_firmware.cpp](stm32_firmware/test_firmware.cpp)）・ARM Cortex-M7クロスコンパイル（`make arm`）を構築しました。

### 事例 2. MCU実行不可なAIステム分離（HTDemucs）のHW/SW役割分割＆HILシミュレーション
- **S (Situation · 状況):** PyTorchベースの Meta `HTDemucs` は計算量とメモリ制約からMCU単体では実行できず、また実機STM32ボード未接続時でもファームウェア側のDSPや物理UIを同様に検証できる環境が必要でした。
- **T (Task · 課題):** AI推論をPCホストへ、リアルタイムDSPをMCUへ分離配置し、**実機USB VCPと仮想HILシミュレータ双方で同一ファームウェアが動く双方向連携**を設計する必要がありました。
- **A (Action · 行動):** PC側で音源デコード・`HTDemucs` 分離（`demucs_runner.py`）・WASAPIルーティングを担い、`hardware_sim_gui.exe` 内に実際の `Stm32MixerFirmware` を組み込んでUDPループバック（[hardware_ipc.hpp](cpp/include/hardware_ipc.hpp)）および実機用USB VCP（`115200 bps`）で同期させました。
- **R (Result · 結果):** 実機連動（`--com COMx`）と2ウィンドウHILシミュレーションの双方で、PC側AIステムとハードウェアマイク入力（`CH 3`）をリアルタイムミキシングできる検証環境を実現しました。

---

## 5. ビルド・実行・単体テスト

```cmd
cd cpp
build.bat
```
- **実機STM32連動:** `.\smart_mixer_gui.exe --com COM3`
- **HILシミュレータ連携（2ウィンドウ同時起動）:** `start .\hardware_sim_gui.exe` + `start .\smart_mixer_gui.exe`
- **単体テスト:** `.\test_suite.exe`（PC）および `cd ..\stm32_firmware && make test` / `make arm`（STM32）
