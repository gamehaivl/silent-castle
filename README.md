# GameHaiVL - Silent Castle GitHub Pages

Bộ code này được tĩnh hóa từ HTML WordPress/Flatsome gốc để chạy ổn định trên GitHub Pages.

## Cách deploy

1. Giải nén file ZIP.
2. Upload toàn bộ nội dung thư mục này lên repository GitHub.
3. Vào **Settings → Pages**.
4. Chọn branch `main` và thư mục `/root`.
5. Lưu lại và mở link GitHub Pages được cấp.

## Cấu trúc

```text
index.html
404.html
robots.txt
.nojekyll
assets/
  css/github-fix.css
  js/github-fix.js
```

## Ghi chú fix lỗi hiển thị

- Đã bỏ `wpadminbar`, script admin, comment/wpDiscuz và các đoạn Ajax động không chạy trên GitHub Pages.
- Đã giữ CSS Flatsome/child theme gốc để giao diện sát bản WordPress.
- Đã thêm CSS/JS fallback trong `assets` để chống vỡ layout khi chạy tĩnh.
- Đã sửa link ảnh/icon `/wp-content/...` sang URL đầy đủ `https://gamehaivl.com/wp-content/...`.
- Nút tải/Ajax động được chuyển về link tĩnh của bài gốc để tránh lỗi CORS/admin-ajax.
