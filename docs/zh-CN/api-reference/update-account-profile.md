<!-- 此页由 scripts/generate.py 生成；请修改 contract、policy 或 generator。 -->
<!-- operationId: updateAccountProfile -->

[English](../../api-reference/update-account-profile.md) | [简体中文](update-account-profile.md)

# `update_account_profile`

公开 Device API operation `updateAccountProfile` 的 Python 显式方法。

- HTTP: `PATCH /v1/accounts/{account_id}/profile`
- Python 方法: `update_account_profile`
- Node operationId: `updateAccountProfile`

## 参数

### Path 参数

| Wire 名称 | Python | 必填 | 类型 |
| --- | --- | --- | --- |
| `account_id` | `account_id` | 是 | `str` |

### Query 参数

| Wire 名称 | Python | 必填 | 类型 |
| --- | --- | --- | --- |
| 无 | - | - | - |

### Header 参数

| Wire 名称 | Python | 必填 | 类型 |
| --- | --- | --- | --- |
| `X-Request-Id` | `x_request_id` | 否 | `str` |

认证 header 不属于 operation 输入；`X-Api-Key` 只能来自 client config。

### Request body

- 必填: `是`
- Python model: `UpdateAccountProfileRequestBody`
- Contract schema: `AccountProfileUpdateRequest`

## 成功响应

- Python model: `UpdateAccountProfileResponse`
- Contract schema: `ResponseEnvelope[AccountProfileUpdateResult] | ResponseEnvelope[AccountProfileFieldResults]`

## Policy

| Flag | Value |
| --- | --- |
| `retryable` | `false` |
| `destructive` | `false` |
| `secretInput` | `true` |
| `secretOutput` | `false` |
| `Node MCP eligible` | `false` |
| `Python MCP exposed` | `false` |
| `mutability` | `write` |
| `nodeMcpExposure` | `never` |
| `pythonMcpExposure` | `never` |
