# LinuxHub VN 4.1 — bản sửa lỗi GitHub Pages

Bản này dùng `index.html` Standalone đã nhúng CSS và JavaScript trực tiếp. Không cần thư mục `assets/`, không có đường dẫn CSS/JS phụ thuộc bị thiếu.

## Cách cập nhật GitHub Pages

1. Giải nén ZIP này.
2. Mở repo `BananaCatCode/LinuxHub-VN` trên GitHub.
3. Tải lên **các file bên trong thư mục đã giải nén** vào thư mục gốc của nhánh `main`.
4. Chọn ghi đè `index.html`, `sw.js`, `manifest.webmanifest` và `README.md` hiện tại; thêm mới `icon.svg`.
5. Commit thay đổi. Giữ GitHub Pages trỏ tới `main` và thư mục `/(root)`.
6. Sau khi GitHub Pages triển khai xong, mở lại website bằng `Ctrl + Shift + R`.

## Cấu trúc

```text
LinuxHub-VN/
├── index.html              # Giao diện + CSS + JavaScript đã gộp
├── manifest.webmanifest    # PWA manifest
├── sw.js                   # Service Worker cache mới, không tham chiếu assets/
├── icon.svg                # Biểu tượng LinuxHub
└── README.md
```

Lưu ý: tải lên nội dung đã giải nén, không tải nguyên file ZIP lên repo.
