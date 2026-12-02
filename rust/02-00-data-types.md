# Kiểu dữ liệu

Chương này giải quyết việc chọn kiểu dữ liệu trong Rust. Mỗi giá trị đều có một kiểu, và kiểu quyết định cách chương trình xử lý giá trị đó. Rust **statically typed** (định kiểu tĩnh): trình biên dịch phải biết kiểu của mọi biến ngay lúc biên dịch. Phần lớn trường hợp compiler tự suy ra kiểu; khi có nhiều khả năng, ta phải chú thích, chẳng hạn `let guess: u32 = "42".parse().expect("Not a number!");`.

Kiểu dữ liệu chia làm hai nhóm: **scalar** (vô hướng) là một giá trị đơn, và **compound** (hợp nhất) gom nhiều giá trị. Mỗi nhóm có cách lưu trữ và truy cập riêng, nên chương lần lượt đi qua từng kiểu.

Nội dung mở đầu với [số nguyên](02-01-integer-types.md), nhóm kiểu nhiều nhất: `i8` đến `i128`, `u8` đến `u128`, cùng `isize` và `usize` có độ lớn phụ thuộc kiến trúc. Bạn sẽ thấy khoảng giá trị của từng kiểu, cách viết literal và điều gì xảy ra khi phép tính vượt quá giới hạn.

Tiếp theo là [số thực](02-02-floating-point.md), với `f32`, `f64` và cách xử lý sai số làm tròn. Toán tử và ký hiệu đầy đủ được gom ở [Phụ lục B](appendix-b-operators.md).

Sau đó, [Boolean và ký tự](02-03-boolean-and-character.md) giới thiệu `bool` một byte và `char` bốn byte, đủ chỗ cho một giá trị Unicode.

Cuối cùng, hai kiểu hợp nhất: [tuple](02-04-tuple.md) gom nhiều giá trị có thể khác kiểu, còn [mảng](02-05-array.md) gom nhiều giá trị cùng kiểu. Cả hai có độ dài cố định và truy cập bằng chỉ số.

Sau chương này, bạn sẽ biết chọn kiểu cho từng loại dữ liệu và tránh hai lỗi thường gặp: tràn số nguyên và truy cập ngoài phạm vi mảng.

## Nguồn

- [The Rust Book](https://doc.rust-lang.org/book/ch03-02-data-types.html)
