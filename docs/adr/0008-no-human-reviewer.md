---
status: accepted
---

# v1 不使用 Human Reviewer，以 Assessor Panel 加外部基準驗證評分

v1 沒有真人參與評分，取代 ADR 0004。每份 Evidence 由 Assessor Panel 評分：多個 AI 評分者各自獨立評分後彙整，分歧過大時標示為低信心，不計入 Readiness 判定。

Assessor Panel 只能提高評分的一致性，不能證明評分正確。正確性改由三種外部基準檢驗：

1. Reference Sample：等級已由外部權威確定的樣本，用來計算 Calibration Gap。
2. 外部測驗成績：Candidate 提供的 TOEIC、CEFR 等成績，與 E 類 Competency 的評分對照。
3. Outcome 與 Debrief：真實面試的結果，用來檢驗 Readiness Threshold 的預測效度。

## Consequences

- B 類與 T3 沒有現成的 Reference Sample，v1 中這些 Competency 的評分可信度最低，Gap 報告必須標示。
- T2 Take-home 原定只由 Human Reviewer 評分（ADR 0007），v1 改為不評分，在報告中標示為未評估。
- 日後若加入真人評分，需要另寫 ADR。
