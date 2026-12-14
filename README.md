# AM32 韌體 — NXP MCXA174 VFM 移植

AM32 韌體（非 bootloader）移植到 NXP MCXA174 **VFM（32-pin HPQFN）**，接腳比照 MCXA153 版本（FRDM_A153 目標）。

> ⚠️ **尚未編譯、尚未上硬體驗證。** 本機沒有 `arm-none-eabi-gcc`（依任務要求不安裝），
> 以下皆為靜態對照與檢查結果，不是實測結論。Bootloader 對應移植見
> [Sarshaw-tsao/am32-mcxa174-](https://github.com/Sarshaw-tsao/am32-mcxa174-)。

## 上游基礎

| 來源 | 版本 |
|---|---|
| 上游韌體 | `am32-firmware/AM32`，main，commit `e4c5c23c25695554fc917db217d77ac633ad6d60`（2026-11-30） |
| MCXA174 標頭（SDK） | `nxp-mcuxpresso/mcux-devices-mcx` @ `82f9b7f`（SDK v2.0），沿用 bootloader 移植的 vendored 標頭 |
| 參考 | 本專案 bootloader 移植（ROM API 基址 0x03005FE0、vtable 順序已用 SDK fsl_romapi.h v2.0.0 與 RM MCXAP100M180F41RM Rev.2 §20.2.8 雙重確認） |

上游只有 MCXA153（`Mcu/a153/`，目標 `FRDM_A153`），無 MCXA174 支援；本移植是新增目標。

## VFM 封裝查證

- **MCXA174VFM：180 MHz、Flash 256 KB、SRAM 64 KB、29 GPIO、32-pin HPQFN**（與 VLH 同容量，僅封裝/GPIO 不同）。
  來源：NXP MCX A173/A174 datasheet（MCXAP100M180F41）Ordering Information 表，
  https://www.datasheets.com/nxp/mcxa173vlf/datasheet.pdf ；DigiKey 產品頁同值
  https://www.digikey.co.nz/en/products/detail/nxp-usa-inc/MCXA174VFM/26919378
- CPU define 為 **`CPU_MCXA174VFM`**（vendored `fsl_device_registers.h` 有此分支）。
- **PC6（P2_6）不存在於 VFM**，訊號腳只剩 **PB2（P1_2）**——與 a153 韌體的 INPUT_PIN（P1.2）相同，
  因此韌體只有單一目標 `FRDM_A174`，不像 bootloader 有 PB2/PC6 兩種 build。
- **未確認**：FRDM_A153 的相位腳（PORT3）、ADC/比較器腳（PORT1/PORT2）是否全數有打線（bonding）到 VFM 32-pin，
  未逐腳核對 datasheet pin 表；做 PCB 前必須核對。接腳目前原樣比照 a153。

## 目錄結構

```
Mcu/a174/                          ← 新目標樹（對應上游 Mcu/a153/）
  CMSIS/                           沿用 bootloader 移植（通用 CMSIS）
  Drivers/inc/                     SDK v2.0 拆分式標頭 + MCXA/periph3/ 39 個 PERI_*.h
  Drivers/src/                     system_MCXA174.c、semihost_hardfault.c
  Inc/  Src/                       上游 a153 韌體驅動改名＋A174 適配（見下）
  Startup/startup_mcxa174.c        138 向量啟動檔（沿用 bootloader 移植）
  MCXA174_FLASH.ld                 app 0x4000、EEPROM 0xE000、SRAM 48K+8K+8K
  openocd.cfg                      未驗證（target/mcx_a174.cfg 存在性未確認）
a174makefile.mk                    -mcpu=cortex-m33、-DCPU_MCXA174VFM、periph3 include
upstream-makefile-and-targets.patch  Makefile 加 A174；Inc/targets.h 加 FRDM_A174 目標
                                   與 HARDWARE_GROUP_NXP_MCXA174 / MCU_A174 區塊
```

共 84 個檔案（含本 README）。

## 與 a153 版的差異（實質修改）

- **時脈**：FIRC 192 MHz → **180 MHz**（A174 `FREQ_SEL(7)`=180，選項 45/60/90/180）；AHB ÷2 → CPU **90 MHz**。
  `CPU_FREQUENCY_MHZ 90`、`TIM1_AUTORELOAD 7500`（180 MHz FlexPWM 維持 24 kHz）、CTIMER0 90 MHz、
  match1 1000→900（維持 10 µs）。FMU `RWSC(2)` 沿用（180 MHz 需核對 RM）。
- **MRCC 位元搬家**：PORT0–3 時脈 CC0/CC1 → **CC1**、GPIO0–3 → **CC2**、對應 reset → RST1/RST2；
  ADC0/CMP0/CMP1 時脈 → **CC1**、reset → **RST1**；DMA 改名 **DMA0**；ADC 時脈暫存器
  `MRCC_ADC0_*` → `MRCC_ADC_*`。
- **Timer divider**：A174 無 `MRCC_SYSTICK_CLKDIV_*`，CTIMER1/2 改用各自 `MRCC_CTIMERn_CLKDIV_*`；
  CTIMER1/2 時脈來源 MUX(0) 在 A174 為 FRO_LF_DIV（FRO12M/(FROLFDIV+1)），假設 FROLFDIV reset 為 ÷1（未確認）。
- **標頭**：a153 的 1.48 MB 單檔 `MCXA153.h` 換成 SDK v2.0 拆分式標頭（同 bootloader 移植）。
- **ROM API**：`mcxa174_rom_api.h` 直接沿用 bootloader 移植已查證版本（基址 0x03005FE0、IFR 三欄無條件存在、
  jump 型別 `uint32_t imageBase`）；`eeprom.c` 的 flash 讀寫走 ROM API，與 bootloader 共用同一介面。
- **Linker**：SRAM 24K→**48K**、SRAMX1 4K→**8K**；其餘位址不動——app 起始 **0x4000**、
  EEPROM 區 **0xE000**（8 KB sector，`EEPROM_START_ADD 0xE000`），與 bootloader 移植一致。
  Flash 雖有 256 KB，程式區仍維持 a153 的 64 KB 佈局以保持 EEPROM 位址相容。

## 建置步驟（尚未執行）

```sh
git clone https://github.com/am32-firmware/AM32.git
cd AM32
cp -r <本目錄>/Mcu/a174 Mcu/
cp <本目錄>/a174makefile.mk .
git apply <本目錄>/upstream-makefile-and-targets.patch
make FRDM_A174    # 需要 arm-none-eabi-gcc；本機沒有，未執行
```

## 靜態驗證結果（已執行，非編譯）

- `upstream-makefile-and-targets.patch` 對乾淨上游檔案（Makefile、Inc/targets.h @ e4c5c23c）
  `git apply --check` 通過且實際套用成功；套用後含 `FRDM_A174` 目標與 Makefile `A174`。
- Inc/Src 引用的 342 個周邊識別字逐一對照 vendored A174 標頭：修正 MRCC 搬家
  （PORT/GPIO/ADC/CMP/DMA）後無缺失（剩餘為 struct 成員名與 targets.h 定義，皆已確認存在）。
- Linker 位址：app 0x4000、EEPROM 0xE000、SRAM 0xC000、SRAMX1 0x2000，與 bootloader 版一致。
- 改寫檔案無殘留功能性 `MCXA153`/`A153`/`SYSTICK_CLKDIV` 引用（僅註解說明）。
- `arm-none-eabi-gcc` 不存在——**未執行編譯**。

## 尚未驗證／開放問題

1. **VFM 接腳打線**：2026-12-13 已逐腳核對 datasheet（MCXAP100M180F41 Rev.2 Table 42）：17 支腳中 16 支在 QFN32 有打線且功能對上；電壓感測原 P2_16（ADC0_A6）在 QFN32 未打線，已改 P2_15（pin13，ADC0_A2，VOLTAGE_ADC_CHANNEL 2）。注意 P2_15 與 LED P2_13（pin12）相鄰，分壓走線留意耦合；電流感測 P2_7（pin10）同腳亦為 VREFI，PCB 勿接 VREF。datasheet 已有 Rev.3，Rev.3 是否改 pin 表未確認；改腳後 ADC 通道 2 讀值需台架驗證。
2. **未編譯、未上板**：需在有 ARM toolchain 的機器上 `make FRDM_A174` 並上板驗證（馬達相位、比較器 BEMF、Dshot 解碼）。
3. `SYSCON.FROLFDIV`：2026-12-14 起 timers.c 已明確設定 ÷1（CTIMER1/2 來源 12 MHz），不再依賴 reset 值，與 bootloader 移植對齊；CTIMER1 MUX(0)=FRO_LF_DIV 仍未以 RM 核對。
4. SPC `VDD_LVL` 0b10 在 A174 的意義；90 MHz 是否需 OD 電壓（bootloader 移植同樣未確認）。
5. FMU `RWSC(2)`：判準為 CPU 頻率（90 MHz，FIRC 180/AHB÷2），依 A174 SDK 表 ≤90 MHz 用 2，正確；若升 CPU 至 180 MHz 必須改 `RWSC(4)`（2026-12-14 註解已對齊 bootloader 移植）。
6. `ic_timer_prescaler = CPU_FREQUENCY_MHZ/5`（=18）與 Dshot 偵測門檻需台架校準。
7. MBC/GLIKEY flash-RWX workaround 在 A174 是否需要（同 bootloader 移植開放問題）。
8. `MCXA174.svd` 未附（a153 有 4 MB svd）；`openocd.cfg` 的 `target/mcx_a174.cfg` 未確認存在。
9. 上板第一次 flash erase 前先讀 `ROMAPI_GetVersion()` / `FLASH_GetProperty` 核對回值（同 bootloader 建議）。
