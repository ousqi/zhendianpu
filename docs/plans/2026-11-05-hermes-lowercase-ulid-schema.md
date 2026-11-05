# Hermes 小写 ULID Schema 兼容

> **AI 生成聲明 (AI-Generated Declaration)**：本文件由 AI 依需求分析自動生成，內容尚未經人類審核。僅供參考，需人類 review + confirm 後方可執行。
> **Review Status**: ⚪ Pending | 🔄 In Review | ✅ Confirmed by Human
> **Reviewed By**: (人工填寫姓名/日期)

**Human Review**: ⚪ Pending
**Created**: 2026-11-05
**Status**: ✅ Complete
**Priority**: High

---

## 背景與目標

既有账本的 `public_id` 使用小写 ULID，但所有需要 `ledger_id`、`event_id`、`entry_id`、`transfer_id` 或 `refund_id` 的 MCP 工具 Schema 使用了只允许大写的正则。Hermes 会在调用前按 Schema 本地校验，导致合法的小写 ID 被拦截，服务端不会收到请求。

让所有相关 MCP Schema 同时接受大小写 ULID，保持 26 位 Crockford Base32 与首位时间戳范围限制不变，并以工具清单 Schema 与实际服务端验证覆盖该行为。

## 工作項目

| # | 工作項目 | 狀態 | 子代理 | 備註 |
|---|------|--------|-----------|-------|
| 1 | 盘点并统一 `app/Mcp/Tools/Zhendianpu` 中所有 ULID 参数的 Schema 正则。 | ✅ Complete | general | 覆盖 `ledger_id`、`event_id`、`entry_id`、`transfer_id`、`refund_id`；不放宽长度、首字符或非法 Crockford 字符。 |
| 2 | 添加聚焦测试，验证 `tools/list` 输出的相关 Schema 接受小写 ULID，且服务端可用实际小写账本 ID 执行工具。 | ✅ Complete | general | 覆循既有工具與業務測試風格。 |
| 3 | 在 `app` 容器运行 Pint、PHP 语法检查和最小相关 PHPUnit 测试。 | ✅ Complete | general | PHP 語法檢查與 Pint 通過；新增的定向功能測試通過。 |
| 4 | 审查实现并报告变更与验证结果。 | ✅ Complete | code-reviewer | 審查未發現 Critical、Major 或 Minor 問題。 |

### 狀態說明

- ⬜ Pending — 尚未開始
- 🔄 In Progress — 子代理處理中
- ✅ Complete — 已實作並審查
- 🔴 Blocked — 有相依問題或阻礙，需處理
- ⏭️ Skipped — 不需要，並記錄原因

## 審查紀錄

| 日期 | 審查者 | 發現事項 | 處理方式 |
|------|----------|----------|--------------|
| 2026-11-05 | code-reviewer | 未發現 Critical、Major 或 Minor 問題；所有 24 處相關 Schema 均使用共享嚴格正則。 | 無需修正。 |

## 備註

- 工作区已有无关修改：`app/Services/Bookkeeping/BookkeepingRefundService.php`。本次不得编辑、暂存、提交或推送该文件。
- 当前 Docker Compose 测试环境此前缺少可解析的 `mysql` 服务；验证前先确认测试依赖状态。
- 完整 `OAuthConnectionTest` 仍有兩個既有失敗：`platform:initialize` 建立預設分類時缺少必填的 `ledger_id`；本次新增的定向測試可通過。
