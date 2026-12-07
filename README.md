# Banking – account-service (Bài 2)

Ứng dụng mẫu `banking-app` ở Bài 1 được chuyển thành dịch vụ thực thụ **`account-service`**,
chạy cùng **chính `core-db`** của Bài 1.

```
.
├── docker-compose.yml                 # core-db + account-service
├── account-service/                   # Spring Boot 4 (Java 21) + Dockerfile
│   └── src/main/java/com/bank/account/
│       ├── Account.java               # entity -> bảng accounts
│       ├── AccountRepository.java
│       ├── AccountService.java        # nghiệp vụ, sinh số tài khoản
│       ├── AccountController.java     # REST API
│       ├── CreateAccountRequest.java  # DTO + validation
│       └── ApiErrorHandler.java       # lỗi trả về dạng JSON
├── postman/account-service.postman_collection.json
└── evidence/                          # ảnh Postman + pgAdmin
```

## API

| Method | URL | Mô tả |
|---|---|---|
| `POST` | `/api/accounts` | Tạo tài khoản mới → `201 Created` + header `Location` |
| `GET` | `/api/accounts` | Danh sách tài khoản |
| `GET` | `/api/accounts/{id}` | Tài khoản theo id (`404` nếu không có) |
| `GET` | `/api/accounts/number/{accountNumber}` | Tài khoản theo số tài khoản |

Body tạo tài khoản:

```json
{
  "ownerName": "Nguyen Viet Hoang",
  "citizenId": "001205012345",
  "accountType": "SAVINGS",
  "initialDeposit": 5000000
}
```

- `accountType`: `SAVINGS` | `CHECKING`; `citizenId`: 12 chữ số; `initialDeposit` ≥ 0.
- Server tự sinh `accountNumber` 12 số (`1903` + 8 số ngẫu nhiên, không trùng), `status = ACTIVE`,
  `currency = VND`, `createdAt`.
- Dữ liệu sai → `400` kèm chi tiết từng trường; không tìm thấy → `404`.

## docker-compose.yml

- Service đổi tên `banking-app` → **`account-service`** (build từ `./account-service`, port `8080:8080`).
- **`core-db` giữ nguyên như Bài 1** (postgres:16-alpine, `banking_db`, port `5432:5432`) và dùng lại
  **volume dữ liệu của Bài 1** (`banking-b1_core-db-data`, khai báo `external: true`).
  Cần chạy Bài 1 một lần trước (hoặc `docker volume create banking-b1_core-db-data`).
- `depends_on: condition: service_healthy` → service chỉ khởi động khi DB sẵn sàng.

## Chạy

```bash
docker compose up -d --build
docker compose ps              # core-db (healthy), account-service (Up)
```

Import `postman/account-service.postman_collection.json` vào Postman để gọi thử.

## Kết quả

Postman – `POST /api/accounts` trả về **201 Created**:

![Postman](evidence/01-postman-create-account.png)

pgAdmin kết nối `localhost:5432` / `banking_db` – bảng `accounts` có dữ liệu:

![pgAdmin](evidence/02-pgadmin-accounts-table.png)

> Lưu ý trên Windows: nếu máy đã cài PostgreSQL chạy sẵn cổng 5432, client DB trên máy sẽ vào nhầm
> PostgreSQL đó thay vì container. Dừng tạm dịch vụ PostgreSQL của Windows (hoặc map thêm cổng khác)
> trước khi mở pgAdmin/DBeaver.
