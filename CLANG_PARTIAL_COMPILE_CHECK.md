# MCXA174 VFM 韌體 clang 檢查與 targets.h 修正（2026-12-16）

結論：第一次實際編譯 VFM 韌體 a174 原始檔，就抓到 `upstream-makefile-and-targets.patch`
裡一個會讓建置直接失敗的 bug；修正後 12 支 Src + system_MCXA174.c 全數通過
clang ARM 交叉編譯（-Wall -Wextra 無警告）。

## Bug（原 patch，targets.h 尾段）
原 patch 把 `#ifdef MCU_A174` 區塊插在 `#ifdef MCU_A153` 區塊**裡面**，共用
timer/DMA/IRQ 定義，但整段只有一個 `#endif`：
- 編譯器報 `unterminated conditional directive`（MCU_A153 未關閉）；
- FRDM_A174 建置時 MCU_A153 未定義，整段共用定義被跳過，
  `DMA_CH_DshotPWM` 等識別字全部未宣告，DMA.c 等多檔編譯失敗。
- 另外共用段的 `TIM1_AUTORELOAD 8000` 是 A153 的 192 MHz 值，README 宣稱的
  A174 值 7500（180 MHz 維持 24 kHz）從未寫入 patch；照原 patch PWM 會是 22.5 kHz。

## 修正（mcxa174-vfm-targets-fix.patch，取代原 upstream patch 的 targets.h 部分，Makefile 部分不變）
- 共用段改為 `#if defined(MCU_A153) || defined(MCU_A174)`；
- `CPU_FREQUENCY_MHZ` 依 MCU 分流：A174=90、A153=96；
- `TIM1_AUTORELOAD` 依 MCU 分流：A174=7500、A153=8000。
- 修正 patch 已對乾淨上游 targets.h（am32-firmware/AM32 @ e4c5c23c）
  `git apply` 驗證通過，套用結果與檢查用檔案一致。

## 編譯檢查（修正後）
- 環境：本機 clang 23.1.8，`--target=arm-none-eabi -mcpu=cortex-m33 -mthumb
  -ffreestanding -nostdlib -Wall -Wextra`，defines 依 a174makefile.mk
  （-DMCXA174 -DCPU_MCXA174VFM）加 -DUSE_MAKE -DFRDM_A174；
  上游 Inc/targets.h、common.h、functions.h、eeprom.h 取自上游 commit e4c5c23c；
  string.h/strings.h 用宣告 stub（本機無 ARM libc，只驗語法/型別）。
- ✅ 通過（無警告，產出 ARM object）：ADC、DMA、IO、apa102、comparator、eeprom、
  flexpwm、mcxa174_it、peripherals、phaseouts、serial_telemetry、timers、
  system_MCXA174（共 13 檔）。
- ❌ clang 拒絕（與 bootloader 檢查相同，屬 clang/GCC 相容性，非已證實 bug）：
  startup_mcxa174.c（ResetISR naked 內含 C 陳述句）、
  semihost_hardfault.c（`.syntax divided`）。
- 巨集核對：CPU_FREQUENCY_MHZ=90、TIM1_AUTORELOAD=7500、DMA_CH_DshotPWM=0。

## 未確認
- 仍非完整建置：上游 Src/main.c 等未編譯、未連結（無 arm-none-eabi-gcc）、未上板。
- 修正 patch 已於 2026-12-16 取代 repo 內 upstream-makefile-and-targets.patch，
  README「未編譯」敘述同步更新為 clang 部分編譯檢查結果。
