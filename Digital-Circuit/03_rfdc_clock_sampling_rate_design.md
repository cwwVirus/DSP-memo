# 數位電路實作筆記 03：RFDC 取樣率、時脈與 TX/RX 速率設計

> **學習日期：** 2026-12-09  
> **實作環境：** AMD ZCU216 RFSoC、MATLAB / Simulink R2026b  
> **核心觀念：** 先決定訊號與硬體的需求，再選擇平行化程度、內插及降採樣倍率；不是單純為了改變取樣率而改變取樣率。

前一篇：[02 - Testbench、Golden Model 與 Bit-exact Verification](02_testbench_golden_model_bit_exact_verification.md)

本篇依照手寫筆記的順序，從 Clock Rate 與 Sampling Rate 的單位關係出發，再推導 TX 與 RX 的參數，最後說明每項操作背後的設計目的。TX 參數已通過基本 Simulink 驗證；RX 參數為下一階段 1T1R loopback 的設計目標，尚未驗證。

## 1. 設計目標：為什麼需要改變資料速率？

目前系統發射 100–700 MHz 的 LFM Down Chirp，頻寬為 600 MHz，脈波寬度 10 μs，PRI 100 μs。

設計時希望同時達成：

- **訊號需求：** 保留完整的 600 MHz 有用頻寬，避免取樣混疊。
- **硬體需求：** 避免一般 PL 數位電路必須在 GHz 等級工作。
- **TX 需求：** 讓 PL 提供的複數基頻資料符合 DAC 的高速轉換速率。
- **RX 需求：** 在保留有用訊號資訊的前提下，降低接收後的資料量及後續運算負擔。
- **系統整合需求：** 讓 TX 與 RX 的 PL Clock Rate 都是 204.8 MHz，簡化後續同步與控制設計。

因此使用三種不同的操作：平行化（Parallelization）、內插（Interpolation）、降採樣（Decimation）。

## 2. Clock Rate 與 Sampling Rate 的關係

Clock Rate 表示電路每秒經過多少個時脈週期；Sampling Rate 表示訊號每秒具有多少個取樣點。

```math
f_{clk}=\frac{1}{T_{clk}}
```

```math
f_s=\frac{1}{T_s}
```

兩者的橋梁就是 Samples per Clock（SPC），也就是每個 Clock 可以平行處理多少個取樣點。

```math
f_s=f_{clk}N_{SPC}
```

此式適用於固定平行度且每個 Clock 都連續傳輸有效資料的情況。若有停頓或握手未完成，平均有效吞吐量可能較低。

### 2.1 單位分析（最重要）

| 參數 | 單位 | 物理意義 |
|---|---|---|
| Clock Rate | Hz、MHz | cycles/s（時脈週期/秒） |
| Sampling Rate | SPS、MSPS | samples/s（取樣點/秒） |
| Samples per Clock | samples/cycle | 每個時脈週期的取樣點數 |
| Clock Period | s、ns | 每個時脈週期的時間 |
| Sampling Period | s、ns | 相鄰訊號取樣點的時間間隔 |

```math
\frac{\mathrm{cycles}}{\mathrm{s}}\times\frac{\mathrm{samples}}{\mathrm{cycle}}=\frac{\mathrm{samples}}{\mathrm{s}}
```

- 1 MHz = 1,000,000 cycles/s。
- 1 MSPS = 1,000,000 samples/s。
- 複數取樣點是指一組 I/Q，而不是 I、Q 各算一個複數取樣點。

在本系統中，PL Clock 是 204.8 MHz，即每秒 204,800,000 個時脈週期。

```math
T_{PL}=\frac{1}{204.8\times10^6}=4.8828125\ \mathrm{ns}
```

**白話理解：Sampling Rate 決定每秒有多少資料需要處理，Clock Rate 決定電路每秒工作幾次，而 SPC 決定每次處理多少資料。**

## 3. TX / RX 完整速率架構圖

![TX RX Clock Rate and Sampling Rate Design](<assets/ZCU216 TX_RX 取樣率與時脈關係圖.png>)

圖 1. 依照本次手寫筆記重製的 TX/RX 速率關係圖。箭頭表示資料流方向；各速率附上明確的 cycles/s、complex samples/s 或 real samples/s 單位。兩端 PL 時脈頻率相同，但不代表實際硬體一定共用同一 Clock Domain。


![TX RX Samples per Clock Comparison](assets/tx_rx_spc_comparison.png)
圖 2. 為什麼 RX 每個 Clock 處理的 Samples 比 TX 少？

在本系統中，TX 與 RX 的 PL Clock Rate 皆為 204.8 MHz，但由於 DAC、ADC 的取樣率設定不同，且分別經過 Interpolation 與 Decimation，因此 TX 與 RX 的基頻取樣率分別為 1638.4 MSPS 與 819.2 MSPS。

根據 Sampling Rate、Clock Rate 與 Samples per Clock（SPC）之間的關係，在維持相同 Clock Rate 的條件下，RX 的基頻取樣率只有 TX 的一半，因此每個 Clock 所需處理的複數取樣點數也由 8 組 I/Q 降低至 4 組 I/Q，使資料寬度由 256 bits 降低至 128 bits，資料吞吐量也減少 50%。

這並不是因為 RX 端的硬體處理能力較差，而是透過適當的降採樣與平行化設計，在保留有用訊號頻寬的前提下，降低後續數位電路的運算負擔，同時維持 TX 與 RX 的 PL Clock Rate 一致，以簡化系統整合與時序控制。

## 4. TX：為什麼要平行化與內插？

### 4.1 平行化：為了降低數位電路的工作時脈

已知 TX PL Clock 為 204.8 MHz，每個 Clock 讀取 8 組複數 I/Q。

```math
f_{BB,TX}=204.8\times10^6\times8=1638.4\times10^6\ \mathrm{samples/s}
```

即 1638.4 MSPS，對應的基頻取樣週期約為 0.610352 ns。

若每個 Clock 只處理一組 I/Q，PL 就需要 1638.4 MHz；改成每次 8 組，便只需 204.8 MHz。每組 I/Q 為 32 bits（I 16 bits、Q 16 bits），故資料寬度為 256 bits。

```math
R_{TX}=256\times204.8\times10^6=52.4288\times10^9\ \mathrm{bits/s}
```

**目的：** 在相同取樣率與資料吞吐量下，以較寬的資料路徑換取較低的工作時脈，減輕 Timing Closure 的負擔。這不是降低取樣率。

### 4.2 Interpolation ×3：為了符合 DAC 取樣率

本系統指定 DAC 取樣率為 4915.2 MSPS，PL 端基頻取樣率為 1638.4 MSPS。因此需要三倍內插。

```math
f_{DAC}=L f_{BB,TX}=3\times1638.4=4915.2\ \mathrm{MSPS}
```

其中 L = 3 為內插倍率。概念上，內插透過插入零值及抗成像濾波產生更密集的取樣序列，並非單純將每個取樣點複製三次。

**目的：** 將取樣序列提升到 DAC 所需的轉換速率，不必讓 PL 在 4915.2 MHz 工作，也不必儲存三倍的原始基頻資料。內插不會憑空增加原始訊號的資訊或頻寬。

接著透過 Fine Mixer（NCO = 400 MHz）與 I/Q → Real 處理，將 −300 至 +300 MHz 的複數基頻搬移到 100–700 MHz 的實數 RF 訊號。本次 TX 模擬已觀察到 700 MHz 掃頻至 100 MHz，基本功能符合預期。

## 5. RX：為什麼選擇 2457.6 MSPS 並進行降採樣？

### 5.1 ADC 取樣率：先符合 RF 訊號的取樣需求

RF 訊號最高頻率為 700 MHz。採用第一 Nyquist Zone 直接取樣時，理想頻帶受限的訊號需要滿足：

```math
f_{ADC}>2f_{max}=1400\ \mathrm{MSPS}
```

本次選擇 ADC 取樣率為 2457.6 MSPS，其 Nyquist Frequency 為：

```math
f_{Nyquist}=\frac{2457.6}{2}=1228.8\ \mathrm{MHz}
```

所以有用 RF 頻帶 100–700 MHz 落在第一 Nyquist Zone，且與 DAC 取樣率呈簡單的 1:2 關係，方便 Simulink loopback 的取樣率銜接。

2457.6 MSPS 並不是唯一的選擇，也不是單純由 600 MHz 頻寬算出來的；實際硬體仍應檢查 RFDC 允許的取樣率與時脈組合。

### 5.2 Decimation ÷3：為了減少資料量

ADC 高速取樣後，利用 DDC 將 100–700 MHz 的 RF 訊號搬到 −300 至 +300 MHz 的複數基頻，再透過濾波與三倍降採樣降低取樣率。

```math
f_{BB,RX}=\frac{f_{ADC}}{D}=\frac{2457.6}{3}=819.2\ \mathrm{MSPS}
```

降採樣後的 Nyquist 頻率邊界為正負 409.6 MHz，仍可容納正負 300 MHz 的有用訊號頻帶，單側有 109.6 MHz 的餘裕。實際可用通帶與失真仍取決於內部濾波器的響應。

```math
\frac{819.2}{2}=409.6\ \mathrm{MHz}
```

降採樣的基本操作為每三點取一點，但完整的 Decimation 需要在抽取之前抑制可能造成混疊的成分。因此不能任意刪除取樣點，也不能保證所有原始波形細節完全不變；設計目標是保留所需頻帶內的資訊。

**目的：** 在保留有用訊號資訊的前提下，降低後續 FIR 校正、FIFO、DMA 與記憶體的資料處理負擔。

### 5.3 4 Samples per Clock：為了讓 RX 與 TX 的 PL Clock 一致

降採樣後，RX 基頻取樣率為 819.2 MSPS。若設定每個 Clock 平行傳輸 4 組複數 I/Q：

```math
f_{PL,RX}=\frac{819.2\times10^6\ \mathrm{samples/s}}{4\ \mathrm{samples/cycle}}=204.8\times10^6\ \mathrm{cycles/s}
```

因此 RX 的 PL Clock Rate 也為 204.8 MHz。

相反地，如果先決定 RX PL Clock 為 204.8 MHz、SPC 為 4、Decimation 為 3，也可以反推出 ADC 取樣率：

```math
f_{ADC}=f_{PL,RX}N_{SPC,RX}D=204.8\times4\times3=2457.6\ \mathrm{MSPS}
```

**目的：** 配合 TX 的工作時脈，簡化後續的 PRI 計數、資料路徑與控制時序。實體硬體若不是共用或同步的時脈來源，即使頻率一致，仍可能需要 CDC 處理。

## 6. 在一個 PL Clock Period 中，各階段有多少取樣點？

四個位置所對應的時間區間相同，均為 4.8828125 ns。

| 位置 | 取樣率（MSPS） | 每個 PL 週期對應取樣點 | 資料種類 | 相鄰取樣點時間（ns） |
|---|---:|---:|---|---:|
| TX 基頻 | 1638.4 | 8 | 複數 I/Q | 0.610352 |
| DAC | 4915.2 | 24 | 實數 | 0.203451 |
| ADC | 2457.6 | 12 | 實數 | 0.406901 |
| RX 基頻 | 819.2 | 4 | 複數 I/Q | 1.220703 |

上述 ADC/DAC 的取樣點數是以同一 PL 週期換算的數量；實際轉換器由專用高速取樣時脈驅動，而不是直接由 204.8 MHz 的 PL Clock 進行每次類比轉換。

在 Simulink 的理想 loopback 中，DAC 的 24 點向量與 ADC 的 12 點向量需要透過 2:1 取樣率銜接；實際硬體則經由類比通道傳輸，不需要在 PL 內將 DAC 的輸出向量直接送給 ADC。若模擬包含帶外成分，必須考慮抗混疊濾波。

## 7. 三種操作的目的比較

| 操作 | 為了達成什麼目的？ | 取樣率 | 有用訊號頻寬 |
|---|---|---|---|
| Parallelization | 降低 PL 工作時脈需求 | 不變 | 不變 |
| Interpolation | 配合較高的 DAC 取樣率 | 增加 | 理想情況下不變 |
| Decimation | 減少 RX 資料處理量 | 降低 | 合適的濾波與倍率下保留 |

以 RX 為例，假設 DDC 後每組 I/Q 都以 32 bits 表示，且連續傳輸：

| 項目 | 降採樣前（概念比較） | 降採樣後 |
|---|---:|---:|
| 複數取樣率 | 2457.6 MSPS | 819.2 MSPS |
| 每個 PL Clock 的複數取樣點 | 12 | 4 |
| I/Q 總資料寬度 | 384 bits | 128 bits |
| 資料吞吐量 | 78.6432 Gbps | 26.2144 Gbps |
| 10 μs 內的複數取樣點數 | 24576 | 8192 |

這是數學上的吞吐量比較，不表示 RFDC 支援表中所有不降採樣的介面設定。三倍降採樣將後續資料量降為三分之一，減少約 66.67%。

## 8. 公式速查與設計思路

一般平行資料傳輸：

```math
f_s=f_{clk}N_{SPC}
```

TX：

```math
f_{DAC}=f_{PL,TX}N_{SPC,TX}L
```

RX：

```math
f_{ADC}=f_{PL,RX}N_{SPC,RX}D
```

本次設計值：

```math
4915.2=204.8\times8\times3
```

```math
2457.6=204.8\times4\times3
```

設計時先確認訊號頻帶、轉換器允許的速率、內插或降採樣倍率及 PL 的工作頻率，再透過公式決定 SPC；這些參數必須一起考量，而不是各自任意設定。

> **本日核心結論：** TX 用平行化減輕 PL 時脈負擔，用內插配合 DAC 的高速取樣；RX 先高速取樣以保留 RF 訊號，再降頻、濾波與降採樣以減少資料量，最後透過適當的 SPC，讓 RX 與 TX 的 PL Clock Frequency 一致。

## 9. 自我練習

1. 若 TX 的基頻取樣率保持 1638.4 MSPS，但 SPC 改成 4，PL Clock 應是多少？（409.6 MHz）
2. 若 ADC 取樣率為 2457.6 MSPS，降採樣倍率改為 4，基頻取樣率為何？（614.4 MSPS；對 600 MHz 頻寬而言理論餘裕很小，需檢查實際濾波器與介面設定。）
3. 若 RX 取樣率為 819.2 MSPS，且每個 Clock 傳送 4 組 I/Q，PL Clock 為何？（204.8 MHz）
4. 相同 Clock Frequency 是否代表相同 Clock Domain？（不一定，還要考慮時脈來源、相位及同步關係。）

## 10. 驗證狀態

- TX：BRAM 至 RFDC 輸入的 Bit-exact Verification 已通過；DAC 的時域、頻域與 Spectrogram 已符合基本設計目標。
- RX：本篇僅完成速率規劃，ADC / DDC / Decimation 及 1T1R Loopback 尚待模擬驗證。
- 實體 ZCU216 的 Clock Domain、Timing Closure、頻率響應與硬體功能仍須另外驗證。

