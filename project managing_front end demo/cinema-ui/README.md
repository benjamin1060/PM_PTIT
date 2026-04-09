# 🎬 Hệ Thống Quản Lý Rạp Chiếu Phim

## 📋 Mô tả dự án

Đây là giao diện tĩnh (static UI) cho hệ thống quản lý rạp chiếu phim, được thiết kế với HTML, CSS và JavaScript thuần túy. Giao diện bao gồm đầy đủ các chức năng cho khách hàng đặt vé online, nhân viên bán vé tại quầy, và quản trị viên quản lý hệ thống.

## ✨ Tính năng chính

### 🎫 Dành cho Khách hàng
- **Trang chủ**: Xem danh sách phim đang chiếu và sắp chiếu
- **Đặt vé Online**: Quy trình đặt vé 5 bước
  1. Chọn rạp chiếu
  2. Chọn suất chiếu (ngày giờ, phòng chiếu)
  3. Chọn ghế ngồi (ghế thường, ghế VIP)
  4. Chọn dịch vụ F&B (bỏng, nước, combo)
  5. Thanh toán và nhận vé

### 👨‍💼 Dành cho Quản trị viên
- **Dashboard**: Xem thống kê tổng quan (doanh thu, vé bán, khách hàng)
- **Quản lý phim**: Thêm, sửa, xóa thông tin phim
- **Quản lý rạp**: Quản lý chuỗi rạp và phòng chiếu
- **Quản lý khuyến mãi**: Tạo và quản lý mã giảm giá
- **Quản lý khách hàng**: Xem và chỉnh sửa thông tin khách hàng
- **Quản lý F&B**: Quản lý thực đơn bỏng nước và combo

## 📁 Cấu trúc thư mục

```
cinema-ui/
├── index.html              # Trang chủ website
├── README.md               # File hướng dẫn này
├── css/
│   └── style.css          # CSS chính với biến và styles chung
├── js/
│   └── main.js            # JavaScript chính
├── images/                # Thư mục chứa hình ảnh (film1-9.jpg)
└── pages/                 # Các trang con (phân theo 3 nhóm)
    │
    ├── customer/          # 🎫 Trang khách hàng (Đặt vé online)
    │   ├── booking-step1-select-movie.html      # Bước 1: Chọn rạp
    │   ├── booking-step2-select-showtime.html   # Bước 2: Chọn suất chiếu
    │   ├── booking-step3-select-seat.html       # Bước 3: Chọn ghế
    │   ├── booking-step4-select-fnb.html        # Bước 4: Chọn F&B
    │   └── booking-step5-payment.html           # Bước 5: Thanh toán
    │
    ├── admin/             # 🎬 Quản trị hệ thống (Admin toàn chuỗi rạp)
    │   ├── admin-dashboard.html                 # Dashboard quản trị
    │   ├── admin-movies.html                    # Quản lý phim
    │   ├── admin-cinemas.html                   # Quản lý chuỗi rạp & phòng chiếu
    │   ├── admin-promotions.html                # Quản lý khuyến mãi
    │   ├── admin-customers.html                 # Quản lý khách hàng
    │   └── admin-fnb.html                       # Quản lý F&B
    │
    └── manager/           # 🏢 Quản lý rạp (Manager của từng rạp)
        ├── manager-dashboard.html               # Dashboard quản lý rạp
        ├── manager-employees.html               # Quản lý nhân viên
        └── manager-showtimes.html               # Quản lý suất chiếu
```

## 🎨 Thiết kế

### Màu sắc chủ đạo
- **Primary (Đỏ)**: #e50914 - Màu chủ đạo, nút CTA
- **Secondary (Đen)**: #1a1a1a - Background, sidebar
- **Background**: #141414 - Nền tối
- **Text**: #ffffff - Chữ trắng trên nền tối

### Phong cách
- **Dark Theme**: Thiết kế theo phong cách tối hiện đại
- **Card-based Layout**: Sử dụng card cho các thành phần
- **Responsive**: Tương thích với mobile, tablet, desktop
- **Consistent**: Đồng bộ về màu sắc, spacing, typography

## 🚀 Cách sử dụng

### 1. Mở trực tiếp trong trình duyệt
```bash
# Mở file index.html bằng trình duyệt
# Hoặc click đúp vào file index.html
```

### 2. Sử dụng Live Server (Khuyến nghị)
Nếu bạn sử dụng VS Code:
1. Cài đặt extension "Live Server"
2. Click chuột phải vào `index.html`
3. Chọn "Open with Live Server"

### 3. Sử dụng Python HTTP Server
```bash
# Di chuyển vào thư mục dự án
cd cinema-ui

# Chạy server
python -m http.server 8000

# Truy cập: http://localhost:8000
```

## 📱 Các trang chính

### Khách hàng
- **Trang chủ**: `index.html`
- **Đặt vé**: `pages/booking-step1-select-movie.html` → ... → `pages/booking-step5-payment.html`

### Quản trị viên
- **Dashboard**: `pages/admin-dashboard.html`
- **Quản lý phim**: `pages/admin-movies.html`
- **Quản lý rạp**: `pages/admin-cinemas.html`
- **Quản lý khuyến mãi**: `pages/admin-promotions.html`
- **Quản lý khách hàng**: `pages/admin-customers.html`
- **Quản lý F&B**: `pages/admin-fnb.html`

## 🔧 Tùy chỉnh

### Thay đổi màu sắc
Mở file `css/style.css` và chỉnh sửa các biến CSS trong `:root`:

```css
:root {
    --primary-color: #e50914;    /* Màu chính */
    --secondary-color: #1a1a1a;  /* Màu phụ */
    --bg-primary: #141414;        /* Nền chính */
    /* ... */
}
```

### Thay đổi hình ảnh
- Thêm hình ảnh vào thư mục `images/`
- Cập nhật đường dẫn trong HTML:
  ```html
  <img src="images/ten-anh.jpg" alt="Mô tả">
  ```

### Thêm tính năng JavaScript
- Mở file `js/main.js`
- Sử dụng object `CinemaApp` để thêm function mới:
  ```javascript
  CinemaApp.newFunction = function() {
      // Code của bạn
  };
  ```

## 📝 Ghi chú

### Dữ liệu giả (Mock Data)
- Tất cả dữ liệu hiện tại đều là dữ liệu giả để demo
- Khi tích hợp backend, cần thay thế bằng API calls

### Placeholder Images
- Đang sử dụng `https://via.placeholder.com` cho hình ảnh demo
- Thay thế bằng hình ảnh thật khi triển khai

### Chức năng cần bổ sung
- [ ] Form validation chi tiết
- [ ] Xác thực người dùng (authentication)
- [ ] Tích hợp payment gateway thật
- [ ] Tích hợp API backend
- [ ] Responsive tốt hơn cho mobile
- [ ] Accessibility improvements

## 🛠️ Công nghệ sử dụng

- **HTML5**: Cấu trúc trang
- **CSS3**: Styling với CSS Variables, Flexbox, Grid
- **JavaScript (Vanilla)**: Tương tác, không sử dụng framework
- **Font**: Segoe UI (system font)

## 📞 Hỗ trợ

Nếu có vấn đề hoặc câu hỏi:
1. Kiểm tra lại cấu trúc thư mục
2. Đảm bảo đường dẫn file CSS/JS đúng
3. Xem console của trình duyệt để debug

## 📄 License

Dự án này chỉ phục vụ mục đích học tập và demo.

## 🎯 Roadmap

### Phase 1: Giao diện tĩnh ✅
- [x] Trang chủ
- [x] Flow đặt vé online (5 bước)
- [x] Admin dashboard
- [x] Quản lý phim
- [x] CSS chung và biến

### Phase 2: Tương lai
- [ ] Thêm các trang admin còn lại
- [ ] Tích hợp backend API
- [ ] Authentication & Authorization
- [ ] Payment integration
- [ ] Responsive improvements
- [ ] Unit tests

---

**Phát triển bởi**: Cinema Team  
**Ngày tạo**: 16/10/2025  
**Phiên bản**: 1.0.0
