# Spec：M1 Intake Diagnostic

> 本文件依 `to-spec` 的模板撰寫。建立 repo 並執行 `/setup-matt-pocock-skills` 之後，以 issue 形式發佈到 GitHub，並加上 `ready-for-agent` label。用語依 `GLOSSARY.md`，決策依 `docs/adr/` 0001–0013（0004 已被 0008 取代），評分依 `docs/rubrics/english-first-jp-swe.md`。

## Problem Statement

想進入英語公用語日系企業擔任 Software Engineer 的 IT 從業人員，不知道自己離錄取標準還差多遠。他們對自己英文與面試能力的判斷多半只靠感覺，常常高估或低估；而市面上的英文測驗與 coding 練習平台各自只量一部分，沒有人告訴他們：以目標職缺的面試流程來看，哪些能力已經足夠、哪些不足、六個月內有沒有機會達標。

## Solution

Candidate 完成一次約 30 分鐘、可以中斷再繼續的 Intake Diagnostic。前半段以日文或英文進行 grilling，收集目標、經歷與限制等 Self-Report；後半段以英文進行，透過幾個短的任務引出 Evidence。系統依 Rubric 對 Evidence 做 AI Assessment，最後給 Candidate 一份 Gap 報告：每項 Competency 目前在哪個等級、離 Readiness Threshold 差多少、哪些還沒評估，以及是否達到 Eligibility Threshold。完成後系統為 Candidate 建立 Active Career Goal。

## User Stories

### 開始與同意

1. As a Candidate, I want to see what the Intake Diagnostic will ask and how long it takes before I start, so that I can set aside enough time.
2. As a Candidate, I want to be told clearly that my voice and documents will be recorded and how long they will be kept, so that I can decide whether to consent.
3. As a Candidate, I want to decline recording consent and leave without any data being kept, so that I stay in control of my personal data.
4. As a Candidate, I want to choose my Target Track at the start, so that the Diagnostic measures me against the right hiring bar, even though only one Target Track exists in v1.

### Self-Report（grilling）

5. As a Candidate, I want to answer the goal-setting questions in Japanese or English, so that language does not block me from explaining my situation accurately.
6. As a Candidate, I want to upload my CV or paste my LinkedIn or GitHub URL, so that the Diagnostic does not ask me things it can read for itself.
7. As a Candidate, I want the Diagnostic to ask one question at a time and adapt the next question to my answer, so that it feels like a conversation rather than a long form.
8. As a Candidate, I want the Diagnostic to suggest an answer during goal setting (for example a realistic target date), so that I can decide faster when I am unsure.
9. As a Candidate, I want to state my target date, years of experience, current role, and weekly hours available, so that the result reflects my real constraints.
10. As a Candidate, I want to enter existing TOEIC or CEFR scores and external coding platform results, so that evidence I already have is counted.
11. As a Candidate, I want the Diagnostic to push back when my answer is vague (for example "what exactly did you do?"), so that the information it collects is precise.

### Evidence（英文任務）

12. As a Candidate, I want to give a two-minute self-introduction in English and explain why I want this kind of company, so that my opening answer is measured (B3).
13. As a Candidate, I want to answer one behavioral question in English and then respond to two follow-up questions, so that my STAR structure and ability to handle probing are measured (E1).
14. As a Candidate, I want to explain a system I have built to an engineer in English, so that my ability to talk about technical work is measured (E2).
15. As a Candidate, I want to hear questions spoken in several English accents and be able to ask for clarification, so that my listening and clarifying behavior is measured (E3).
16. As a Candidate, I want my English CV or a short written answer to be checked, so that my written English is measured (E4).
17. As a Candidate, I want to read a short unfamiliar code snippet and explain what it does and what is wrong with it, so that my code reading is measured (T3).
18. As a Candidate, I do not want to be shown example answers during the English tasks, so that the result reflects my real level.
19. As a Candidate, I want to pause in the middle and resume later from the same point, so that I can finish even if I am interrupted.
20. As a Candidate, I want to re-record one answer if a technical problem happened (for example my microphone failed), so that a technical failure is not scored as poor ability.

### Gap 報告

21. As a Candidate, I want to see my current level on each Competency against its Readiness Threshold, so that I know exactly where my Gaps are.
22. As a Candidate, I want Competencies that were not measured in the Intake to be shown as not assessed rather than as zero, so that I am not misled.
23. As a Candidate, I want each level to come with the specific part of my answer that justified it, so that I can understand and trust the result.
24. As a Candidate, I want to be told whether I meet the Eligibility Threshold and what that means for the six-month promise, so that my expectations are realistic.
25. As a Candidate who does not meet the Eligibility Threshold, I want to be told which Gaps kept me below it and that I can still use the product, so that I know what to work on.
26. As a Candidate, I want an Active Career Goal to be created from my target date and Target Track when I finish, so that my preparation has a clear deadline.

### 評分可信度與營運

27. As a Candidate, I want each level in my report to show how confident the Assessor Panel is, so that I know which results to trust.
28. As a Candidate, I want low-confidence results to be excluded from the Readiness and Eligibility decisions, so that a disputed score does not decide my outcome.
29. As the product owner, I want the Assessor Panel to be scored against Reference Samples whenever the prompt or Rubric changes, so that the Calibration Gap is tracked over time.
30. As the product owner, I want every Assessment to record the Rubric version and the Diagnostic prompt version it used, so that results can be compared across versions during calibration.
31. As the product owner, I want to see how many Candidates start, pause, and finish the Intake and where they drop off, so that I can improve the flow.

## Implementation Decisions

- **技術選型**依 ADR 0009–0013。以下描述模組、責任與介面。
- **模組**
  - **Diagnostic Session**：管理一次 Diagnostic 的狀態（未開始、Self-Report 段、Evidence 段、已暫停、已完成），負責中斷與繼續。對外提供開始、送出回答、暫停、繼續、完成等操作。
  - **Grilling Engine**：依目前的狀態與已收集的資料決定下一題。Self-Report 段可以給建議答案；Evidence 段禁止給建議答案或範例。
  - **Evidence Capture**：接收錄音、文字、上傳檔案與外部結果，存成 Evidence；語音轉文字的結果和原始錄音一起保存。
  - **Assessor**：依 Rubric 對 Evidence 產出 AI Assessment，每筆 Assessment 都附上評分依據（逐字稿中的對應段落）、Rubric 版本與 prompt 版本。
  - **Assessor Panel**：Assessor 內部由多個 AI 評分者各自獨立評分，彙整成一筆 Assessment，並記錄分歧程度與信心（見 ADR 0008）。
  - **Gap Calculator**：算出每項 Competency 的 Gap、未評估與低信心的項目，以及是否達到 Eligibility Threshold。低信心的評分不計入判定。
- **資料規則**
  - Self-Report 與 Evidence 分開儲存，Assessor 只能讀取 Evidence。
  - Assessor Panel 中每個評分者的個別分數都保留，不只保留彙整後的結果。
  - 後端使用 Supabase Free Plan（見 ADR 0009）：錄音壓縮後存入 Storage，service_role key 只在伺服器端使用。
  - Candidate 完成 Intake 時建立 Active Career Goal；依 ADR 0001，若已有 Active Career Goal，舊的轉為 Archived。
- **Diagnostic prompt 視同程式碼**：以 skill 檔的形式放在 repo 中，有版本號，修改時必須重跑 eval。
- **Intake 涵蓋的 Competency**：B3、E1、E2、E3、E4、T3 由任務量測；E5 與 T1 由 Candidate 提供的外部結果量測（ADR 0007）。T2、T4、T5、B1、B2 在 Intake 中不量測，報告中標示為未評估。
- **時間上限**：整個 Intake 以 30 分鐘為上限設計。

## Testing Decisions

- **好的測試只驗證外部行為**：給定一連串 Candidate 的輸入，驗證 Diagnostic Session 的狀態轉移與最終的 Gap 報告，不驗證內部如何組 prompt。
- **建議的 test seam（待確認）**：
  1. **Diagnostic Session 的對外操作**是主要 seam。以假的 LLM 回應驅動整段流程，驗證暫停與繼續、Evidence 段不出現建議答案、未量測的 Competency 標為未評估、Eligibility 判定、Active Career Goal 的建立與封存。
  2. **Assessor 用 eval 驗證，不用單元測試**：以 Reference Sample 為主、模擬人設產生的樣本為輔，每次修改 prompt 或 Rubric 都重跑，檢查 Calibration Gap 是否在容許範圍內，以及同一份樣本重跑時結果是否一致。
- **既有測試**：repo 尚未建立，沒有可參考的既有測試。

## Out of Scope

- Plan 與 Drill 的產生
- 完整的 Mock Interview
- Re-Diagnostic 與 Debrief
- Application 與 Interview Loop 的追蹤
- 自行評分 coding（T1、T2，見 ADR 0007）
- T2、T4、T5、B1、B2 的量測
- 第二個以上的 Target Track
- senior 級 Candidate（見 ADR 0006）
- 付款、方案與帳務

## Further Notes

開始實作前仍需決定：

1. **技術選型**：已定。Supabase（ADR 0009）、TypeScript 全端 PWA（ADR 0010）、Next.js（ADR 0011）、Azure Speech（ADR 0012）、Claude 加跨供應商 Assessor Panel（ADR 0013）。
2. **Eligibility Threshold 的初始值**：建議先設為可調整的設定值，第一版用寬鬆的假設，累積資料後再收緊。
3. **錄音與文件的保存期限**，以及是否用於訓練模型。需符合個人情報保護法，決定後寫成 ADR。
4. **Reference Sample 的蒐集**：E 類可用公開標示 CEFR 等級的範例；B 類與 T3 沒有現成樣本，評分可信度最低（見 ADR 0008）。
