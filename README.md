# TaskFlow

Hệ thống quản lý công việc nhóm tích hợp trợ lý AI, cập nhật thời gian thực và thông báo tự động.

**Đồ án tốt nghiệp** · Sinh viên thực hiện: Võ Minh Thiện

- Ứng dụng: https://tm.tiedevops.com
- Tài liệu hướng dẫn sử dụng: https://tm.tiedevops.com/docs/

## Mã nguồn

Dự án gồm 4 repository:

| Repository | Vai trò | Công nghệ |
|---|---|---|
| [tm-portal-api](https://github.com/Thien100504/tm-portal-api) | Backend: API, xác thực, phân quyền, nghiệp vụ, trợ lý AI, WebSocket | Python, FastAPI, PostgreSQL, Redis, RabbitMQ |
| [tm-portal-ui](https://github.com/Thien100504/tm-portal-ui) | Frontend: giao diện web | React, React Query, Nginx |
| [tm-worker.notify](https://github.com/Thien100504/tm-worker.notify) | Worker gửi thông báo trong ứng dụng, email, Telegram | Python, RabbitMQ |
| [tm-docs](https://github.com/Thien100504/tm-docs) | Tài liệu hướng dẫn sử dụng (tiếng Việt và tiếng Anh) | VitePress |

## Kiến trúc

```
Trình duyệt ──► tm-portal-ui (React + Nginx)
                    │  /api, /ws
                    ▼
              tm-portal-api (FastAPI) ──► PostgreSQL
                    │        │
              Redis Pub/Sub  RabbitMQ
              (realtime)     (sự kiện)
                    │        │
              WebSocket      ▼
                         tm-worker.notify ──► chuông / email / Telegram
```

## Chức năng chính

- Đăng nhập (email hoặc Google), JWT, khoá tài khoản sau 5 lần sai
- Phân quyền theo vai trò: PM, Member, Viewer
- Quản lý task: subtask, phụ thuộc, bảng Kanban kéo thả
- Scrum (Epic, Sprint, Burndown), Kanban, Waterfall (giai đoạn)
- Cập nhật thời gian thực qua WebSocket
- Tự động hoá theo rule và nhắc hạn
- Thông báo trong ứng dụng, email, Telegram
- Trợ lý AI: tạo task, chia nhỏ story, ước lượng thời gian

## CI/CD

- GitHub Actions: lint, format, test (độ phủ ≥ 80%), quét bảo mật, kiểm tra migration
- Build Docker image đa kiến trúc, đẩy lên GitHub Container Registry
- Server tự cập nhật bản mới, sao lưu database trước khi cập nhật, hỗ trợ rollback
