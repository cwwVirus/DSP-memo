# 數位電路實作筆記 02：Testbench、Golden Model 與 Bit-exact Verification

> **學習日期：** 2026-12-09  
> **實作環境：** AMD ZCU216 RFSoC、MATLAB / Simulink R2026b  
> **核心觀念：** 先建立理論預期輸出，再與待測電路的實際輸出逐筆比對，確認資料內容、順序與時序符合設計規格。

前一篇：[01 - Clock Rate、Sampling Rate、平行化與 BRAM](01_clock_sampling_parallel_bram.md)

## 目錄

1. [為什麼需要功能驗證？](#1-為什麼需要功能驗證)
2. [Bit-exact Verification](#2-bit-exact-verification)
3. [DUT、Testbench 與 Golden Model](#3-duttestbench-與-golden-model)
4. [本次 TX 實作與觀測點](#4-本次-tx-實作與觀測點)
5. [Pipeline 延遲與預期輸出](#5-pipeline-延遲與預期輸出)
6. [MATLAB 驗證程式](#6-matlab-驗證程式)
7. [實際測試結果](#7-實際測試結果)
8. [驗證範圍與限制](#8-驗證範圍與限制)
9. [重點整理與自我練習](#9-重點整理與自我練習)

## 1. 為什麼需要功能驗證？

設計完數位電路後，即使可以成功執行模擬，也不代表電路的功能一定正確。

以 BRAM 波形播放電路為例，我們需要確認：

- BRAM 是否讀取正確的 Address，資料有無遺失、重複或順序錯亂？
- Register 是否具有預期的 Clock 延遲？
- Enable 是否在正確的時間控制資料輸出與清零？
- I/Q 位元拆解及 signed 資料格式是否正確？

Scope 適合觀察波形、時間關係與異常現象，但無法保證每一筆資料都正確。如果 16384 個取樣點中只有一個數值出錯，肉眼很可能無法從波形上發現。

因此，本次使用程式建立預期資料，並與模擬輸出進行完整的逐筆比對。

## 2. Bit-exact Verification

Bit-exact Verification（位元精確驗證）要求待測電路的數位資料與參考資料完全一致。在資料型態、位元寬度與取樣時間均對齊的情況下，整數資料值相等也代表其位元表示相等。

例如：

```text
Reference :  10  20  30  40  50  60  70  80
DUT Output:  10  20  30  41  50  60  70  80
Comparison:  OK  OK  OK ERR  OK  OK  OK  OK
Result    :  FAIL (1 mismatched element)
```

定義參考輸出 $y_{\mathrm{ref}}[n]$ 與實際輸出 $y_{\mathrm{DUT}}[n]$，可使用以下條件判斷：

$$
y_{\mathrm{DUT}}[n]=y_{\mathrm{ref}}[n],\quad \forall n
$$

資料錯誤數可寫為：

$$
N_{\mathrm{err}}=\sum_{n=0}^{N-1}\mathbf{1}\{y_{\mathrm{DUT}}[n]\ne y_{\mathrm{ref}}[n]\}
$$

其中指示函數在資料不相等時為 1，否則為 0。若 $N_{\mathrm{err}}=0$，則通過這項資料比對。

在 MATLAB 中可以寫成：

```matlab
errors = nnz(actual ~= expected);
```

`~=` 逐元素比較是否不相等，`nnz` 計算非零元素的數量。這裡統計的是**不相等的資料元素數量**，不是有多少個 bit 翻轉；若需要統計錯誤 bit 數，則需要另外對位元表示進行 XOR 與 bit count。

### 與 MSE 的差異

| 驗證方式 | 核心概念 | 適用情境 |
| --- | --- | --- |
| Bit-exact | 每筆資料完全相同，不容許差異 | BRAM、FIFO、Register、資料封裝與拆解 |
| MSE | 平均平方誤差，可依需求設定容許範圍 | 浮點數 DSP、訊號校正、近似運算 |

$$
\mathrm{MSE}=\frac{1}{N}\sum_{n=0}^{N-1}|y_{\mathrm{DUT}}[n]-y_{\mathrm{ref}}[n]|^2
$$

Bit-exact 與 MSE 並非互斥：若要驗證定點 FIR 等運算，也可以建立包含相同量化與捨入規則的參考模型，再做 Bit-exact 比對。

## 3. DUT、Testbench 與 Golden Model

| 名詞 | 定義 | 本次對應 |
| --- | --- | --- |
| DUT (Design Under Test) | 被測試的電路或模型 | Pulse Timing、BRAM、DAC Read Register、Unpack IQ |
| Test Stimulus | 提供給 DUT 的測試輸入 | 已封裝的 Chirp 波形、時脈及 PRI 設定 |
| Golden Model | 根據規格建立預期輸出的參考模型 | MATLAB 中依據位址、三個 Clock 延遲與 I/Q 格式計算的預期資料 |
| Testbench | 提供刺激、觀察輸出與檢查結果的測試環境 | Simulink 模型、To Workspace 與 MATLAB 驗證腳本 |
| Functional Verification | 確認 DUT 的功能符合設計規格 | 比較實際輸出與預期輸出，產生 PASS / FAIL |

```mermaid
flowchart TD
    A[Design Specification] --> B[Golden Model]
    A --> C[Test Stimulus]
    C --> B
    C --> D[DUT: Simulink Digital Circuit]
    B --> E[Expected Output]
    D --> F[Actual Output]
    E --> G[Comparator]
    F --> G
    G --> H{Data Match?}
    H -->|Yes| I[PASS]
    H -->|No| J[FAIL and Debug]
```

**白話理解：** DUT 就是要檢查的電路；Golden Model 是答案；Testbench 負責出題、收集答案並判分。

Golden Model 應盡可能依照規格獨立建立，而不是直接複製 DUT 的內部程式，以降低兩邊同時犯相同錯誤卻得到 PASS 的風險。本次以已封裝的 BRAM Image 為起點，驗證後續數位資料流，並不驗證 Image 本身是否正確生成 LFM。

## 4. 本次 TX 實作與觀測點

本例為 Simulink 行為層級的 TX 波形播放電路。為隔離 TX 問題，本次先停用 ADC 接收端。

| 參數 | 設定 |
| --- | ---: |
| Baseband Sampling Rate | 1638.4 MSPS |
| PL Clock Rate | 204.8 MHz |
| PL Clock Period | 4.8828125 ns |
| Samples per Clock | 8 組複數 I/Q |
| I/Q 格式 | I、Q 各為 int16 |
| BRAM Data Width | 256 bits |
| BRAM Depth | 2048 words |
| BRAM Image | 8 × 2048 uint32 |
| Pulse Width | 10 μs |
| PRI | 100 μs |
| BRAM 讀取延遲 | 2 Clocks |
| DAC Read Register 延遲 | 1 Clock |

```mermaid
flowchart TD
    M[BRAM Image] --> B[Block Memory]
    T[Pulse Timing] -->|Address| B
    T -->|Enable| R[DAC Read Register]
    B --> R
    R --> U[Unpack IQ]
    R --> L1[To Workspace: tx_bus]
    U -->|I| L2[To Workspace: tx_i]
    U -->|Q| L3[To Workspace: tx_q]
    U -->|I, Q, Valid| D[RFDC DAC]
```

三個 To Workspace Block 設定為 Timeseries、Decimation = 1、Sample time = -1（Inherited），記錄一個完整 PRI，Stop Time = `100e-6`。

| 觀測點 | 每個 Clock 的資料 | 完整記錄維度（實測） |
| --- | --- | --- |
| tx_bus | 8 × 1 uint32 | 8 × 1 × 20481 |
| tx_i | 8 × 1 int16 | 8 × 1 × 20481 |
| tx_q | 8 × 1 int16 | 8 × 1 × 20481 |

一個 PRI 具有 20480 個 PL Clock 週期，但記錄包含起點和終點，因此有 20481 個時間點。

$$
N_{\mathrm{PRI}}=\frac{100\ \mu\mathrm{s}}{4.8828125\ \mathrm{ns}}=20480
$$

## 5. Pipeline 延遲與預期輸出

### 5.1 為什麼不能直接比較原始資料？

BRAM 的讀取延遲為 2 Clocks，DAC Read Register 再增加 1 Clock，所以總延遲為：

$$
L=2+1=3\ \mathrm{Clocks}
$$

$$
\tau=L T_{\mathrm{PL}}=14.6484375\ \mathrm{ns}
$$

令 $D_j$ 代表 BRAM 的第 $j$ 組 256-bit 資料（從 0 開始編號）：

| Clock Index | 0 | 1 | 2 | 3 | 4 | 5 |
| --- | --- | --- | --- | --- | --- | --- |
| Address (bytes) | 0 | 32 | 64 | 96 | 128 | 160 |
| BRAM Output | 0 | 0 | D0 | D1 | D2 | D3 |
| DAC Register Output | 0 | 0 | 0 | D0 | D1 | D2 |

因此第一筆有效資料在 Clock 3 輸出，最後一筆在 Clock 2050 輸出，總共 2048 個有效 Clock。


### 5.2 建立預期資料（Golden Model）

定義以下參數：

- $k$：從 0 開始的 Clock Index。
- $P$：每個 PRI 的 Clock 數，本系統為 20480。
- $D$：BRAM Depth，本系統為 2048。
- $L$：Pipeline Latency，本系統為 3 Clocks。

考慮 Pipeline Latency 後，計算對應的 BRAM Word Index：

```math
j[k] = (k-L) \bmod P
```

接著依照目前的 Clock Index，判斷是否處於有效資料輸出期間。

**情況一：有效資料輸出期間**

當滿足以下條件：

```math
k \geq L,\quad 0 \leq j[k] < D
```

預期輸出為：

```math
\mathbf{b}_{ref}[k] = \mathbf{m}[j[k]]
```

**情況二：初始化或閒置期間**

當上述條件不成立時，預期輸出為：

```math
\mathbf{b}_{ref}[k] = \mathbf{0}
```

其中：

- $\mathbf{b}_{ref}[k]$：第 $k$ 個 Clock 的預期輸出資料。
- $\mathbf{m}[j]$：BRAM 中第 $j$ 個 Word。
- 每個 Word 包含 8 個 uint32 元素，共 256 bits。
- 每個 uint32 元素儲存一組 16-bit I 與 16-bit Q 資料。

對應的 MATLAB 程式如下：

```matlab
k_delay = mod(clk-LATENCY,N_PRI);

active = (clk >= LATENCY) & ...
         (k_delay < N_BRAM);

bus_expected = zeros(8,N_CLK,'uint32');

bus_expected(:,active) = ...
    mem_ref(:,k_delay(active)+1);
```

此方法直接根據設計規格建立預期輸出，而不需要重新模擬
BRAM 與 Register 的內部行為，因此可以作為功能驗證的
Golden Model。

### 5.3 預期 I/Q 拆解

每個 Word 內的單一 uint32 格式為：

```text
bit 31                      16 15                       0
+-----------------------------+-------------------------+
|          Q (int16)          |        I (int16)        |
+-----------------------------+-------------------------+
```

使用 Bit Mask 取出低 16 bits，使用 Bit Shift 取出高 16 bits，最後使用 `typecast` 重新解讀為 int16，保留二補數表示。

```matlab
I = typecast(uint16(bitand(packed,uint32(65535))),'int16');
Q = typecast(uint16(bitshift(packed,-16)),'int16');
```

## 6. MATLAB 驗證程式

以下以實際通過測試的 `TX_Data_Verification.m` 為基礎，保留原本的比對邏輯，另補上資料維度、資料型態及完整時間網格的 assertions，讓測試失敗時更容易定位問題。新增的 assertions 尚未在原本 Simulink 環境重跑驗證。

執行前：

1. 確認 `ZCU216_BRAM_Image.mat` 位於 MATLAB Current Folder 或 MATLAB Path。
2. Simulink Stop Time 設為 `100e-6`，三個觀測點的 Save format 設為 Timeseries。
3. 完成模擬，確認 Workspace 中存在 `out.tx_bus`、`out.tx_i`、`out.tx_q`。

```matlab
%% TX_Data_Verification.m
clc;

%% 1. Load reference BRAM image
ref = load('ZCU216_BRAM_Image.mat');
mem_ref = ref.mem;
Ts_PL = ref.Ts;
N_PRI = ref.N_PRI_CLK;
N_BRAM = size(mem_ref,2);
LATENCY = 3;

assert(isa(mem_ref,'uint32') && size(mem_ref,1)==8, ...
    'Unexpected BRAM image format');

%% 2. Extract simulation data
assert(isa(out.tx_bus.Data,'uint32') && ...
       isa(out.tx_i.Data,'int16') && ...
       isa(out.tx_q.Data,'int16'), 'Unexpected data type');

t = out.tx_bus.Time(:);
N_CLK = numel(t);

assert(isequal(size(out.tx_bus.Data),[8 1 N_CLK]) && ...
       isequal(size(out.tx_i.Data),[8 1 N_CLK]) && ...
       isequal(size(out.tx_q.Data),[8 1 N_CLK]), ...
       'Unexpected logged data dimensions');

tx_bus = reshape(out.tx_bus.Data,8,[]);
tx_i   = reshape(out.tx_i.Data,8,[]);
tx_q   = reshape(out.tx_q.Data,8,[]);

%% 3. Verify time alignment
assert(isequal(t,out.tx_i.Time(:)), 'I data time mismatch');
assert(isequal(t,out.tx_q.Time(:)), 'Q data time mismatch');

clk = round(t/Ts_PL);
assert(all(abs(t-clk*Ts_PL)<Ts_PL*1e-6), ...
    'PL clock time mismatch');
assert(isequal(clk,(0:N_PRI).'), ...
    'Missing/duplicate records or unexpected stop time');

%% 4. Golden model: expected packed data
bus_expected = zeros(8,N_CLK,'uint32');
k_delay = mod(clk-LATENCY,N_PRI);
active = (clk>=LATENCY) & (k_delay<N_BRAM);

bus_expected(:,active) = mem_ref(:,k_delay(active)+1);

%% 5. Golden model: expected I and Q
% I: lower 16 bits, Q: upper 16 bits
I_bits = uint16(bitand(bus_expected(:),uint32(65535)));
Q_bits = uint16(bitshift(bus_expected(:),-16));

i_expected = reshape(typecast(I_bits,'int16'),8,[]);
q_expected = reshape(typecast(Q_bits,'int16'),8,[]);

%% 6. Bit-exact comparisons
bus_errors = nnz(tx_bus ~= bus_expected);
i_errors = nnz(tx_i ~= i_expected);
q_errors = nnz(tx_q ~= q_expected);

%% 7. Idle-period verification
idle_bus_errors = nnz(tx_bus(:,~active));
idle_i_errors = nnz(tx_i(:,~active));
idle_q_errors = nnz(tx_q(:,~active));

%% 8. Print results
fprintf('\n========== TX Verification ==========\n');
fprintf('PL Clock           : %.4f MHz\n',1/Ts_PL/1e6);
fprintf('Total Records      : %d\n',N_CLK);
fprintf('Active Clocks      : %d\n',nnz(active));
fprintf('Active IQ Samples  : %d\n',nnz(active)*8);
fprintf('Pulse Width        : %.6f us\n',nnz(active)*Ts_PL*1e6);
fprintf('Expected Latency   : %.6f ns\n',LATENCY*Ts_PL*1e9);

fprintf('\n--- Data Verification ---\n');
fprintf('Packed Bus Errors  : %d\n',bus_errors);
fprintf('I Data Errors      : %d\n',i_errors);
fprintf('Q Data Errors      : %d\n',q_errors);

fprintf('\n--- Idle Verification ---\n');
fprintf('Idle Bus Errors    : %d\n',idle_bus_errors);
fprintf('Idle I Errors      : %d\n',idle_i_errors);
fprintf('Idle Q Errors      : %d\n',idle_q_errors);

if all([bus_errors,i_errors,q_errors, ...
        idle_bus_errors,idle_i_errors,idle_q_errors]==0)
    fprintf('\nFINAL RESULT: PASS\n');
else
    fprintf('\nFINAL RESULT: FAIL\n');
end
fprintf('=====================================\n');
```

如果發生 FAIL，可用以下方式定位第一個不一致的資料：

```matlab
[lane,col] = find(tx_bus ~= bus_expected,1,'first');
if ~isempty(lane)
    fprintf('First mismatch: clock=%d, lane=%d\n',clk(col),lane);
    fprintf('Actual=0x%08X, Expected=0x%08X\n', ...
        tx_bus(lane,col),bus_expected(lane,col));
end
```

其中 `lane` 是從 1 開始的 MATLAB 列索引，Clock Index 則從 0 開始。若 Bus 完全一致但 I/Q 仍有錯誤，應優先檢查 Unpack IQ 的位元順序及 signed 格式。

## 7. 實際測試結果

以下為本次原始驗證腳本實際輸出的結果，而非理論預測：

```text
========== TX Verification ==========
PL Clock           : 204.8000 MHz
Total Records      : 20481
Active Clocks      : 2048
Active IQ Samples  : 16384
Pulse Width        : 10.000000 us
Expected Latency   : 14.648438 ns

--- Data Verification ---
Packed Bus Errors  : 0
I Data Errors      : 0
Q Data Errors      : 0

--- Idle Verification ---
Idle Bus Errors    : 0
Idle I Errors      : 0
Idle Q Errors      : 0

FINAL RESULT: PASS
=====================================
```

每條資料路徑比較的資料元素數量為：

$$
20481\times 8=163848
$$

其中有效區間包含 16384 組複數 I/Q，其餘為延遲及閒置期間的零值（包括記錄終點）。

- Packed Bus Errors = 0：資料內容與預期讀取順序、延遲一致。
- I/Q Data Errors = 0：I/Q 拆解與預期的位元格式一致。
- Idle Errors = 0：所有預期閒置時間點皆為零值。

注意：輸出的 Active Clocks、Pulse Width、Expected Latency 是依設計規格與預期遮罩計算的數字，而不是獨立由實際波形估測所得。實際資料逐筆比對全部一致，才是支持這些時序規格的證據。

## 8. 驗證範圍與限制

本次 PASS 的正確解讀是：**在目前測試波形與模擬時間範圍內，從 BRAM Image 到 Unpack IQ 輸出的數位資料，與預期結果完全一致。**

不代表下列項目已經完成驗證：

- 原始 Chirp 的浮點波形設計、量化精度或 BRAM Image 生成本身的獨立驗證。
- RFDC 的 Valid/Ready 等介面握手行為（本次未逐點記錄 Valid）。
- 下一個 PRI 的完整發射、其他記憶體內容、不同 Pulse Width 或異常輸入情境。
- RFDC 的內插、NCO 混頻、DAC 類比輸出與實體硬體效應。
- FPGA 的 Timing Closure、Setup/Hold Timing 或實際硬體功能。

後續可再針對不同 PRI、全零/全幅度/正負極值、遞增測試資料等增加測試案例，避免只對單一波形有效。

下一階段應驗證 RFDC 輸出的實際取樣率、時域脈波、FFT 頻譜與 STFT 掃頻方向。對數位運算若需要精確比對，仍可另建包含量化與濾波器響應的參考模型；不能把本次 BRAM 的 Bit-exact PASS 直接延伸到 RFDC 或硬體。

## 9. 重點整理與自我練習

### 核心觀念

- **先訂規格，再建立預期結果，最後與實際輸出比較。**
- 比對前必須確認資料型態、維度、時序與 Pipeline Latency。
- Bit-exact 驗證不容許數位資料值存在差異。
- PASS 只代表已執行測試範圍內符合預期，不等於電路的所有功能與硬體皆正確。
- Scope、數值比對、時序驗證與實體硬體測試是互補的驗證方式。

### 自我練習

1. 若 BRAM 讀取延遲從 2 Clocks 改為 3 Clocks，而 DAC Read Register 維持 1 Clock，Golden Model 需如何修改？
2. 若 Packed Bus Errors = 0，但 I/Q Errors 皆大於零，應優先檢查哪個模組？
3. 若只有 Idle Errors 大於零，應優先檢查哪個控制訊號或時序？
4. 若要驗證第二個 PRI 也能正確播放波形，模擬時間與時間網格 assertion 需要如何調整？

<details>
<summary>參考答案</summary>

1. 總延遲變成 4 Clocks，Golden Model 的 `LATENCY` 改為 4；實際控制電路的 Enable 也要配合 BRAM 延遲調整。
2. Unpack IQ：檢查 I/Q 的高低位元、typecast 與資料排列。
3. 檢查 Pulse Timing 的 Enable、延遲補償與 DAC Read Register 的清零邏輯。
4. Stop Time 至少延長到第二個脈波結束後，例如模擬 200 μs；將時間網格檢查改為 `(0:2*N_PRI).'`，並使用既有的 modulo 邏輯產生週期性預期資料。

</details>

**本日結論：數位電路能成功執行，不等於功能正確；必須有可重現、可量化的驗證結果，才能建立對設計的信心。**
