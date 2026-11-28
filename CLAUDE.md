# Gaishi Readiness

協助 IT 從業人員在六個月內達到英語公用語日系企業 Software Engineer 錄取水準的 PWA。

## 開始任何工作前先讀

1. `GLOSSARY.md`：所有用語以此為準，不使用 _Avoid_ 列出的詞。
2. `docs/adr/`：狀態為 accepted 的決策不得違反；需要推翻時，先提出新的 ADR。
3. `docs/rubrics/english-first-jp-swe.md`：v1 唯一的 Rubric。
4. `docs/specs/`：各 milestone 的 spec。

## 不可違反的規則

- Self-Report 永遠不是 Evidence；Assessor 只能讀取 Evidence。
- Diagnostic 的 Evidence 段不得提供建議答案或範例。
- 每筆 Assessment 必須記錄 Rubric 版本與 prompt 版本。
- API key 與 Supabase service_role key 只能在伺服器端使用，不得 commit，也不得出現在前端程式碼。
- Diagnostic 與 Assessor 的 prompt 視同程式碼：有版本號，修改時必須重跑 eval。

## 語言

- 文件以繁體中文撰寫，GLOSSARY 中的詞彙保持英文。
- 程式碼、識別名稱、commit message 使用英文。

## Agent skills

### Issue tracker

Issue 與 spec 存放於 GitHub Issues（leo-hsieh26/Gaishi_v1），以 `gh` CLI 操作。詳見 `docs/agents/issue-tracker.md`。

### Triage labels

使用五個預設 triage label：`needs-triage`、`needs-info`、`ready-for-agent`、`ready-for-human`、`wontfix`。詳見 `docs/agents/triage-labels.md`。

### Domain docs

Single-context：repo 根目錄的 `GLOSSARY.md` 與 `docs/adr/`。詳見 `docs/agents/domain.md`。
