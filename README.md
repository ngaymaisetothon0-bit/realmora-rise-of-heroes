# Realmora: Rise of Heroes — Landing Page

Landing page responsive cho game 2D, xây dựng hoàn toàn bằng HTML5, CSS3 và JavaScript thuần. Không cần backend hay bước cài đặt.

Tên miền chính dự kiến: `https://realmora.dev`

## Chạy trên máy

Cách nhanh nhất: mở trực tiếp `index.html` bằng trình duyệt.

Để chạy qua local server (khuyến nghị):

```bash
python -m http.server 8080
```

Sau đó mở `http://localhost:8080`.

## Cấu trúc

```text
.
├── index.html
├── styles.css
├── script.js
└── assets/
    └── images/
        ├── demo-hero-v2.webp
        ├── demo-character-v2.webp
        ├── demo-gameplay-town-v2.webp
        ├── demo-gameplay-combat-v2.webp
        └── demo-gameplay-shrine-v2.webp
```

## Thay nội dung

- **Tên game, slogan, mô tả:** tìm các đoạn chữ tương ứng trong `index.html`.
- **Màu sắc, font, chiều rộng:** chỉnh các biến trong khối `:root` ở đầu `styles.css`.
- **Logo chữ:** thay nội dung trong các thẻ `.brand`. Nếu dùng logo ảnh, thay toàn bộ `.brand-mark` bằng `<img src="assets/images/logo.png" alt="Tên game">`.
- **Ảnh:** chép ảnh mới vào `assets/images`, sau đó cập nhật thuộc tính `src` trong `index.html`. Nên dùng WebP/AVIF hoặc PNG đã tối ưu.
- **Ảnh demo:** năm file WebP bắt đầu bằng `demo-` được tạo riêng cho bản landing page này. Các bản PNG chất lượng gốc cũng được giữ trong thư mục để bạn chỉnh sửa về sau. Có thể thay từng file mà không cần sửa bố cục nếu giữ gần đúng tỷ lệ ảnh hiện tại.
- **Trailer:** thay phần ID `ScMzIvxBSi4` trong URL iframe YouTube bằng ID video của bạn.
- **Liên kết tải game:** thay URL Google Play, App Store và Windows trong khu vực `id="tai-game"`. Khi có link Windows, bỏ `data-download="windows"` và thay `href="#"` bằng URL thật.
- **Mạng xã hội:** thay bốn URL Facebook, TikTok, YouTube và Discord trong phần footer.
- **Thông số nhân vật:** sửa `--value` tại ba thanh chỉ số trong `index.html`.

## Triển khai

Đây là website tĩnh, có thể triển khai bằng cách tải toàn bộ thư mục lên:

- GitHub Pages
- Netlify
- Cloudflare Pages
- Vercel
- hosting cPanel bất kỳ

Đảm bảo giữ nguyên cấu trúc thư mục và phân biệt chữ hoa/chữ thường trong tên file.

Khi tên miền `realmora.dev` đã được đăng ký, hãy thêm tên miền này vào phần **Custom domains** của dịch vụ hosting và cấu hình DNS theo hướng dẫn của nhà cung cấp.

## Gợi ý tối ưu trước khi phát hành

1. Thay trailer và toàn bộ URL mẫu bằng liên kết chính thức.
2. Nén ảnh gameplay sang WebP để giảm dung lượng tải.
3. Cập nhật `title`, `description` và ảnh chia sẻ mạng xã hội theo tên game chính thức.
4. Kiểm tra lại trang trên thiết bị thật trước khi chạy chiến dịch.
