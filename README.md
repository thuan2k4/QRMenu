# MVP-QRMenu

Hệ thống menu kỹ thuật số quét mã QR dành cho nhà hàng, tích hợp trang quản trị quản lý món ăn.

## Quick Start

### Backend (FastAPI)
1. Di chuyển vào thư mục backend: `cd backend`
2. Cài đặt dependency: `pip install -r requirements.txt` (Sắp có)
3. Chạy server: `fastapi dev main.py`

### Frontend (ReactJS)
1. Di chuyển vào thư mục frontend: `cd frontend`
2. Cài đặt dependency: `npm install`
3. Chạy ứng dụng: `npm run dev`

## Features

- **Menu QR**: Khách hàng quét mã QR để xem menu tức thì trên điện thoại.
- **Admin Portal**: Quản lý danh mục và món ăn, cập nhật trạng thái còn/hết hàng.
- **Supabase Integration**: Lưu trữ dữ liệu an toàn và quản lý dễ dàng.

## Configuration

| Variable | Description | Default |
|----------|-------------|---------|
| SUPABASE_URL | URL của dự án Supabase | - |
| SUPABASE_KEY | Anon Key của Supabase | - |
| ADMIN_PASSCODE | Mật khẩu truy cập trang Admin | `1234` |

## Documentation

- [MVP Specification](./docs/planning/mvp-spec.md)
- [API Reference](./docs/api/.gitkeep) (TBD)
- [Architecture](./docs/architecture/.gitkeep) (TBD)

## License

MIT
