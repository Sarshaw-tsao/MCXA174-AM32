# AM32 韌體 — NXP MCXA174 VFM 移植

AM32 韌體（非 bootloader）移植到 NXP MCXA174 **VFM（32-pin HPQFN）**，接腳比照 MCXA153 版本（FRDM_A153 目標）。

> ⚠️ **尚未完整建置、尚未上硬體驗證。** 本機沒有 `arm-none-eabi-gcc`（依任務要求不安裝）；
> 2026-12-16 已做 clang 部分編譯檢查（13 檔通過，見 `CLANG_PARTIAL_COMPILE_CHECK.md`），
> 但上游 main.c 未編譯、未連結。以下其餘皆為靜態對照與檢查結果，不是實測結論。Bootloader 對應移植見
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

共 85 個檔案（含本 README 與 `CLANG_PARTIAL_COMPILE_CHECK.md`）。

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

## 靜態驗證與 clang 部分編譯檢查（2026-12-16 更新）

- `upstream-makefile-and-targets.patch` 對乾淨上游檔案（Makefile、Inc/targets.h @ e4c5c23c）
  `git apply --check` 通過且實際套用成功；套用後含 `FRDM_A174` 目標與 Makefile `A174`。
- **targets.h bug 修正（2026-12-16）**：原 patch 把 `#ifdef MCU_A174` 巢狀在 `#ifdef MCU_A153`
  內共用 timer/DMA 定義、整段只有一個 `#endif`（unterminated conditional，FRDM_A174 建置
  必失敗），且 `TIM1_AUTORELOAD 8000` 為 A153 值（PWM 22.5 kHz）。修正版改共用段
  `#if defined(MCU_A153) || defined(MCU_A174)`，`CPU_FREQUENCY_MHZ`（A174=90）與
  `TIM1_AUTORELOAD`（A174=7500，維持 24 kHz）依 MCU 分流；詳見 `CLANG_PARTIAL_COMPILE_CHECK.md`。
- **clang 部分編譯檢查（2026-12-16）**：本機 clang 23.1.8，`--target=arm-none-eabi
  -mcpu=cortex-m33 -Wall -Wextra`；12 支 Src + system_MCXA174.c 共 **13 檔全數通過無警告**。
  startup_mcxa174.c（naked 內含 C 陳述句）與 semihost_hardfault.c（`.syntax divided`）
  被 clang 拒絕，屬 clang/GCC 相容性（同 bootloader 檢查），非已證實 bug。
  仍非完整建置：上游 Src/main.c 未編譯、未連結、未上板。
- Inc/Src 引用的 342 個周邊識別字逐一對照 vendored A174 標頭：修正 MRCC 搬家
  （PORT/GPIO/ADC/CMP/DMA）後無缺失（剩餘為 struct 成員名與 targets.h 定義，皆已確認存在）。
- Linker 位址：app 0x4000、EEPROM 0xE000、SRAM 0xC000、SRAMX1 0x2000，與 bootloader 版一致。
- 改寫檔案無殘留功能性 `MCXA153`/`A153`/`SYSTICK_CLKDIV` 引用（僅註解說明）。
- `arm-none-eabi-gcc` 不存在——**未執行完整建置**（clang 部分編譯檢查見上）。

## DroneCAN 介面（pin allocation 與硬體定義，2026-12-14）

MCXA174 有 **1 組 FlexCAN（CAN0，支援 CAN FD）**；DroneCAN 跑 **classic CAN 2.0B、1 Mbit/s**，
不使用 CAN FD。本節只定義腳位與硬體介面，**韌體 DroneCAN 協定尚未實作**（見開放問題 10）。

### FlexCAN 腳位選項查證（datasheet MCXAP100M180F41 Rev.2 Table 42）

CAN0_TXD / CAN0_RXD 全部為 ALT11，各有 5 個 pinmux 選項：

| 訊號 | 腳位 | QFN32 pin | ALT | 與現有分配關係 |
|---|---|---|---|---|
| CAN0_TXD | P1_10 | --（未打線） | ALT11 | 不可用 |
| CAN0_TXD | P1_13 | --（未打線） | ALT11 | 不可用 |
| CAN0_TXD | P1_6 | --（未打線） | ALT11 | 不可用 |
| CAN0_TXD | P1_2 | 31 | ALT11 | 衝突：DSHOT 輸入 |
| CAN0_TXD | P2_13 | 12 | ALT11 | 衝突：LED |
| CAN0_RXD | P1_11 | --（未打線） | ALT11 | 不可用 |
| CAN0_RXD | P1_12 | --（未打線） | ALT11 | 不可用 |
| CAN0_RXD | P1_7 | --（未打線） | ALT11 | 不可用 |
| CAN0_RXD | P1_3 | 32 | ALT11 | 衝突：Comparator C |
| CAN0_RXD | P2_12 | 11 | ALT11 | 衝突：LED |

來源：https://www.datasheets.com/nxp/mcxa173vlf/datasheet.pdf （Rev.2 Table 42，2026-12-14 查閱；
datasheet 已有 Rev.3，Rev.3 是否改 pin 表**未確認**）。

**結論：VFM 上沒有與現有分配不衝突的 CAN 腳位組合。** QFN32 有打線的 TX 只剩 P1_2（DSHOT）與
P2_13（LED），RX 只剩 P1_3（Comparator C）與 P2_12（LED）；DSHOT 與比較器不可犧牲。

### 建議取捨（待 KKo 定案，尚未改韌體分配）

- **方案 A（建議）**：LED 讓出 P2_12/P2_13 給 CAN——**CAN_RX = P2_12（pin11，ALT11）、
  CAN_TX = P2_13（pin12，ALT11）**，兩腳相鄰、走線短。LED 可搬到空腳 P3_27（pin17）/P3_28（pin16）
  （5V tolerant GPIO）或 P2_17（pin14），或取消一顆 LED；搬移需同步改 targets.h LED 定義。
  注意 P2_13（pin12）與電壓感測 P2_15（pin13）相鄰，CAN_TX 走線留意與分壓節點耦合。
- 方案 B：維持 LED、放棄 DroneCAN（或改用 UART 橋接，非原生 CAN）。
- 不建議：佔用 SWD（P0_0/P0_1，pin25/26）、RESET（P1_29，pin3）、ISP 入口（P3_29，pin15）——
  且這些腳也沒有 CAN ALT 功能，技術上不可行。

### 硬體介面定義

- **CAN transceiver**：外接，需求 3.3V 邏輯相容、速率 ≥1 Mbit/s、具 TXD dominant timeout 保護尤佳。
  建議料號等級（**提案，未確認**）：TJA1051T/3（5V 供電、3.3V 邏輯）或 SN65HVD23x（3.3V 供電）；
  選型須核對供電規劃與封裝面積。
- **終端電阻**：120 Ω，跳線或 0 Ω 電阻選配，**預設不裝/關閉**，僅在 ESC 位於 CAN bus 末端時啟用
  （DroneCAN 菊鏈中段節點不加終端）。
- **保護**：CAN_H/CAN_L 對地 TVS/ESD 保護（如 PESD1CAN 等級，**提案，未確認**），
  視環境加共模電感；保護元件靠近連接器放置。
- **連接器**：JST-GH 4-pin 雙菊鏈（與雲台 DroneCAN 設計一致）：5V、CAN_H、CAN_L、GND；
  進出各一顆，bus 直通。
- **供電**：transceiver 由板上電源供電（依料號 3.3V 或 5V rail）；連接器 5V 僅供邏輯/周邊，
  加二極體 OR 或限流，**不得回灌飛控或電池母線**；馬達電源與 CAN 邏輯地共地、走線分離。
- **韌體待辦**：FlexCAN 驅動初始化（classic CAN 1 Mbit/s、位元時序依實際 CAN 時脈來源計算）、
  DroneCAN 協定堆疊（節點 ID 分配、ESC 狀態/命令訊息）、與 DSHOT 輸入的仲裁（雙輸入來源切換與失效保護）。

## 尚未驗證／開放問題

1. **VFM 接腳打線**：2026-12-13 已逐腳核對 datasheet（MCXAP100M180F41 Rev.2 Table 42）：17 支腳中 16 支在 QFN32 有打線且功能對上；電壓感測原 P2_16（ADC0_A6）在 QFN32 未打線，已改 P2_15（pin13，ADC0_A2，VOLTAGE_ADC_CHANNEL 2）。注意 P2_15 與 LED P2_13（pin12）相鄰，分壓走線留意耦合；電流感測 P2_7（pin10）同腳亦為 VREFI，PCB 勿接 VREF。datasheet 已有 Rev.3，Rev.3 是否改 pin 表未確認；改腳後 ADC 通道 2 讀值需台架驗證。
2. **未完整建置、未上板**：clang 部分編譯檢查 13 檔通過（2026-12-16，見
   `CLANG_PARTIAL_COMPILE_CHECK.md`）；仍需在有 ARM toolchain 的機器上 `make FRDM_A174`
   完整建置/連結並上板驗證（馬達相位、比較器 BEMF、Dshot 解碼）。
3. `SYSCON.FROLFDIV`：2026-12-14 起 timers.c 已明確設定 ÷1（CTIMER1/2 來源 12 MHz），不再依賴 reset 值，與 bootloader 移植對齊；CTIMER1 MUX(0)=FRO_LF_DIV 仍未以 RM 核對。
4. ~~SPC `VDD_LVL` 0b10 在 A174 的意義~~——已解決（2026-12-16）：RM Rev.2 明寫 Reserved，已改 0b11＝1.2 V OD（SRAM VSM 同步改 0b11），對齊 NXP FRDM-MCXA174 SDK `clock_config.c`（含 90 MHz 設定皆 1.2 V OD）；bootloader 移植同步修正。1.0 V 在 90 MHz 是否足夠未證明。未完整建置、未上板。
5. FMU `RWSC(2)`：判準為 CPU 頻率（90 MHz，FIRC 180/AHB÷2），依 A174 SDK 表 ≤90 MHz 用 2，正確；若升 CPU 至 180 MHz 必須改 `RWSC(4)`（2026-12-14 註解已對齊 bootloader 移植）。
6. `ic_timer_prescaler = CPU_FREQUENCY_MHZ/5`（=18）與 Dshot 偵測門檻需台架校準。
7. MBC/GLIKEY flash-RWX workaround 在 A174 是否需要（同 bootloader 移植開放問題）。
8. `MCXA174.svd` 未附（a153 有 4 MB svd）；`openocd.cfg` 的 `target/mcx_a174.cfg` 未確認存在。
9. 上板第一次 flash erase 前先讀 `ROMAPI_GetVersion()` / `FLASH_GetProperty` 核對回值（同 bootloader 建議）。
10. **DroneCAN**：腳位取捨方案 A（LED 讓出 P2_12/P2_13、LED 搬 P3_27/P3_28 或取消）待 KKo 定案；
    定案後需改 targets.h（CAN 腳位/LED 搬移）、實作 FlexCAN 驅動與 DroneCAN 協定堆疊、
    DSHOT 與 DroneCAN 雙輸入仲裁；transceiver 料號未確認。
