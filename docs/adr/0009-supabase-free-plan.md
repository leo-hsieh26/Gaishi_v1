---
status: accepted
---

# 後端使用 Supabase Free Plan

v1 的資料庫、認證與檔案儲存使用 Supabase Free Plan，以零成本開始 dogfood。

## Consequences

- 免費方案的專案閒置 7 天會暫停，需要手動恢復；對外開放給其他 Candidate 之前要重新評估是否升級。
- 資料庫上限 500 MB、檔案儲存上限 1 GB。錄音必須壓縮後再上傳（例如 Opus），並定期清除過期資料。
- 免費方案沒有自動備份，需要自行定期匯出。
- 專案區域選擇東京，以符合個人情報保護法的考量。
- service_role key 只放在伺服器端的環境變數中，不進 repo，也不出現在前端。
