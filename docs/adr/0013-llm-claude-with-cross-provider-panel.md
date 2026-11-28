---
status: accepted
---

# Grilling 使用 Claude，Assessor Panel 由不同供應商的模型組成

Diagnostic 的 grilling 對話使用 Claude。Assessor Panel 由 2–3 家不同供應商的模型組成：同一家供應商的模型較容易犯同樣的錯，跨供應商能讓 Panel 的分歧真正反映評分的不確定性（ADR 0008）。

## Consequences

- 所有 LLM 呼叫都經過一層共用介面，更換或增加供應商時只需重跑 eval 比較 Calibration Gap。
- 需要管理多組 API key 與各自的費用上限。
