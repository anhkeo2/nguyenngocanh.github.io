# CODE CNPM – Website bán quần áo nữ (HTML/CSS)

## Cấu trúc thư mục 
- `index.html`: Trang chủ (entry chính)
- `pages/`: Các trang con
- `css/`: Toàn bộ file CSS
- `assets/`: Tài nguyên (ảnh, icon, ...). Hiện có sẵn `assets/images/` để bạn bỏ ảnh vào.

```
CODE_CNPM/
  index.html
  pages/
    aodai.html
    dangnhap.html
    dangnhap2.html
    phamloai.html
    quan.html
    sanpham.html
    setbo.html
    topbanchay.html
    trangchu.html
  css/
    aodai.css
    dangnhap.css
    dangnhap2.css
    phanloai.css
    quan.css
    sanpham.css
    setbo.css
    topbanchay.css
    trangchu.css
  assets/
    images/
```

## Cách chạy dự án
### Cách 1: Mở trực tiếp bằng trình duyệt
1. Giải nén dự án
2. Mở file `index.html` bằng Chrome/Edge/Firefox

### Cách 2 (khuyến khích): Chạy bằng Live Server (VS Code)
1. Cài VS Code
2. Cài extension **Live Server**
3. Mở thư mục dự án trong VS Code
4. Chuột phải `index.html` → **Open with Live Server**

## Nếu bạn muốn chỉnh thêm
- Tạo `assets/images/` và đổi đường dẫn ảnh về `assets/images/...`
- Gom phần header/footer thành 1 kiểu CSS chung để giảm lặp
    setbo.html
    topbanchay.html
    trangchu.html
  css/
    aodai.css
    dangnhap.css
    dangnhap2.css
    phanloai.css
    quan.css
    sanpham.css
    setbo.css
    topbanchay.css
    trangchu.css
  assets/
    images/
```

## Cách chạy (không cần cài gì)
### Cách 1: Mở trực tiếp
1. Mở thư mục dự án
2. Double click `index.html`
3. Website sẽ chạy trên trình duyệt

### Cách 2: Chạy bằng Live Server (khuyến khích khi demo/chỉnh sửa)
1. Cài **VS Code**
2. Cài extension **Live Server**
3. Mở thư mục dự án bằng VS Code
4. Chuột phải `index.html` → **Open with Live Server**

## Ghi chú
-toàn bộ đường dẫn CSS và đường dẫn về Trang chủ:
  - Các trang trong `pages/` trỏ CSS bằng `../css/...`
  - Link "Trang chủ" trong các trang con trỏ về `../index.html`

### Cách 2: Chạy bằng Live Server (khuyến khích khi demo/chỉnh sửa)
1. Cài VS Code
2. Cài extension **Live Server**
3. Mở thư mục dự án bằng VS Code
4. Chuột phải `index.html` → **Open with Live Server**

