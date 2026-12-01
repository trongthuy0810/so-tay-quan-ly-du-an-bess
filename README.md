# SO TAY QUAN LY DU AN BESS

Tên hiển thị: **SỔ TAY QUẢN LÝ DỰ ÁN BESS**

## Kiến trúc đã chốt

Ứng dụng web tĩnh, không sử dụng API, Backend, cơ sở dữ liệu hoặc đăng nhập.

```text
SO TAY QUAN LY DU AN BESS/
├── public/
│   └── index.html
├── package.json
└── README.md
```

## Triển khai Vercel

1. Giải nén bộ mã nguồn.
2. Đưa thư mục dự án lên GitHub.
3. Trên Vercel, import repository tương ứng.
4. Chọn Framework Preset: Other.
5. Build Command: để trống.
6. Output Directory: `public`.
7. Deploy.

## Lưu ý về bảo vệ thuật toán

Do ứng dụng không có Backend/API, mã JavaScript tính toán phải chạy trên trình duyệt và được gửi đến người dùng. Vì vậy không thể bảo mật tuyệt đối công thức/thuật toán khỏi việc xem mã nguồn. Có thể làm rối mã (obfuscation) và tối ưu đóng gói để tăng độ khó khi đọc, nhưng đây không phải cơ chế bảo mật tuyệt đối.

## Trạng thái

- [x] Giữ lại ứng dụng HTML gốc trong `public/index.html`.
- [x] Loại bỏ API và Backend.
- [x] Loại bỏ Calculation Engine phía máy chủ.
- [ ] Kiểm tra toàn bộ chức năng và tính toán sau khi triển khai.
