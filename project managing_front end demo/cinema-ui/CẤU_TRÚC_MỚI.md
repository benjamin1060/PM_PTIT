# 📂 CẤU TRÚC THƯ MỤC MỚI

Đã tổ chức lại thư mục `pages/` thành 3 nhóm rõ ràng theo vai trò người dùng:

## 🎫 CUSTOMER (Khách hàng - Đặt vé online)
**Đường dẫn**: `pages/customer/`

### Trang:
1. `booking-step1-select-movie.html` - Chọn rạp chiếu
2. `booking-step2-select-showtime.html` - Chọn suất chiếu
3. `booking-step3-select-seat.html` - Chọn ghế ngồi
4. `booking-step4-select-fnb.html` - Chọn bỏng nước
5. `booking-step5-payment.html` - Thanh toán

### Đặc điểm:
- Giao diện khách hàng đơn giản, dễ sử dụng
- Flow đặt vé 5 bước liên tục
- Không có sidebar quản lý
- Link giữa các bước: `href="booking-step2-select-showtime.html"`
- Link về trang chủ: `href="../../index.html"`
- Link CSS/JS: `href="../../css/style.css"`, `src="../../js/main.js"`

---

## 🎬 ADMIN (Quản trị hệ thống - Toàn chuỗi rạp)
**Đường dẫn**: `pages/admin/`

### Trang:
1. `admin-dashboard.html` - Dashboard thống kê toàn hệ thống
2. `admin-movies.html` - Quản lý phim (tất cả rạp)
3. `admin-cinemas.html` - Quản lý chuỗi rạp & phòng chiếu
4. `admin-promotions.html` - Quản lý khuyến mãi
5. `admin-customers.html` - Quản lý khách hàng
6. `admin-fnb.html` - Quản lý F&B (sản phẩm)

### Đặc điểm:
- Sidebar: "🎬 CINEMA ADMIN"
- Quản lý toàn bộ hệ thống (tất cả các rạp)
- Dữ liệu system-wide (tất cả rạp, tất cả khách hàng, v.v.)
- Link giữa các trang admin: `href="admin-movies.html"`
- Link về trang chủ: `href="../../index.html"`
- Link CSS/JS: `href="../../css/style.css"`, `src="../../js/main.js"`

### Actor: **Quản trị hệ thống**

---

## 🏢 MANAGER (Quản lý rạp - Từng rạp riêng lẻ)
**Đường dẫn**: `pages/manager/`

### Trang:
1. `manager-dashboard.html` - Dashboard của 1 rạp cụ thể
2. `manager-employees.html` - Quản lý nhân viên (của rạp mình)
3. `manager-showtimes.html` - Quản lý suất chiếu (của rạp mình)

### Đặc điểm:
- Sidebar: "🎬 QUẢN LÝ RẠP"
- Chỉ quản lý 1 rạp cụ thể (VD: Galaxy Nguyễn Du)
- Dữ liệu cinema-specific (chỉ nhân viên/suất chiếu của rạp đó)
- Link giữa các trang manager: `href="manager-dashboard.html"`
- Link về trang chủ: `href="../../index.html"`
- Link CSS/JS: `href="../../css/style.css"`, `src="../../js/main.js"`

### Actor: **Quản lý rạp**

---

## 📊 SO SÁNH 3 VAI TRÒ

| Tiêu chí | Customer | Admin | Manager |
|----------|----------|-------|---------|
| **Branding** | Không có sidebar | "CINEMA ADMIN" | "QUẢN LÝ RẠP" |
| **Phạm vi** | Đặt vé | Toàn hệ thống | 1 rạp cụ thể |
| **Quản lý Phim** | ❌ | ✅ Tất cả phim | ❌ |
| **Quản lý Rạp** | ❌ | ✅ Tất cả rạp | ❌ |
| **Quản lý Nhân viên** | ❌ | ❌ | ✅ (rạp của mình) |
| **Quản lý Suất chiếu** | ❌ | ❌ | ✅ (rạp của mình) |
| **Quản lý Khách hàng** | ❌ | ✅ | ❌ |
| **Quản lý Khuyến mãi** | ❌ | ✅ | ❌ |
| **Quản lý F&B** | ❌ | ✅ Sản phẩm | ❌ |

---

## 🔗 ĐƯỜNG DẪN ĐÃ CẬP NHẬT

### Từ `index.html` (root):
- Đặt vé: `pages/customer/booking-step1-select-movie.html`

### Trong thư mục `customer/`:
- Link CSS: `../../css/style.css`
- Link JS: `../../js/main.js`
- Link về trang chủ: `../../index.html`
- Link giữa các bước: `booking-step2-select-showtime.html`

### Trong thư mục `admin/`:
- Link CSS: `../../css/style.css`
- Link JS: `../../js/main.js`
- Link về trang chủ: `../../index.html`
- Link giữa các trang: `admin-movies.html`

### Trong thư mục `manager/`:
- Link CSS: `../../css/style.css`
- Link JS: `../../js/main.js`
- Link về trang chủ: `../../index.html`
- Link giữa các trang: `manager-dashboard.html`

---

## ✅ THAY ĐỔI ĐÃ THỰC HIỆN

1. ✅ Tạo 3 thư mục con: `customer/`, `admin/`, `manager/`
2. ✅ Di chuyển 5 file booking vào `customer/`
3. ✅ Di chuyển 6 file admin vào `admin/`
4. ✅ Di chuyển 3 file manager vào `manager/`
5. ✅ Cập nhật đường dẫn CSS/JS từ `../` → `../../`
6. ✅ Cập nhật link giữa các trang (bỏ prefix như `admin-`, `booking-`, `manager-`)
7. ✅ Cập nhật link trong `index.html` trỏ đến `pages/customer/`
8. ✅ Cập nhật file `README.md` với cấu trúc mới

---

## 🎯 LỢI ÍCH

### Trước đây:
```
pages/
├── admin-dashboard.html
├── admin-movies.html
├── booking-step1-select-movie.html
├── booking-step2-select-showtime.html
├── manager-dashboard.html
└── ... (14 files trộn lẫn)
```
❌ Khó tìm kiếm
❌ Không rõ vai trò
❌ Khó bảo trì

### Bây giờ:
```
pages/
├── customer/     (5 files - Đặt vé)
├── admin/        (6 files - Quản trị hệ thống)
└── manager/      (3 files - Quản lý rạp)
```
✅ Dễ tìm kiếm
✅ Rõ ràng vai trò
✅ Dễ bảo trì
✅ Dễ mở rộng

---

## 🚀 HƯỚNG PHÁT TRIỂN

### Có thể thêm:
- `pages/staff/` - Nhân viên quầy vé (use case 1.2)
- `pages/customer/profile.html` - Trang cá nhân khách hàng
- `pages/customer/history.html` - Lịch sử đặt vé
- `pages/manager/reports.html` - Báo cáo doanh thu
- `pages/manager/rooms.html` - Quản lý phòng chiếu

---

📅 **Ngày cập nhật**: 17/10/2025
👤 **Thực hiện bởi**: GitHub Copilot
