<p align="right">
  <a href="./README.md">🇰🇷 한국어</a> | <a href="./README.en.md">🇺🇸 English</a> | <b>🇯🇵 日本語</b>
</p>

# Smart Audio Mixer — C++17 リアルタイムDSP & HTDemucs ハイブリッドシステム

**NUCLEO-G474RE（`STM32G474RET6`）向けゼロヒープ C++17 組み込み DSP ファームウェア**と、**Win32 WASAPI ホスト／HIL ハードウェアシミュレータ**、**Meta HTDemucs AI 3-Way ステム分離パイプライン**を統合したハイブリッド・オーディオミキシングシステムです。

## 主な特徴
- **SW/HW 役割分割**: 大容量AIモデル（`htdemucs`）は PC 側（`scripts/demucs_runner.py`）で非同期実行し、5chミキサー・3バンドEQ・AFSハウリング抑制・ITU-R BS.1770 LUFS・STFT分離・ADCスムージング・チャタリング除去・128×64 OLED描画は **Zero-Heap STM32 ファームウェア**（`stm32_firmware/`）に集約しました。
- **検証済みメモリフットプリント**: **NUCLEO-G474RE の 128 KB SRAM 制限**に対し、静的 SRAM **`74,808 bytes`（`73.055 KB`）・ヒープ `0 bytes`** で動作します。
- **HIL シミュレータ（`hardware_sim_gui.exe`）**: 実機と同一の `Stm32MixerFirmware` を内蔵し、マイク入力／2.5kHzハウリング注入・OLED表示・ロータリーエンコーダ・タクトスイッチを PC 上で完全再現します。

## 課題解決事例（STAR）— ゼロヒープ移植と SRAM 52.9% 削減
- **Situation**: 初期 `STM32H743VIT6` 向け試作ファームウェアの静的 SRAM 使用量は **155.055 KB** であり、実機 **NUCLEO-G474RE（128 KB: 96KB Main + 32KB CCM）** に収まらない課題がありました。
- **Task**: ヒープ動的確保ゼロ（`0 bytes`）を維持しつつ、1024pt Radix-2 FFT による AFS（最大8ノッチ）、5chミキサー、3バンドEQ、LUFS＋`-0.5 dBFS`リミッター、50% OLA STFT分離、OLED描画をすべて保持する必要がありました。
- **Action**: `stm32_firmware/embedded_dsp.hpp`・`stm32_mixer_app.hpp` の重複 FFT／スクラッチバッファを共有化し、Cortex-M4F（170MHz）向けに `Makefile` を最適化、STFT COLA 完全復元を検証する第7テストを追加しました。
- **Result**: 静的 SRAM を **155.055 KB → 73.055 KB（−52.9%・ヒープ `0`）** へ削減し、**MCU 検証テスト 7/7 全通過**（AFS検出 `2497.852 Hz`・OLED `498 bytes`・STFT COLA `max_err = 0.000`）を達成しました。

## ビルド＆検証
```powershell
# PCホスト・HILシミュレータ・テスト一括ビルド
cd cpp
.\build.bat

# STM32 ファームウェア単体検証（7/7 テスト）
cd ..\stm32_firmware
g++ -std=c++17 -O2 -I. test_firmware.cpp -o test_mcu_firmware.exe
.\test_mcu_firmware.exe
```

詳細な構成表・操作仕様は [韓国語 README](./README.md) をご覧ください。
