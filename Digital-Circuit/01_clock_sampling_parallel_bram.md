# 數位電路實作筆記 01：Clock Rate、Sampling Rate、平行化與 BRAM

> **學習日期：** 2026-12-09  
> **實作環境：** AMD ZCU216 RFSoC、MATLAB / Simulink  
> **核心觀念：** 在維持訊號取樣率與資料吞吐量的前提下，透過平行化降低 PL 數位電路所需的工作時脈。

## 目錄

1. [Sampling Rate 與 Clock Rate](#1-sampling-rate-與-clock-rate)
2. [平行化架構](#2-平行化架構-parallel-architecture)
3. [資料吞吐量](#3-資料吞吐量-data-throughput)
4. [BRAM 的 Width、Depth 與 Capacity](#4-bram-的-widthdepth-與-capacity)
5. [記憶體定址](#5-記憶體定址-memory-addressing)
6. [Pipeline 與 Latency](#6-pipeline-與-latency)
7. [Timing Constraint](#7-timing-constraint)
8. [RFDC 取樣率關係](#8-rfdc-取樣率關係)
9. [Simulink 實作案例](#9-simulink-實作案例)
10. [公式速查與自我練習](#10-公式速查與自我練習)

## 1. Sampling Rate 與 Clock Rate

| 名稱 | 定義 | 單位 | 本例 |
| --- | --- | --- | --- |
| Sampling Rate（取樣率） | 訊號每秒包含多少個取樣點 | SPS | 1638.4 MSPS（複數基頻） |
| Clock Rate（時脈頻率） | 數位電路每秒有多少個時脈週期 | Hz | 204.8 MHz（PL） |
| Samples per Clock | 每個時脈週期傳輸的取樣點數量 | samples/cycle | 8 組複數 I/Q |

在連續傳輸、每個 Clock 都接受一組平行資料的條件下：

$$
f_s = f_{\mathrm{clk}} P
$$

其中 $P$ 是平行度（每個 Clock 傳輸的取樣點數），而時脈週期為：

$$
T_{\mathrm{clk}}=\frac{1}{f_{\mathrm{clk}}}
$$

**白話理解：** Sampling Rate 決定每秒要處理多少資料，Clock Rate 決定電路每秒要動作幾次，Samples per Clock 決定每次動作處理多少資料。

## 2. 平行化架構（Parallel Architecture）

假設要在 8 秒內搬完 8 箱貨物，可以每秒搬 1 箱，也可以用大推車每 8 秒搬 8 箱。總搬運量相同，但第二種方法的動作頻率較低。

對 FPGA 而言，貨物是取樣點，推車大小是資料寬度，搬運頻率則是工作時脈。

```text
非平行化：8 個高速 Clock 傳輸 8 組 I/Q
Clock       0      1      2      3      4      5      6      7
Data       IQ0    IQ1    IQ2    IQ3    IQ4    IQ5    IQ6    IQ7
           |<------------------- 4.8828 ns ------------------->|

8 倍平行化：1 個較低速 Clock 傳輸 8 組 I/Q
Clock       0
Data       [ IQ0 | IQ1 | IQ2 | IQ3 | IQ4 | IQ5 | IQ6 | IQ7 ]
           |<------------------- 4.8828 ns ------------------->|
```

| 參數 | 每個 Clock 1 組 I/Q | 每個 Clock 8 組 I/Q |
| --- | ---: | ---: |
| Data Width | 32 bits | 256 bits |
| PL Clock | 1638.4 MHz | 204.8 MHz |
| Clock Period | 0.6103515625 ns | 4.8828125 ns |
| Baseband Sampling Rate | 1638.4 MSPS | 1638.4 MSPS |
| Data Throughput | 52.4288 Gbps | 52.4288 Gbps |

雖然八個取樣點在 PL 中同時傳輸，但它們仍代表原始訊號中八個不同且連續的取樣時間，而不是同一個取樣時間。RFDC 的專用高速電路按照取樣點順序處理資料。

**核心：不是讓訊號的取樣率降低，而是讓數位電路每次多處理一些資料，以降低工作時脈。** 這是一種 Space-Time Trade-off（以空間換取時間）：較寬的資料路徑與可能增加的平行硬體資源，換取較寬鬆的時序限制。

## 3. 資料吞吐量（Data Throughput）

每組複數取樣點包含 16-bit I 與 16-bit Q：

$$
x[n]=I[n]+jQ[n],\qquad W_{\mathrm{sample}}=16+16=32\ \mathrm{bits}
$$

連續、無停頓的資料傳輸中：

$$
R_{\mathrm{data}}=W_{\mathrm{data}} f_{\mathrm{clk}}=W_{\mathrm{sample}} f_s
$$

本例：

$$
R_{\mathrm{data}}=256\times204.8\times10^6=52.4288\ \mathrm{Gbps}
$$

這是資料介面的理論有效負載吞吐量，不含額外協定開銷；如果 AXI Stream 出現停頓或有效傳輸比例低於 100%，實際吞吐量會下降。

## 4. BRAM 的 Width、Depth 與 Capacity

- **Width（資料寬度）：** 每個記憶體 Word 能儲存多少 bits，亦即本例每次讀取的資料量。
- **Depth（深度）：** 記憶體內共有多少個 Word 位置。
- **Capacity（容量）：** Width 與 Depth 的乘積。

$$
C_{\mathrm{BRAM}}=W_{\mathrm{BRAM}}D_{\mathrm{BRAM}}
$$

### 4.1 資料寬度

每個 Clock 讀取 8 組 I/Q：

$$
W_{\mathrm{BRAM}}=8(16+16)=256\ \mathrm{bits}=32\ \mathrm{Bytes}
$$

每組 I/Q 封裝為一個 uint32，I 在低 16-bit、Q 在高 16-bit：

```text
bit 31                bit 16 bit 15                 bit 0
+---------------------------+---------------------------+
|         Q (int16)         |         I (int16)         |
+---------------------------+---------------------------+
|<---------------------- uint32 ----------------------->|
```

### 4.2 記憶體深度

以 10 μs 的波形、1638.4 MSPS 基頻取樣率為例：

$$
N_s=f_sT_{\mathrm{pulse}}=1638.4\times10^6\times10\times10^{-6}=16384
$$

$$
D_{\mathrm{BRAM}}=\frac{N_s}{P}=\frac{16384}{8}=2048
$$

因此容量為：

$$
C_{\mathrm{BRAM}}=256\times2048=524288\ \mathrm{bits}=64\ \mathrm{KiB}
$$

```text
                         Width = 256 bits
               <----------------------------------->
Word 0         [ IQ0  IQ1  IQ2  IQ3  IQ4  IQ5  IQ6  IQ7 ]
Word 1         [ IQ8  IQ9  ...                    IQ15 ]
Word 2         [ IQ16 IQ17 ...                    IQ23 ]
   ...                           ...                    } Depth = 2048
Word 2047      [ IQ16376  ...                  IQ16383 ]
```

在 MATLAB 中，以 `8 × 2048 uint32` 矩陣表示；每一欄是一個 256-bit Word，而非上圖的橫列。這只是表示方式不同。

| 每個 Clock 讀取 I/Q 數量 | Width | Depth | 容量 |
| ---: | ---: | ---: | ---: |
| 1 | 32 bits | 16384 | 64 KiB |
| 2 | 64 bits | 8192 | 64 KiB |
| 4 | 128 bits | 4096 | 64 KiB |
| 8 | 256 bits | 2048 | 64 KiB |
| 16 | 512 bits | 1024 | 64 KiB |

上表是邏輯記憶體配置的數學關係，不代表所有設定都受 RFDC 支援。

### 4.3 邏輯 BRAM 與實體 BRAM

Simulink 中的矩陣與暫存器模擬的是 BRAM 的行為，不代表 FPGA 中只有一個實體 RAM block。Vivado 可以將多個實體 RAM block 組合成所需的 Width 與 Depth。實際資源用量、時序與可用配置須以 IP 設定及綜合報告確認。

## 5. 記憶體定址（Memory Addressing）

本例採用 Byte Addressing：Address 每增加 1 代表移動 1 Byte。每個 256-bit Word 佔 32 Bytes，因此連續 Word 的起始位址間隔為 32。

| Word Address | Byte Address | 佔用的 Byte 範圍 | MATLAB 矩陣欄位 |
| ---: | ---: | --- | --- |
| 0 | 0 | 0–31 | `mem(:,1)` |
| 1 | 32 | 32–63 | `mem(:,2)` |
| 2 | 64 | 64–95 | `mem(:,3)` |
| 3 | 96 | 96–127 | `mem(:,4)` |
| ⋮ | ⋮ | ⋮ | ⋮ |
| 2047 | 65504 | 65504–65535 | `mem(:,2048)` |

$$
\mathrm{addr}[k]=k\frac{W_{\mathrm{BRAM}}}{8}=32k
$$

MATLAB 的矩陣索引從 1 開始，故 BRAM 行為模型使用：

```matlab
index = 1 + double(addr)/32;
a = image(:, index);
```

若改用 Word Addressing，則位址可以是 0、1、2、3，並直接使用 `1 + double(addr)` 取得矩陣索引。

**Data Width 與 Address Width 不同。** 2048 個 Word 需要 11-bit Word Address；若表示完整 64 KiB 的 Byte Address，則需要 16 bits，其中對齊的 Word 起始位址低 5 bits 固定為 0。這不表示實體 BRAM 的原生位址端口一定採用 Byte Addressing。

## 6. Pipeline 與 Latency

Pipeline（管線化）是在處理路徑中加入暫存器，將工作分散到多個時脈週期。Latency（延遲）是資料從輸入到輸出所需的時間。

本例的 BRAM 行為模型具有兩級暫存器，DAC Read Register 再增加一級。

```mermaid
flowchart LR
    M["BRAM image"] --> A["Register a"] --> B["Register b"] --> Q["DAC register q"] --> O["Unpack IQ"]
```

在各級每個 PL Clock 執行一次的假設下：

| Clock | Byte Address | BRAM Output | Enable | DAC Register Output |
| ---: | ---: | --- | ---: | --- |
| 0 | 0 | 0 | 0 | 0 |
| 1 | 32 | 0 | 0 | 0 |
| 2 | 64 | D0 | 1 | 0 |
| 3 | 96 | D1 | 1 | D0 |
| 4 | 128 | D2 | 1 | D1 |
| 5 | 160 | D3 | 1 | D2 |

其中 D0、D1 等各代表一個完整的 256-bit Word。

$$
L_{\mathrm{total}}=2+1=3\ \mathrm{Clocks}
$$

$$
\tau=L_{\mathrm{total}}T_{\mathrm{clk}}=3\times4.8828125=14.6484375\ \mathrm{ns}
$$

第一筆資料需要等待 3 個 Clock，但管線填滿後，每個 Clock 仍可輸出一個 Word。**Latency 與 Throughput 並不相同。**

## 7. Timing Constraint

數位電路的 Register-to-Register 資料傳遞包含 Clock-to-Q delay、組合邏輯延遲、走線延遲以及下一級 Register 的 setup time。

```mermaid
flowchart LR
    A["Register A"] --> B["Combinational Logic + Routing"] --> C["Register B"]
```

簡化的 setup timing 條件（不含 clock skew 與 uncertainty）：

$$
T_{\mathrm{clk}}\ge T_{\mathrm{CQ}}+T_{\mathrm{logic}}+T_{\mathrm{routing}}+T_{\mathrm{setup}}
$$

提高 Clock Rate 會縮短 Clock Period，使時序條件更難滿足。透過平行化降低所需的 PL Clock，並透過 Pipeline 縮短單級關鍵路徑，通常有利於 Timing Closure；但平行化也可能增加資源及走線負擔。完整時序分析還必須考慮 hold timing 等其他限制。

## 8. RFDC 取樣率關係

以目前 Simulink 設定的 DAC 資料路徑為例：

```mermaid
flowchart TD
    A["PL Clock: 204.8 MHz"] -->|"8 complex samples per clock"| B["Baseband: 1638.4 MSPS"]
    B -->|"Interpolation x3"| C["DAC: 4915.2 MSPS"]
```

$$
f_{\mathrm{DAC}}=f_{\mathrm{clk}}P L_{\mathrm{interp}}
$$

$$
4915.2=204.8\times8\times3
$$

RFDC 是 RFSoC 內的專用硬體（Hard IP），所以一般 PL 邏輯不必直接運作在 DAC 的高速轉換時脈。PL 負責供應平行資料，RFDC 負責內插、混頻及數位類比轉換。

## 9. Simulink 實作案例

### 9.1 參數

| Parameter | Value |
| --- | ---: |
| DAC Sample Rate | 4915.2 MSPS |
| Interpolation Factor | 3 |
| Complex Baseband Sample Rate | 1638.4 MSPS |
| Samples per Clock | 8 |
| PL Clock | 204.8 MHz |
| PL Clock Period | 4.8828125 ns |
| Pulse Width | 10 μs |
| PRI | 100 μs |
| Valid Waveform Samples | 16384 |
| BRAM Width / Depth | 256 bits / 2048 Words |
| BRAM Read Latency | 2 Clocks |
| DAC Register Latency | 1 Clock |

### 9.2 資料路徑與控制路徑

```mermaid
flowchart TD
    subgraph Offline["MATLAB - offline preparation"]
        A["Complex waveform generation"] --> B["Quantize I/Q to int16"] --> C["Pack to uint32 and reshape"]
    end
    subgraph PL["Simulink - PL behavioral model"]
        M["BRAM image: 8 x 2048 uint32"] --> R["Block Memory: 2 clocks"] --> Q["DAC Read Register: 1 clock"] --> U["Unpack IQ"]
        K["Digital Clock: Ts_PL"] --> T["Pulse Timing"]
        T -->|"addr"| R
        T -->|"enable"| Q
    end
    C --> M
    U --> D["RFDC DAC: interpolation / mixing / conversion"]
```

Pulse Timing 每個 Clock 遞增 Byte Address 32，遍歷全部 2048 個 Word，隨後將 Address 設為 0。Enable 則補償 BRAM 的兩個 Clock 讀取延遲，控制 DAC Read Register 是否接收資料。

- 前 10 μs：2048 個 Clock，依序讀取完整波形。
- 後 90 μs：18432 個 Clock，BRAM 固定讀取 Address 0，DAC Read Register 輸出零值（考慮管線延遲後）。
- 下一個 PRI：重新從 Address 0 開始讀取。

Address 的 Scope 波形看起來是線性上升，其實是由 2048 個離散階梯構成，每級相差 32 Bytes。這個現象由循序讀取造成，與波形本身是否線性掃頻無關。

### 9.3 實作驗證與注意事項

已確認 BRAM 資料封裝反向驗證通過，Pulse Timing 修正後的發射區間符合 10 μs。BRAM 與 Register 的延遲已按程式邏輯確認；完整資料逐筆比對、Unpack IQ、RFDC 輸出及實體 FPGA 綜合時序仍需驗證。

本次排查曾遇到兩個問題：

- Digital Clock 預設 Sample Time 為 1 秒，與 RFDC 所需的 4.8828125 ns 不符；須設定為 PL Clock Period。
- Model Workspace 中的舊 `mem` 可能覆蓋新版資料；須確認實際使用的矩陣尺寸為 `8 × 2048`，而非舊版尺寸，並檢查初始化回呼是否重新載入舊檔案。

## 10. 公式速查與自我練習

| 觀念 | 公式 |
| --- | --- |
| Sample Rate | $f_s=P f_{\mathrm{clk}}$ |
| Clock Period | $T_{\mathrm{clk}}=1/f_{\mathrm{clk}}$ |
| Data Width | $W=P W_{\mathrm{sample}}$ |
| Throughput（連續傳輸） | $R=W f_{\mathrm{clk}}$ |
| BRAM Capacity | $C=WD$ |
| BRAM Depth（整除時） | $D=f_sT_{\mathrm{pulse}}/P$ |
| Byte Address（對齊） | $\mathrm{addr}[k]=kW/8$ |
| Pipeline Latency | $\tau=L T_{\mathrm{clk}}$ |
| DAC Sample Rate | $f_{\mathrm{DAC}}=f_{\mathrm{clk}}P L_{\mathrm{interp}}$ |

**練習：** 固定基頻取樣率 1638.4 MSPS、每組 I/Q 32 bits，若平行度從 8 改為 4，請計算 PL Clock、Data Width 與儲存 10 μs 波形所需的 BRAM Depth。

<details>
<summary>參考答案</summary>

- PL Clock：409.6 MHz
- Data Width：128 bits
- BRAM Depth：4096 Words
- 容量：64 KiB（不變）
- 理論資料吞吐量：52.4288 Gbps（不變）

</details>

---

**學習結論：** 平行化讓數位電路在相同資料吞吐量下以較低時脈工作，而 Pipeline 讓處理工作分散到多個階段。這些基本概念也適用於 AXI Stream、FIR 的 Super Sample Rate（SSR）架構，以及其他 FPGA 高速 DSP 設計。
