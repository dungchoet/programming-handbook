# Enums

**Enum** (kiểu liệt kê, viết tắt của enumeration) cho phép định nghĩa một kiểu bằng cách liệt kê các **variant** (biến thể) mà giá trị của kiểu đó có thể nhận. Nếu struct gom các field liên quan thành một nhóm, enum nói rằng giá trị là **một trong** tập giá trị đã liệt kê, không đồng thời là nhiều giá trị.

Chương này cũng giới thiệu **pattern matching** (so khớp mẫu) — so khớp giá trị với từng pattern để lấy dữ liệu bên trong và chọn nhánh xử lý.

Ví dụ, một địa chỉ IP chỉ có thể là IPv4 hoặc IPv6. Enum phù hợp để biểu diễn tập lựa chọn hữu hạn như vậy.

Chương này gồm:

- [Định nghĩa enum](07-01-defining-an-enum.md): khai báo variant, tạo giá trị, gắn dữ liệu vào variant.
- [Option enum](07-02-option-enum.md): biểu diễn giá trị có thể có hoặc không, thay cho null.
- [Match](07-03-match.md): so khớp giá trị với từng pattern và chạy arm khớp đầu tiên.
- [Patterns ràng buộc giá trị](07-04-patterns-that-bind-values.md): lấy dữ liệu bên trong variant.
- [Match đầy đủ](07-05-exhaustive-matches.md): compiler bắt buộc xử lý mọi trường hợp.
- [Catch-all patterns](07-06-catch-all-patterns.md): xử lý mọi giá trị còn lại bằng biến hoặc `_`.
- [If let](07-07-if-let.md): xử lý gọn khi chỉ quan tâm một pattern.
- [Let else](07-08-let-else.md): ràng buộc giá trị hoặc thoát sớm, giữ luồng chính thẳng.

## Ghi nhớ

| Cú pháp                             | Công dụng                                      |
| ----------------------------------- | ---------------------------------------------- |
| `enum Ten { A, B }`                 | Định nghĩa enum với các variant                |
| `Ten::A`                            | Tạo giá trị của một variant                    |
| `Ten::A(data)`                      | Variant mang dữ liệu                           |
| `Option<T>`                         | Có giá trị (`Some`) hoặc không có (`None`)     |
| `match value { pattern => code }`   | So khớp; chạy arm đầu tiên khớp                |
| `_`                                 | Pattern bắt tất cả, không ràng buộc giá trị    |
| `if let pattern = expr`             | Xử lý gọn một pattern                          |
| `let pattern = expr else { ... };`  | Ràng buộc nếu khớp, nếu không thì thoát sớm    |

## Nguồn

- [The Rust Book](https://doc.rust-lang.org/book/ch06-00-enums.html)
