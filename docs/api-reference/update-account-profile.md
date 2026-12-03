<!-- 此页由 scripts/generate.py 生成；请修改 contract、policy 或 generator。 -->
<!-- operationId: updateAccountProfile -->

[English](update-account-profile.md) | [简体中文](../zh-CN/api-reference/update-account-profile.md)

# `update_account_profile`

Explicit Python method for public Device API operation `updateAccountProfile`.

- HTTP: `PATCH /v1/accounts/{account_id}/profile`
- Python method: `update_account_profile`
- Node operationId: `updateAccountProfile`

## Parameters

### Path parameters

| Wire name | Python | Required | Type |
| --- | --- | --- | --- |
| `account_id` | `account_id` | yes | `str` |

### Query parameters

| Wire name | Python | Required | Type |
| --- | --- | --- | --- |
| None | - | - | - |

### Header parameters

| Wire name | Python | Required | Type |
| --- | --- | --- | --- |
| `X-Request-Id` | `x_request_id` | no | `str` |

Authentication headers are not operation inputs; `X-Api-Key` comes only from client configuration.

### Request body

- Required: `yes`
- Python model: `UpdateAccountProfileRequestBody`
- Contract schema: `AccountProfileUpdateRequest`

## Success response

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
