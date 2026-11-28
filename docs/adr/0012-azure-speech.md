---
status: accepted
---

# 語音轉文字與發音評估使用 Azure Speech

語音轉文字與 Pronunciation Assessment 統一使用 Azure Speech，在同一個服務中同時取得逐字稿與發音分數，作為 E 類 Competency 的 Evidence。發音分數是 Assessor Panel 的輸入之一，不單獨決定任何 Competency 的等級。

## Consequences

- 呼叫 Azure Speech 一律經由伺服器端，key 不出現在前端。
- 錄音格式要同時符合 Azure Speech 的輸入要求與 Supabase Storage 的容量限制（ADR 0009）。
