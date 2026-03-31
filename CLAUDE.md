# CLAUDE.md — QR-Menu-MVP Project Rules

## 1. Project Overview

**Project:** QR-Menu-MVP  
**Version:** 1.0.0  
**Mục tiêu:** Cung cấp menu kỹ thuật số qua mã QR và giao diện quản lý món ăn cơ bản.  
**Deadline constraint:** MVP trong 24h — ưu tiên tốc độ, đơn giản, chạy được.

---

## 2. Tech Stack

| Layer      | Technology                          |
|------------|-------------------------------------|
| Frontend   | ReactJS + TailwindCSS               |
| Backend    | FastAPI (Python)                    |
| Database   | Supabase (PostgreSQL)               |
| Deployment | Vercel (monorepo hoặc tách biệt)    |

> **Rule:** Không dùng thư viện ngoài danh sách trên nếu không được approve. Giữ dependency tối thiểu.

---

## 3. Repository Structure

```
qr-menu-mvp/
├── frontend/          # ReactJS app
│   ├── src/
│   │   ├── pages/
│   │   │   ├── CustomerMenu.jsx   # Route: /
│   │   │   └── AdminPortal.jsx    # Route: /admin-portal
│   │   ├── components/
│   │   └── api/                   # Axios/fetch wrappers
│   ├── public/
│   └── tailwind.config.js
├── backend/           # FastAPI app
│   ├── main.py
│   ├── routers/
│   │   ├── menu.py                # /api/v1/menu
│   │   ├── admin_categories.py    # /api/v1/admin/categories
│   │   └── admin_products.py     # /api/v1/admin/products
│   ├── models/
│   ├── schemas/
│   └── db.py                      # Supabase client
├── CLAUDE.md
└── README.md
```

---

## 4. Database Schema

### Table: `categories`
| Column          | Type    | Notes              |
|-----------------|---------|--------------------|
| `id`            | uuid    | Primary Key        |
| `name`          | string  | Tên danh mục       |
| `display_order` | integer | Thứ tự hiển thị    |

### Table: `products`
| Column          | Type    | Notes                      |
|-----------------|---------|----------------------------|
| `id`            | uuid    | Primary Key                |
| `category_id`   | uuid    | Foreign Key → categories   |
| `name`          | string  | Tên món                    |
| `price`         | numeric | Giá tiền (VND)             |
| `image_url`     | string  | Link ảnh                   |
| `is_available`  | boolean | Còn hàng / Hết hàng        |
| `description`   | text    | Mô tả ngắn (nullable)      |

> **Rule:** Không thêm cột mới vào schema nếu không cần thiết cho MVP. Migration qua Supabase Dashboard.

---

## 5. API Endpoints

### Customer Side
| Method | Path             | Description                                        |
|--------|------------------|----------------------------------------------------|
| GET    | `/api/v1/menu`   | Lấy toàn bộ danh mục + món đang `is_available=true`|

### Admin Side
| Method              | Path                        | Description              |
|---------------------|-----------------------------|--------------------------|
| GET/POST/PUT/DELETE | `/api/v1/admin/categories`  | CRUD danh mục            |
| GET/POST/PUT/DELETE | `/api/v1/admin/products`    | CRUD món ăn              |

#### Response format chuẩn (tất cả endpoints):
```json
{
  "success": true,
  "data": { ... },
  "error": null
}
```

> **Rule:** Luôn trả về HTTP status code đúng (200, 201, 400, 404, 500). Không để lộ stack trace ra response.

---

## 6. Frontend Routing

| Path             | Component       | Mô tả                                               |
|------------------|-----------------|-----------------------------------------------------|
| `/`              | `CustomerMenu`  | Menu hiển thị cho khách — Mobile-first, scan QR     |
| `/admin-portal`  | `AdminPortal`   | Quản lý món — dành cho chủ nhà hàng                 |

### Customer View (`/`) — Design Rules
- **Mobile-first** — thiết kế cho màn hình 375px trở lên.
- Cuộn theo danh mục (sticky category tabs hoặc anchor links).
- Hiển thị: tên món, ảnh, giá (format VND), trạng thái còn/hết.
- Món hết hàng (`is_available=false`) hiển thị mờ + badge "Hết hàng", **không ẩn**.
- Không cần auth.

### Admin View (`/admin-portal`) — Design Rules
- Desktop-first nhưng responsive cơ bản.
- Bảng danh sách món (HTML Table hoặc TailwindCSS table).
- Form thêm/sửa nhanh (inline hoặc modal đơn giản).
- Nút toggle `is_available` ngay trên bảng — không cần reload trang.
- Không cần auth cho MVP (bảo mật bằng URL khó đoán nếu cần).

---

## 7. Coding Rules

### General
- **Ngôn ngữ comment:** Tiếng Việt được phép, nhưng code identifier phải bằng Tiếng Anh.
- Không hardcode URL/key — dùng biến môi trường.
- Xử lý lỗi ở mọi API call, hiển thị thông báo người dùng thân thiện.

### Backend (FastAPI)
- Dùng `pydantic` cho tất cả request/response schemas.
- Supabase client khởi tạo 1 lần trong `db.py`, import vào các router.
- Prefix tất cả router: `/api/v1`.
- CORS: cho phép origin frontend (cấu hình qua env `FRONTEND_URL`).

```python
# Ví dụ cấu trúc router
@router.get("/menu")
async def get_menu():
    # Lấy categories + products is_available=True
    # Group products theo category
    # Return chuẩn format
```

### Frontend (React + TailwindCSS)
- Dùng functional components + hooks, không dùng class components.
- API base URL lấy từ `VITE_API_BASE_URL` (env variable).
- Tách logic gọi API ra file riêng trong `src/api/`.
- Loading state và error state bắt buộc cho mọi data-fetch component.

```jsx
// Pattern chuẩn cho data fetching
const [data, setData] = useState(null);
const [loading, setLoading] = useState(true);
const [error, setError] = useState(null);
```

---

## 8. Environment Variables

### Backend (`.env`)
```
SUPABASE_URL=https://xxxx.supabase.co
SUPABASE_KEY=your-service-role-key
FRONTEND_URL=https://your-vercel-url.vercel.app
```

### Frontend (`.env`)
```
VITE_API_BASE_URL=https://your-backend.vercel.app
```

> **Rule:** Không commit file `.env` lên git. Thêm vào `.gitignore`.

---

## 9. Deployment Plan (Step-by-step)

| Bước | Hành động                                                                 |
|------|---------------------------------------------------------------------------|
| 1    | Khởi tạo Supabase project, tạo bảng `categories` và `products`           |
| 2    | Viết FastAPI, kết nối Supabase, test `GET /api/v1/menu` local            |
| 3    | Build React Customer View, kết nối API, test hiển thị menu               |
| 4    | Build React Admin View, test CRUD món ăn + toggle trạng thái             |
| 5    | Deploy backend lên Vercel (hoặc Railway nếu FastAPI có vấn đề với Vercel)|
| 6    | Deploy frontend lên Vercel, set env variables                             |
| 7    | Dùng URL trang chủ (`/`) tạo QR Code (dùng qr-code-generator.com)        |

---

## 10. MVP Constraints (Không làm trong v1.0)

- ❌ Authentication / login cho admin
- ❌ Upload ảnh trực tiếp (dùng URL ảnh có sẵn)
- ❌ Gọi món / giỏ hàng / đặt bàn
- ❌ Multi-restaurant / multi-tenant
- ❌ Analytics / báo cáo doanh thu
- ❌ Push notification

> Nếu được yêu cầu implement các tính năng trên trong phạm vi v1.0, Claude phải từ chối và ghi nhận vào backlog.

---

## 11. Definition of Done (DoD)

Một task được coi là **Done** khi:
- [ ] Code chạy được ở local không có lỗi console.
- [ ] API trả về đúng format đã định nghĩa.
- [ ] UI hiển thị loading state khi fetch, error state khi thất bại.
- [ ] Không có hardcoded secrets hoặc localhost URL trong code.
- [ ] Deploy lên Vercel và URL public hoạt động đúng.