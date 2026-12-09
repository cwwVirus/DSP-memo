# 數位電路實作筆記 04：Nyquist Zone、NCO 與頻譜搬移

> **實作環境：** AMD ZCU216 RFSoC、MATLAB / Simulink R2026b  
> **核心觀念：** 設定 NCO 不只是為了將訊號搬到目標頻帶，也要確保頻譜方向正確。  
> **實驗狀態：** TX 已通過基本驗證；RX 已成功接收基頻訊號，但觀察到掃頻方向反轉，修正後尚待驗證。

前一篇：[03 - RFDC 取樣率、時脈與 TX/RX 速率設計](03_rfdc_clock_sampling_rate_design.md)

## 1. Nyquist Frequency 與 Nyquist Zone

### 1.1 定義

取樣率為 fs（samples/sec）時，Nyquist Frequency 為：

```math
f_N=\frac{f_s}{2}
```

Nyquist Zone 是將正的類比頻率軸，每隔 fs/2 劃分成一個區間。

```math
\frac{(m-1)f_s}{2}\leq f<\frac{mf_s}{2}
```

其中 m 為正整數，代表第 m 個 Nyquist Zone。

本系統 ADC 取樣率為 2457.6 MSPS，每個區間寬度為 1228.8 MHz。

| Nyquist Zone | 類比頻率範圍（MHz） | 實數取樣後單邊頻率方向 |
|---|---:|---|
| Zone 1 | 0–1228.8 | 保留 |
| Zone 2 | 1228.8–2457.6 | 反轉 |
| Zone 3 | 2457.6–3686.4 | 保留 |
| Zone 4 | 3686.4–4915.2 | 反轉 |

![Nyquist Zone and aliasing](assets/04_01_nyquist_zone_aliasing.png)

**圖 1. Nyquist Zone 的頻率折返關係。** 橫軸為類比輸入頻率，縱軸為實數取樣後的單邊頻率。奇數區斜率為正；偶數區斜率為負。因此，若訊號完整位於單一偶數區，折返到第一區後頻率排列方向會反轉。

### 1.2 為什麼會折返？

離散時間訊號的數位頻率具有以取樣率為週期的等價性。對整數 k 而言：

```math
\exp\left(j2\pi\frac{(f+kf_s)n}{f_s}\right)=\exp\left(j2\pi\frac{fn}{f_s}\right)
```

實數訊號的正負頻率又互為共軛鏡像，因此單邊觀察時可以將頻率折返至 0 到 fs/2。

第一區：

```math
f_{alias}=f_{in}
```

第二區：

```math
f_{alias}=f_s-f_{in}
```

例如 1757.6 MHz 與 2357.6 MHz 分別映射到 700 MHz 與 100 MHz。原本較高的類比頻率，反而對應到較低的取樣後正頻率。

注意：這是對實數 ADC 的單邊頻率而言。對雙邊數位頻譜，首先將頻率以 fs 為週期折回 −fs/2 至 +fs/2，再利用實數訊號的共軛對稱性取得單邊頻率。

注意：頻率折返不一定等同於資訊已遺失。若只選取一個適當的類比頻帶，且其折返頻譜不與其他訊號重疊，可利用 Bandpass Sampling。若有不同頻帶重疊，單靠數位混頻無法將它們完整分離。

### 1.3 頻率折返的一般公式

先將任意類比頻率映射到數位雙邊頻率區間：

```math
f_d=\left((f_{in}+f_s/2)\bmod f_s\right)-f_s/2
```

對實數 ADC，單邊頻率為：

```math
f_{alias}=|f_d|
```

Nyquist Zone 描述的是**類比輸入頻率相對於取樣率的位置**，不是 PL Clock 的區間，也不是混頻器主動搬移頻譜的操作。奇數區與偶數區的方向規則，指完整位於某一區的頻帶折返至單邊頻譜時的排列方向。

## 2. 例子一：Single Tone（單頻正弦波）

先從最簡單的訊號開始：一個頻率固定、沒有掃頻的實數餘弦波。為方便計算，此例暫時假設 ADC 為 1000 MSPS，而不是目前 RFSoC 的實際設定。

```math
f_s=1000\ \mathrm{MSPS},\qquad T_s=1\ \mathrm{ns}
```

因此 Zone 1 為 0–500 MHz，Zone 2 為 500–1000 MHz。比較振幅均為 1、初相位均為 0 的兩個類比訊號：

```math
x_1(t)=\cos(2\pi\cdot300\times10^6t)
```

```math
x_2(t)=\cos(2\pi\cdot700\times10^6t)
```

### 2.1 從取樣點理解 Aliasing

將時間代入每一個取樣時刻：

```math
t=nT_s=\frac{n}{f_s}
```

對 300 MHz（Zone 1）：

```math
x_1[n]=\cos(2\pi\cdot0.3n)
```

對 700 MHz（Zone 2）：

```math
x_2[n]=\cos(2\pi\cdot0.7n)
=\cos(2\pi n-2\pi\cdot0.3n)
=\cos(2\pi\cdot0.3n)
```

因為 n 為整數，且 cosine 是偶函數，所以這兩組原本完全不同的類比波形，經過取樣後卻得到完全相同的數列。

```math
x_1[n]=x_2[n]
```

![Single tone sampling and aliasing](assets/04_05_single_tone_aliasing.png)

**圖 2. Single Tone 的時域取樣與單邊頻率映射。** 左側藍色與橘色曲線是不同的連續時間餘弦波，深色取樣點卻完全重合。右側表示兩個頻率均對應到 300 MHz 的單邊數位頻率。右圖線條為頻率位置示意，不是實測 FFT 振幅。

### 2.2 從頻域理解 Nyquist Zone

| 類比輸入 | Nyquist Zone | 雙邊折返（原正頻率） | 單邊頻率 |
|---:|---|---:|---:|
| 300 MHz | Zone 1 | +300 MHz | 300 MHz |
| 700 MHz | Zone 2 | −300 MHz | 300 MHz |
| 1300 MHz | Zone 3 | +300 MHz | 300 MHz |
| 1700 MHz | Zone 4 | −300 MHz | 300 MHz |

單邊 FFT 無法單獨判斷原本是哪一個類比頻率。這是為什麼類比抗混疊濾波或頻帶選擇如此重要。

若初相位不為零，Zone 2 取樣後以正頻率餘弦表示時，相位符號也會反轉：

```math
\cos(2\pi\cdot0.7n+\phi)=\cos(2\pi\cdot0.3n-\phi)
```

因此不能說任意相位的 300 MHz 與 700 MHz 都會得到完全相同的樣本。上方圖中的完全重合以同振幅、零初相位為條件。Single Tone 本身沒有掃頻方向；若要理解頻譜排列反轉的效果，需要觀察有頻寬的訊號。

**本例核心觀念：** Nyquist Zone 讓我們預測一個類比頻率在 ADC 取樣後會出現在哪裡；同一個數位頻率不一定只對應一個類比頻率。

## 3. 例子二：本系統的 Up / Down Chirp（寬頻訊號）

Single Tone 只有一個固定頻率。Chirp 的瞬時頻率則會隨時間變化，因此可以直觀看到頻率排列是否反轉。本系統使用頻寬 600 MHz、脈波寬度 10 µs 的 LFM 訊號。Up Chirp 是對照案例，目前實際 TX 已驗證的是 Down Chirp。

| 參數 | 數值 |
|---|---:|
| ADC Sampling Rate | 2457.6 MSPS |
| Nyquist Frequency | 1228.8 MHz |
| RF Center Frequency | 400 MHz |
| RF Bandwidth | 600 MHz |
| Pulse Width | 10 µs |
| RX Baseband Sampling Rate | 819.2 MSPS |

掃頻速率的絕對值為：

```math
K=\frac{B}{T_p}=\frac{600\ \mathrm{MHz}}{10\ \mu\mathrm{s}}=60\ \mathrm{MHz}/\mu\mathrm{s}
```

以 t 的單位為秒表示 RF 瞬時頻率：

```math
f_{up}(t)=100\times10^6+Kt
```

```math
f_{down}(t)=700\times10^6-Kt
```

其中 K = 6 × 10^13 Hz/s，t 由 0 至 10 µs（終點為理論掃頻邊界）。

### 3.1 Zone 1：目前的 RF 訊號

有用 RF 頻帶為 100–700 MHz，完整落在 0–1228.8 MHz 的第一 Nyquist Zone。

```math
f_{alias}=f_{in}
```

所以實數 ADC 取樣後的正頻率方向仍然不變：Up Chirp 由 100 掃至 700 MHz，Down Chirp 由 700 掃至 100 MHz。此時尚未進行 NCO 混頻。

### 3.2 Zone 2：將相同頻寬移至較高頻帶的假想例子

保持 ADC 取樣率及頻寬不變，將類比中心頻率改成 2057.6 MHz，使有用頻帶位於 1757.6–2357.6 MHz（完整落在第二區）。此處只作取樣理論對照，並非已實作的 RF 設定。

```math
f_{alias}=2457.6-f_{in}\qquad(\mathrm{MHz})
```

Up Chirp：1757.6 → 2357.6 MHz，折返後變成 700 → 100 MHz。

Down Chirp：2357.6 → 1757.6 MHz，折返後變成 100 → 700 MHz。

因為第二區的映射斜率為 −1，所以頻率排列方向反轉，但只要沒有頻帶重疊，600 MHz 的頻寬仍然保留。

![Wideband chirp sampling in zone 1 and zone 2](assets/04_06_wideband_chirp_zones.png)

**圖 3. Up / Down Chirp 在兩個 Nyquist Zone 的理論時頻變化。** 藍線追蹤原始 Down Chirp，橘線追蹤原始 Up Chirp。左欄是類比 RF；中欄是實數 ADC 取樣後的正頻率；右欄是選擇適當有效 NCO 並低通濾波後的複數基頻。第二區在中欄出現方向反轉，選擇共軛頻帶可使右欄恢復原始掃頻方向。曲線為理論瞬時頻率，並非 STFT 實測圖。

| 原始 Chirp | Zone 1 取樣後 | Zone 2 取樣後（正頻率） |
|---|---|---|
| Up Chirp | 100 → 700 MHz（Up） | 700 → 100 MHz（Down） |
| Down Chirp | 700 → 100 MHz（Down） | 100 → 700 MHz（Up） |

**本例核心觀念：** 對寬頻訊號而言，Nyquist Zone 不只影響頻譜的位置，也影響整個頻帶的排列方向。若訊號跨越 Nyquist Zone 邊界，則不同部分可能互相折疊、重疊，不能直接套用整段頻帶反轉的規則。

## 4. 從 Nyquist Zone 進入 NCO 與頻譜搬移

前兩個例子先說明了 ADC 取樣本身的作用。接下來要討論的是另一個獨立操作：**NCO 混頻**。這個操作決定要將哪一側頻譜搬到 DC，並藉由濾波保留有用基頻。單純頻譜平移不會改變掃頻斜率；選擇共軛鏡像才會使斜率反向。

### 4.1 複數指數的乘法會搬移頻譜

令 x(t) 的傅立葉轉換為 X(f)。乘上一個頻率為 f0 的複數指數，則有：

```math
x(t)e^{j2\pi f_0t}\ \longleftrightarrow\ X(f-f_0)
```

- f0 > 0：頻譜向右搬移。
- f0 < 0：頻譜向左搬移。

NCO（Numerically Controlled Oscillator）在數位系統內產生可控制頻率及相位的振盪訊號。Fine Mixer 則利用這個訊號進行數位升頻或降頻。

概念上，對取樣率為 fs 的數位訊號：

```math
y[n]=x[n]e^{j2\pi f_{NCO}n/f_s}
```

單純頻譜搬移不會改變取樣率，也不會反轉原本的掃頻斜率。真正造成方向相反的是選取了原訊號的共軛頻譜。

### 4.2 為什麼實數 RF 訊號有正頻率與負頻率？

假設複數基頻訊號為 s(t)，中心頻率為 fc 的實數 RF 訊號可表示為：

```math
x_{RF}(t)=\mathrm{Re}\{s(t)e^{j2\pi f_ct}\}
```

利用實部的定義：

```math
x_{RF}(t)=\frac{1}{2}\left[s(t)e^{j2\pi f_ct}+s^*(t)e^{-j2\pi f_ct}\right]
```

因此雙邊頻譜為：

```math
X_{RF}(f)=\frac{1}{2}\left[S(f-f_c)+S^*(-f-f_c)\right]
```

兩個頻帶互為共軛鏡像。對本次 RF Down Chirp 而言，正頻率從 700 MHz 掃至 100 MHz，負頻率則從 −700 MHz 掃至 −100 MHz。

### 4.3 NCO 正負號如何決定保留哪個頻帶？

![NCO spectrum translation](assets/04_02_nco_spectrum_translation.png)

**圖 4. 實數 RF 頻譜與 NCO 的正負號。** 矩形代表理想頻帶，箭頭表示瞬時頻率隨時間的掃動方向；不是實際 FFT 幅度。以 −400 MHz 混頻時正頻帶被搬到 DC；以 +400 MHz 混頻時負頻帶被搬到 DC。另一側頻帶由 DDC 的濾波器抑制。

**情況 A：NCO = −400 MHz**

```math
x_{RF}(t)e^{-j2\pi f_ct}=\frac{1}{2}s(t)+\frac{1}{2}s^*(t)e^{-j4\pi f_ct}
```

理想低通濾波後：

```math
y_{BB}(t)=\frac{1}{2}s(t)
```

因此頻譜方向保留，700 − 400 = +300 MHz；100 − 400 = −300 MHz。

**情況 B：NCO = +400 MHz**

```math
x_{RF}(t)e^{j2\pi f_ct}=\frac{1}{2}s(t)e^{j4\pi f_ct}+\frac{1}{2}s^*(t)
```

理想低通濾波後：

```math
y_{BB}(t)=\frac{1}{2}s^*(t)
```

因此負頻率頻帶搬到 DC，−700 + 400 = −300 MHz；−100 + 400 = +300 MHz。

複數共軛的傅立葉轉換關係是：

```math
s^*(t)\ \longleftrightarrow\ S^*(-f)
```

這就是為什麼得到相反的掃頻方向。上述 1/2 為理想混頻推導結果，不代表實際 RFDC 的固定增益；硬體及模擬模型還包含數位縮放、濾波和量化。

![Chirp direction with NCO signs](assets/04_03_chirp_direction.png)

**圖 5. NCO 設定與 Chirp 掃頻方向。** 左圖為 TX RF 的理論瞬時頻率；中圖為負 NCO 還原的理論 Down Chirp；右圖為正 NCO 選取共軛頻帶後的理論 Up Chirp，與目前 RX Spectrogram 的觀察相符。

## 5. 第二 Nyquist Zone：為什麼 NCO 符號要反過來？

以下是假想例子，僅用來理解取樣與混頻，不是本次實驗量測結果。

ADC 取樣率仍為 2457.6 MSPS，假設類比 Down Chirp 從 2357.6 MHz 掃至 1757.6 MHz，中心為 2057.6 MHz，位於第二 Nyquist Zone。

第一次反轉：實數取樣折返至第一區。

```math
f_{alias}=2457.6-f_{in}
```

因此正頻率由 100 MHz 掃至 700 MHz，成為 Up Chirp。

第二次反轉：選取折返後的負頻率共軛頻帶，從 −100 MHz 掃至 −700 MHz，再以有效 NCO +400 MHz 搬移至 DC。

```math
-100+400=300\ \mathrm{MHz}
```

```math
-700+400=-300\ \mathrm{MHz}
```

因此恢復為 +300 → −300 MHz 的 Down Chirp。

![Zone 2 double spectral inversion](assets/04_04_zone2_double_inversion.png)

**圖 6. 第二區的兩次反轉。** 取樣使單邊頻率方向反轉一次，選取共軛頻帶再反轉一次。結果可恢復原始掃頻方向。這裡的 +400 MHz 是折返後的有效數位 NCO，不代表所有 GUI 或 API 對高區間的輸入數值都相同。

## 6. RFDC NCO 的設定原則（AMD PG269）

AMD PG269 v2.6 的 *NCO Frequency Conversion* 說明，若要避免原始頻譜方向反轉，應依目標類比頻帶所在的 Nyquist Zone 選擇 NCO 設定。

| 類比頻帶位置 | DAC 升頻 NCO 設定原則 | ADC 降頻 NCO 設定原則 |
|---|---|---|
| 奇數 Zone（1、3、5…） | 正 | 負 |
| 偶數 Zone（2、4、6…） | 負 | 正 |

這是官方文件描述的設定原則，尤其對高於第一 Nyquist Zone 的頻率，須分清楚 GUI/API 設定值、折返後中心頻率和有效數位 NCO。官方特別限制：DAC 的高區間 NCO 自動符號換算規則適用於設定頻率超出第一雙邊 Nyquist 區間（±fs/2）的情況；不能把表格視為任意 RF 系統的通則。

NCO 的有效數位頻率範圍是 −fs/2 至 +fs/2。高區間操作需要先確認折返頻率、RFDC datapath mode、類比輸入／輸出頻寬及實際軟體介面如何換算頻率；不可只依表格改正負號。

**設計目的：** 不只讓中心頻率正確，也要維持複數基頻的頻譜方向，避免將原始訊號與共軛鏡像混淆。

## 7. 回到本次 1T1R Loopback Debug

### 7.1 實際觀察：為什麼 Down Chirp 變成 Up Chirp？

在 1T1R Loopback 的 Simulink 模型中，TX 成功產生 700 → 100 MHz 的 RF Down Chirp，RX 也成功將訊號搬移到以 DC 為中心的複數基頻。然而，RX 的 Spectrogram 顯示掃頻方向為 −300 → +300 MHz，與預期的 +300 → −300 MHz 相反。

| 項目 | TX | RX |
|---|---:|---:|
| DAC / ADC 取樣率 | 4915.2 MSPS | 2457.6 MSPS |
| Interpolation / Decimation | ×3 | ÷3 |
| 複數基頻取樣率 | 1638.4 MSPS | 819.2 MSPS |
| Mixer Mode | I/Q → Real | Real → I/Q |
| 當時設定的 NCO | +400 MHz | +400 MHz |
| 預期基頻掃頻方向 | +300 → −300 MHz | +300 → −300 MHz |
| 實際觀察 | RF 700 → 100 MHz | 基頻 −300 → +300 MHz |

中心頻率與頻寬正確，不代表訊號完全正確。FFT Magnitude 可以確認頻帶位置，卻不一定能分辨掃頻方向；因此需要利用 Spectrogram 觀察頻率隨時間的變化。

要理解這次問題，必須分清楚兩個機制：

- **Aliasing（頻率混疊／折返）：** 類比訊號經取樣後，不同頻率可能映射至同一數位頻率。
- **Spectral Inversion（頻譜反轉）：** 原始訊號的頻率排列方向改變，可能來自偶數 Nyquist Zone 的實數取樣，或混頻時選取了共軛頻帶。

### 7.2 如何驗證問題？

目前觀察到：

| 檢查項目 | 結果 |
|---|---|
| TX RF 頻帶 | 約 100–700 MHz，Down Chirp |
| RX 基頻頻帶 | 約 −300–300 MHz |
| RX Pulse Width | 約 10 μs |
| RX 掃頻方向 | Up Chirp，與預期不符 |
| 優先排查方向 | ADC NCO 符號／I-Q 定義 |

第一區的理論推導與實際觀察相符，因此目前優先檢查 ADC 混頻方向。原本的 +0.4 GHz 設定有可能選取了負頻率共軛頻帶；建議只將 ADC NCO 從 +0.4 GHz 改為 −0.4 GHz，重新執行 Simulink 和 RX_Data_Verification，並檢查 Spectrogram 是否恢復 +300 → −300 MHz。修改後仍需要重新模擬確認。

這個 Debug 的重要觀念是控制變因：先固定原始資料、取樣率、封裝方式及其他參數，只檢查一個可疑變數，再用時頻圖觀察結果。若仍不一致，需查核 I/Q 接線、Q 符號及取樣點順序。

## 8. 核心觀念整理

| 操作或概念 | 為什麼需要了解？ |
|---|---|
| Nyquist Zone | 判斷類比輸入頻帶取樣後的位置 |
| Aliasing | 判斷不同類比頻率是否映射到同一數位頻率 |
| Frequency Translation | 利用 NCO 與 Mixer 將訊號搬到所需頻帶 |
| Complex Conjugate | 理解正負頻帶的鏡像關係與掃頻方向反轉 |
| Spectrogram | 驗證頻率的時間變化，而非只看頻寬與中心頻率 |

**白話理解：** 取樣率決定頻率如何折返；NCO 決定頻譜搬往哪裡；選擇哪個共軛頻帶則會影響最後的頻譜方向。

## 9. 參考資料

- AMD, *Zynq UltraScale+ RFSoC RF Data Converter v2.6 Gen 1/2/3/DFE LogiCORE IP Product Guide*, PG269, 2025-05-29：[NCO Frequency Conversion](https://docs.amd.com/r/en-US/pg269-rf-data-converter/NCO-Frequency-Conversion)。
- AMD PG269 v2.6：[NCO Setting Example](https://docs.amd.com/r/en-US/pg269-rf-data-converter/NCO-Setting-Example)。
- AMD PG269 v2.6：[RF-ADC Nyquist Zone Operation](https://docs.amd.com/r/en-US/pg269-rf-data-converter/RF-ADC-Nyquist-Zone-Operation)。
- MathWorks：[Validate RF Data Converter Configuration](https://www.mathworks.com/help/soc/ug/validate-rf-data-converter-configuration.html)。

所有架構圖與理論曲線依本篇數值重新繪製，不是引用官方原圖或實測 FFT/STFT；實驗觀察依本次 Simulink 結果記錄。尚未驗證修正 NCO 後的結果、實際硬體增益與通帶響應。
