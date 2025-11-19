# API Specification - v1

## 1. 專案簡述

此文件描述本系統的 API 行為，包含資源模型、授權、錯誤格式與如何在本機預覽或驗證 OpenAPI 規格。
主規格檔案位於 `openapi/openapi.yaml`，各路徑使用分割檔案（`openapi/paths/*`）。

## 2. 資源架構（Resource Overview）

- `Users`: 帳號管理（查詢）
- `Assets`: 資產管理（建立、更新、刪除、搜尋、盤點、以 code 查詢）

## 3. 資料模型（概要）

主要 schema 已定義於 `openapi/components.yaml`，以下為常用欄位摘要：

### `User`（`#/components/schemas/User`）

- `id`: string（UUID 或 DB id）
- `username`: string
- `name`: string
- `email`: string
- `role`: string（例如 `admin` / `user`）
- `createdAt` / `updatedAt`: date-time

### `Asset`（`#/components/schemas/Asset`）

- `assetId`: string
- `assetCode`: string（QR code 的內容，通常唯一）
- `name`: string
- `category`: string
- `location`: string
- `status`: string（例如 `active` / `broken` / `missing`）
- `description`, `imageUrl`, `createdAt`, `updatedAt`

完整 schema 請參考 `openapi/components.yaml`。

## 4. API 路徑（簡要對照）

以下列出主流程與對應的分割檔案：

| Resource / Action | Methods | OpenAPI Path (repo)                   |
| ----------------- | ------- | ------------------------------------- |
| Login (LDAP)      | POST    | `openapi/paths/auth/login.yaml`       |
| Users list        | GET     | `openapi/paths/users/users.yaml`      |
| Create asset      | POST    | `openapi/paths/assets/create.yaml`    |
| Update asset      | PATCH   | `openapi/paths/assets/update.yaml`    |
| Delete asset      | POST    | `openapi/paths/assets/delete.yaml`    |
| Get by assetCode  | GET     | `openapi/paths/assets/getByCode.yaml` |
| Inventory (scan)  | POST    | `openapi/paths/assets/inventory.yaml` |
| Search assets     | GET     | `openapi/paths/assets/search.yaml`    |

## 5. 授權方式

使用 JWT（Bearer Token）。在需要授權的 API 中，請在 HTTP Header 加入：

```
Authorization: Bearer <token>
```

範例的 security scheme 定義位於 `openapi/components.yaml` 的 `securitySchemes.bearerAuth`。

### 使用者管理說明

- 系統帳號以 LDAP 或其他外部系統為主（使用者帳號非由此 API 建立）。
- 管理員（`admin`）或 `root` 可在管理後台或透過帳號系統指派使用者為 `checker`（盤點員）。
- 預設新帳號角色為 `user`（一般人）；盤點員平時為一般人，僅在被指派時擁有盤點權限。
- 預設新帳號角色為 `user`（一般人）；盤點員平時為一般人，僅在被指派時擁有盤點權限。
- 權限摘要：
  - `root`: 系統最高權限
  - `admin`: 管理員（可建立/更新/刪除資產、指派盤點員）
  - `checker`: 盤點員（由管理員指派；可進行盤點與刪除資產）
  - `user`: 一般使用者（預設）

## 6. 錯誤格式

系統錯誤回應統一使用：

```json
{
  "status": "error",
  "message": "錯誤描述"
}
```

（實際 schema 位於 `openapi/components.yaml` 的 `ErrorResponse`。）

## 7. 在本機預覽與驗證 OpenAPI 規格

建議使用 `redoc` 或 `openapi-cli`/`Spectral` 做預覽與 lint：

1. 快速用靜態伺服器預覽已包含的 `redoc.html`（若你只想在本機開啟 HTML）：

```powershell
npx serve AMS_API
# 然後在瀏覽器開啟 http://localhost:3000/redoc.html
```

2. 使用 `@redocly/openapi-cli` 產生/檢查 OpenAPI（建議用於進階驗證）：

```powershell
# 安裝
npm install -g @redocly/openapi-cli
# 驗證規格
openapi lint AMS_API/openapi/openapi.yaml
```

3. 使用 `spectral` 做 lint（可加入自訂規則）：

```powershell
npm install -g @stoplight/spectral
spectral lint AMS_API/openapi/openapi.yaml
```

若要我幫你加入 `.spectral.yml` 範本來強制命名/summary/operationId 規則，我可以代為建立。

## 8. 常見開發/部署說明

- 主規格：`openapi/openapi.yaml`（採 OpenAPI 3.1）
- components：`openapi/components.yaml`
- 各路徑拆成小檔案放在 `openapi/paths/` 方便維護

---

若需我把 README 再轉成英文版或加入更多範例（curl / request body example），告訴我要增加哪些範例即可。
