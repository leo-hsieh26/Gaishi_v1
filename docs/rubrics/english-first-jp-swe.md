# Rubric：英語公用語日系企業 × Software Engineer（草稿 v0.2）

本文件定義 v1 Target Track（見 ADR 0005）mid 級職缺（見 ADR 0006）的 Competency 與 Readiness Threshold。所有門檻都是**待校準的假設**，在以 Reference Sample、外部測驗成績與真實 Outcome 驗證之前（見 ADR 0008），不能對外宣稱其準確度。

## 評分等級

每項 Competency 都以同一套四級評分：

| 等級 | 意義 |
|---|---|
| 1 | 未達：在對應的 Interview Stage 幾乎一定會被刷掉 |
| 2 | 接近：表現不穩定，看面試官與題目而定 |
| 3 | 達標：= Readiness Threshold，足以通過對應的 Interview Stage |
| 4 | 超出：成為這個 Interview Stage 的加分項 |

除非另外註明，每項 Competency 的 Readiness Threshold 都是等級 3。

## Competency 一覽

### 英文溝通（E）

**E1 英文 behavioral 回答**
- 等級 3 的行為：能在 2–3 分鐘內用英文、以 STAR 結構回答一個 behavioral 問題，以 "I" 說明自己的行動，結果有數字或可驗證的事實，並能承受至少兩層追問。
- Evidence：Mock Interview 錄音與逐字稿
- 對應 Interview Stage：behavioral、manager / director interview

**E2 用英文說明技術內容**
- 等級 3 的行為：能用英文向工程師說明自己做過的一個系統（目的、架構、關鍵取捨），對方追問細節時能回答或明確說出不知道的部分。
- Evidence：Mock Interview 錄音與逐字稿
- 對應 Interview Stage：technical interview

**E3 聽懂與確認**
- 等級 3 的行為：能聽懂帶有不同口音的非母語英文問題；沒聽懂時會用英文確認或請對方換個說法，而不是猜題作答。
- Evidence：以多種口音出題的 Mock Interview 錄音
- 對應 Interview Stage：所有 Interview Stage

**E4 書面英文**
- 等級 3 的行為：英文 CV、take-home 的 README、技術說明文字沒有影響理解的錯誤，讀者不需要猜意思。
- Evidence：英文 CV、README、書面回答
- 對應 Interview Stage：書面審查、take-home

**E5 整體英文能力（外部基準）**
- 等級 3 的行為：達到 CEFR B2 或 TOEIC 800 同等程度。
- Evidence：正式成績單；沒有時以 AI 推估，但推估值不能取代正式成績
- 對應 Interview Stage：書面審查（部分職缺以此為必要條件）

### 技術（T）

**T1 限時 coding test**
- 等級 3 的行為：能在限制時間內解出中等難度的演算法或實務題，程式可執行且通過大部分測試案例。
- Evidence：外部 coding 平台的分數與提交紀錄（見 ADR 0007）
- 對應 Interview Stage：coding test

**T2 Take-home assignment**
- 等級 3 的行為：能在期限內交出可執行、有測試、結構清楚的程式，並附上英文 README 說明設計決策。
- Evidence：Candidate 提供的 take-home repository 連結；v1 不評分，報告中標示為未評估（見 ADR 0007、0008）
- 對應 Interview Stage：take-home

**T3 閱讀與評論程式碼**
- 等級 3 的行為：拿到一段不熟悉的程式碼，能說明它在做什麼、指出問題並提出修改方向。
- Evidence：code reading Drill 的錄音或書面回答
- 對應 Interview Stage：technical interview

**T4 邊寫邊用英文說明思路**
- 等級 3 的行為：解題時能用英文持續說明自己在想什麼、為什麼這樣做，卡住時能說出卡在哪裡。
- Evidence：coding Mock Interview 的錄音
- 對應 Interview Stage：live coding、technical interview

**T5 System design**
- 等級 3 的行為：能從釐清需求開始，提出高階設計，說明至少兩個取捨，全程用英文進行。
- Evidence：system design Mock Interview 的錄音與白板內容
- 對應 Interview Stage：system design
- Readiness Threshold：**等級 2**（mid 級職缺，見 ADR 0006）

### Behavioral 與適配（B）

**B1 Story Bank 涵蓋度**
- 等級 3 的行為：Story Bank 中至少有 8 個 Story，涵蓋 ownership、衝突、失敗與學習、影響力、領導或協作、快速學習等主題，而且每個 Story 都已經在 E1 達到等級 3。
- Evidence：Story Bank 與對應的 Mock Interview 紀錄
- 對應 Interview Stage：behavioral、manager / director interview

**B2 連結公司價值觀**
- 等級 3 的行為：能把自己的 Story 對應到目標公司公開的價值觀，而且不是背誦價值觀本身。
- Evidence：Mock Interview 錄音與逐字稿
- 對應 Interview Stage：manager / director interview

**B3 自我介紹、動機與反問**
- 等級 3 的行為：能用英文在 2 分鐘內完成自我介紹，說明為什麼是這家公司、這個團隊，並提出至少兩個具體的反問。
- Evidence：Mock Interview 錄音與逐字稿
- 對應 Interview Stage：第一次面試、最終面試

## 未決事項

1. **E5 的推估方法**：AI 推估的 CEFR 等級要和正式成績對照到什麼程度，才能拿來當 Eligibility Threshold 的依據？
2. **Reference Sample 的來源**：E 類可以使用已公開標示 CEFR 等級的口說與寫作範例；B 類與 T3 沒有現成的外部樣本，可信度最低，需要另想辦法（見 ADR 0008）。
