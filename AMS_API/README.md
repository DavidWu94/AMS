# API Specification - v1

## 1. 專案簡述

此文件描述本系統的 API 行為，包含資源模型、授權、錯誤規範。
詳細 API 請參考 `/openapi/openapi.yaml`。

## 2. 資源架構（Resource Overview）

- Users：帳號管理
- Products：商品系統
- Orders：訂單流程

## 3. 資料模型（簡述）

### User

- id: number
- name: string
- email: string

### Product

- id: number
- title: string
- price: number

完整 Schema：見 `/openapi/components.yaml`

## 4. API 總覽

| Resource | Methods   | OpenAPI Path           |
| -------- | --------- | ---------------------- |
| Users    | GET, POST | `/paths/users.yaml`    |
| Products | GET, POST | `/paths/products.yaml` |

## 5. 授權方式

使用 JWT（Bearer Token）

## 6. 錯誤格式

全系統統一：

```json
{
  "status": "error",
  "message": "Invalid token"
}
```

## 7. 如何預覽 API（本機）
```

npx serve AMS_API

```


---

# 四、撰寫 OpenAPI YAML（你的 API 會放在這裡）

### `openapi.yaml`（主檔）
```yaml
openapi: 3.0.3
info:
  title: My API
  version: 1.0.0

servers:
  - url: http://localhost:3000

paths:
  /users:
    $ref: "./paths/users.yaml"
  /products:
    $ref: "./paths/products.yaml"

components:
  $ref: "./components.yaml"
```
