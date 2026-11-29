# Sổ tay kỹ thuật lập trình

## Cấu trúc repo

Mỗi thư mục ở gốc repo là một sổ tay riêng cho một stack công nghệ. Mỗi sổ tay có `SUMMARY.md` là mục lục và thứ tự đọc.

```
so-tay-lap-trinh/
├─ README.md                  # trang này
├─ INDEX.md                   # trang tổng hợp
├─ commons/                   # phần dùng chung cho mọi stack
├─ tauri/                     # sổ tay Tauri 2 + SvelteKit
│  └─ SUMMARY.md
└─ web-svelte/                # sổ tay web SvelteKit (dự kiến)
   └─ SUMMARY.md
```

## Cách dùng

**Tìm và đọc**

1. Mở `INDEX.md` để chọn sổ tay phù hợp với loại dự án.
2. Mở `SUMMARY.md` của sổ tay đó để xem mục lục và thứ tự đọc.
3. Đọc theo thứ tự các chương, hoặc vào thẳng mục cần tra cứu.

**Khi ghi chép thêm**

1. Viết vào đúng chương, hoặc tạo file mới theo quy ước bên dưới.
2. Cập nhật `SUMMARY.md`.

**Formatting:** Chạy `npx prettier --write .`, máy đã cài Node

## Cấu trúc một sổ tay

```
<tên-cuốn>/
├─ SUMMARY.md                 # mục lục
├─ NN-00-<tên-chương>.md      # giới thiệu chương: chương này giải quyết gì
└─ NN-MM-<name>.md            # nội dung ghi chép trong chương
```

## Quy ước

- Phần dùng chung đặt trong `common/`; sổ tay riêng chỉ ghi phần khác biệt và trỏ sang `common/` hoặc sổ tay khác thay vì chép lại.
- Thêm sổ tay mới thì thêm một dòng vào `INDEX.md`.
- Tên folder: chữ thường, nối bằng dấu gạch ngang
- Tên file ghi chép: chữ thường, nối bằng dấu gạch ngang, có số chương và số mục `NN-MM-<name>.md`.
