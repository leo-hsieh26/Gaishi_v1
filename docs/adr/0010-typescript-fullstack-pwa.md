---
status: accepted
---

# v1 以 TypeScript 全端開發，形態為 PWA

前端與伺服器端程式一律使用 TypeScript，並與 Supabase（ADR 0009）共用資料型別，減少前後端與 agent 之間的型別落差。產品以 PWA 形式提供：瀏覽器原生即可錄音，v1 不需要上架 App Store 或 Google Play。

## Consequences

- LLM、語音服務的 API key 與 Supabase service_role key 只能在伺服器端使用，因此需要伺服器端的執行環境，不能做成純前端 SPA。
- iOS Safari 對 PWA 的錄音與背景執行有限制，錄音流程必須在 iOS Safari 上實測。
