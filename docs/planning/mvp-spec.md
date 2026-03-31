# Tài Liệu Đặc Tả Kỹ Thuật: QR-Menu-MVP

**Phiên bản:** 1.0.0  
**Mục tiêu:** Xây dựng hệ thống menu kỹ thuật số quét mã QR cho khách hàng và trang quản trị cơ bản cho nhà hàng, hoàn thành MVP trong 24 giờ.

---

## 1. Công Nghệ Sử Dụng (Tech Stack)

* **Frontend:** ReactJS (Khuyến nghị dùng TailwindCSS để dựng UI tốc độ cao, Mobile-first).
* **Backend:** FastAPI (Python - tốc độ phản hồi nhanh, viết code tinh gọn).
* **Database:** Supabase (PostgreSQL - Cung cấp sẵn UI quản lý data, không mất thời gian setup server database).
* **Deployment:** Vercel (Tương thích hoàn hảo với ReactJS và hỗ trợ deploy FastAPI dễ dàng).

---

## 2. Thiết Kế Cơ Sở Dữ Liệu (Database Schema)

Hệ thống sử dụng 2 bảng cốt lõi trong Supabase.

### Bảng `categories` (Danh mục món ăn)
| Tên Cột | Kiểu Dữ Liệu | Khóa | Ghi Chú |
| :--- | :--- | :--- | :--- |
| `id` | UUID | Primary Key | Tạo tự động |
| `name` | String | | Tên danh mục (VD: Món Nước, Đồ Uống) |
| `display_order` | Integer | | Thứ tự hiển thị trên menu |

### Bảng `products` (Chi tiết món ăn)
| Tên Cột | Kiểu Dữ Liệu | Khóa | Ghi Chú |
| :--- | :--- | :--- | :--- |
| `id` | UUID | Primary Key | Tạo tự động |
| `category_id` | UUID | Foreign Key | Liên kết tới bảng `categories` |
| `name` | String | | Tên món ăn |
| `price` | Numeric | | Giá tiền |
| `image_url` | String | | Link ảnh (Lưu trữ ngoài như Imgur) |
| `is_available`| Boolean | | Trạng thái: `true` (Còn), `false` (Hết) |
| `description` | Text | | Mô tả ngắn gọn về món ăn |

---

## 3. Danh Sách API (Endpoints)

### Phía Khách Hàng (Customer Side - Chỉ đọc)
* **`GET /api/v1/menu`**
  * **Mô tả:** Lấy toàn bộ dữ liệu danh mục và các món ăn đi kèm (chỉ lấy các món có `is_available = true`).
  * **Mục đích:** Render giao diện menu cho khách quét QR.

### Phía Quản Trị (Admin Side - CRUD)
* **`GET, POST, PUT, DELETE /api/v1/admin/categories`**
  * **Mô tả:** Quản lý danh mục (Thêm, sửa tên, xóa, thay đổi thứ tự).
* **`GET, POST, PUT, DELETE /api/v1/admin/products`**
  * **Mô tả:** Quản lý món ăn (Thêm món mới, cập nhật giá, đổi trạng thái còn/hết hàng).

---

## 4. Cấu Trúc Frontend (Routing)

### `Customer View` (Khách hàng)
* **Đường dẫn:** `/` (Trang chủ)
* **Giao diện:** Mobile-first.
* **Tính năng:** * Giao diện liệt kê danh mục và món ăn tương ứng.
  * Vuốt/cuộn mượt mà.
  * Hiển thị rõ giá và ảnh minh họa.

### `Admin View` (Quản lý)
* **Đường dẫn:** `/admin-portal`
* **Giao diện:** Desktop/Tablet.
* **Tính năng:** * Bảng (Table) thống kê danh sách món ăn và danh mục.
  * Form điền thông tin thêm/sửa nhanh.
  * Nút Toggle (Bật/tắt) trạng thái còn hàng/hết hàng cực nhanh.
  * *Lưu ý MVP:* Tạm thời bảo mật bằng 1 lớp `passcode` tĩnh (biến môi trường) thay vì làm hệ thống JWT Login phức tạp.

---

## 5. Kế Hoạch Triển Khai (Deployment Plan - 24H)

1. **[Database]** Khởi tạo Project trên Supabase, tạo 2 bảng `categories` và `products` trực tiếp qua giao diện Supabase Studio.
2. **[Backend]** Khởi tạo FastAPI, kết nối tới Supabase qua thông tin `URL` và `ANON_KEY`. Viết endpoint `GET /menu` đầu tiên.
3. **[Frontend - Customer]** Tạo project React, fetch API `/menu` và render UI danh sách hiển thị trên điện thoại.
4. **[Frontend - Admin]** Tạo trang `/admin-portal` với các form HTML cơ bản gọi các API CRUD.
5. **[Deploy]** Đẩy code lên GitHub, kết nối Vercel để lấy domain chính thức.
6. **[QR Code]** Copy URL domain dán vào công cụ tạo QR Code và bàn giao bản in thử.
