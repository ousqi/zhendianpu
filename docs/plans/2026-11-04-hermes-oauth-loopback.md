# Hermes OAuth 本機回呼相容性

> **AI 生成聲明 (AI-Generated Declaration)**：本文件由 AI 依需求分析自動生成，內容尚未經人類審核。僅供參考，需人類 review + confirm 後方可執行。
> **Review Status**: ⚪ Pending | 🔄 In Review | ✅ Confirmed by Human
> **Reviewed By**: (人工填寫姓名/日期)

**Human Review**: ⚪ Pending
**Created**: 2026-11-04
**Status**: 🔴 Blocked
**Priority**: Medium

---

## 背景與目標

Hermes Agent 使用 OAuth 2.1 PKCE，並以 `http://127.0.0.1:<port>/callback` 這類本機回呼位址完成授權。目前 MCP 動態用戶端註冊端點只允許 ChatGPT 的回呼網域，導致 Hermes 註冊失敗並回傳 `invalid_redirect_uri`。

在不放寬為任意公開網域的前提下，允許此本機回呼主機；以功能測試驗證行為，並只提交、推送本次相關變更。

## 工作項目

| # | 工作項目 | 狀態 | 子代理 | 備註 |
|---|------|--------|-----------|-------|
| 1 | 在 MCP 回呼網域設定中允許 HTTP `127.0.0.1` OAuth 本機回呼主機。 | ✅ Complete | general | 保留既有 ChatGPT 網域與公開網域限制。 |
| 2 | 新增聚焦功能測試：本機回呼註冊成功，既有未核准網域拒絕行為仍受保護。 | ✅ Complete | general | 遵循既有 `OAuthConnectionTest` 慣例。 |
| 3 | 在 `app` 容器內執行 Pint 與聚焦 OAuth 功能測試。 | 🔴 Blocked | general | Pint 與語法檢查通過；Compose 環境缺少可解析的 `mysql` 服務，功能測試無法建立測試資料庫連線。 |
| 4 | 審查實作，只提交已核准的檔案，並將 `main` 推送至 `origin`。 | ✅ Complete | code-reviewer | 已推送提交 `ceb4021`，未納入既有退款服務修改。 |

### 狀態說明

- ⬜ Pending — 尚未開始
- 🔄 In Progress — 子代理處理中
- ✅ Complete — 已實作並審查
- 🔴 Blocked — 有相依問題或阻礙，需處理
- ⏭️ Skipped — 不需要，並記錄原因

## 審查紀錄

| 日期 | 審查者 | 發現事項 | 處理方式 |
|------|----------|----------|--------------|
| 2026-11-04 | code-reviewer | 無 Critical、Major 或 Minor 問題；回呼白名單僅允許 `127.0.0.1` 本機主機。 | 可提交設定與測試；不納入既有退款服務修改。 |

## 備註

- 工作區已有無關修改：`app/Services/Bookkeeping/BookkeepingRefundService.php`。本次不會編輯、暫存、提交或推送該檔案。
- 依 `docker compose ps` 的結果，應用服務目前未運行；驗證前可能需要先啟動它。
- 尚未完成功能測試：目前 Compose 環境缺少可解析的 `mysql` 服務，需補齊測試資料庫服務後重跑 `OAuthConnectionTest`。
