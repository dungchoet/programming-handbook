# Hàm

Chương này giải quyết việc chia chương trình thành các hàm: khai báo, gọi, truyền dữ liệu vào và nhận kết quả ra. Bạn đã dùng hàm quan trọng nhất là `main`; từ khóa `fn` dùng để khai báo hàm mới.

Năm nội dung chính:

- **Khai báo và gọi hàm.** `fn ten_ham() { ... }`, gọi bằng tên kèm ngoặc đơn. Tên hàm và biến viết theo _snake case_, phân cách bằng `_`; thứ tự khai báo không quan trọng.
- **Tham số.** Mỗi tham số **bắt buộc có kiểu**, ví dụ `fn f(x: i32)`; nhiều tham số phân cách bằng dấu phẩy.
- **Câu lệnh và biểu thức.** Câu lệnh không trả về giá trị; biểu thức cho ra một giá trị — khác biệt cốt lõi so với nhiều ngôn ngữ khác.
- **Giá trị trả về.** Khai báo sau `->`; giá trị trả về là biểu thức cuối của thân hàm, **không có dấu chấm phẩy**.
- **Comments** (chú thích). `//` cho chú thích một dòng; chú thích dài cần thêm `//` ở mỗi dòng; `///` dành cho chú thích tài liệu.

Sau chương này, bạn sẽ viết được hàm có tham số và giá trị trả về, biết dùng chú thích đúng chỗ, đồng thời hiểu vì sao thêm `;` lại gây lỗi `mismatched types`.

## Nguồn

- [The Rust Book](https://doc.rust-lang.org/book/ch03-03-how-functions-work.html)
