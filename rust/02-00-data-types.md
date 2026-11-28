# Kiểu dữ liệu

Chương này giải quyết việc chọn kiểu dữ liệu trong Rust. Mỗi giá trị đều có một kiểu, và kiểu quyết định cách chương trình xử lý giá trị đó. Rust **định kiểu tĩnh** (statically typed): trình biên dịch phải biết kiểu của mọi biến ngay lúc biên dịch. Phần lớn trường hợp compiler tự suy ra kiểu; khi có nhiều khả năng, ta phải chú thích, ví dụ `let guess: u32 = "42".parse().expect("Not a number!");`.

Hai nhóm kiểu dữ liệu:

- **Vô hướng (scalar).** Một giá trị đơn: số nguyên, số thực, Boolean, ký tự.
- **Hợp nhất (compound).** Nhiều giá trị: tuple và mảng.

Nội dung chính:

- **Số nguyên.** `i8`…`i128`, `u8`…`u128`, `isize`, `usize`; literal và tràn số.
- **Số thực và phép toán.** `f32`, `f64` cùng `+ - * / %`.
- **Boolean và ký tự.** `bool` một byte; `char` bốn byte, chứa Unicode.
- **Tuple và mảng.** Độ dài cố định, truy cập bằng chỉ số.

Sau chương này, bạn sẽ biết chọn kiểu cho từng loại dữ liệu và tránh hai lỗi thường gặp: tràn số nguyên và truy cập ngoài phạm vi mảng.
