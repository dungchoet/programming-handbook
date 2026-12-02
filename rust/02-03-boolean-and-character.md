# Boolean và ký tự

## Kiểu Boolean

`bool` chỉ có hai giá trị: `true` và `false`, chiếm **1 byte**. Kiểu này chủ yếu dùng trong điều kiện, ví dụ biểu thức `if`.

```rust
fn main() {
  let t = true;
  let f: bool = false; // chú thích kiểu tường minh
}
```

Khác với C, Rust không tự động đổi số nguyên hay con trỏ sang `bool`: điều kiện trong `if` bắt buộc phải là `bool`.

## Kiểu ký tự

`char` là kiểu chữ cái nguyên thủy nhất, chiếm **4 byte** và lưu một **Unicode scalar value** (giá trị vô hướng Unicode):

```rust
fn main() {
  let c = 'z';
  let z: char = 'ℤ';
  let heart_eyed_cat = '😻';
}
```

- Literal `char` dùng **nháy đơn** `'a'`; chuỗi dùng **nháy kép** `"a"`.
- `char` chứa được chữ có dấu, chữ Hán/Nhật/Hàn, emoji và ký tự zero-width.
- Khoảng hợp lệ: `U+0000`–`U+D7FF` và `U+E000`–`U+10FFFF`.

Một `char` là một Unicode scalar value, **không** nhất thiết là một "ký tự" theo cảm nhận thông thường: chữ có dấu viết dạng tổ hợp, hay emoji ghép từ nhiều codepoint, sẽ gồm nhiều `char`. Chuỗi và cách xử lý UTF-8 được bàn ở chương 8.

## Nguồn

- [The Rust Book](https://doc.rust-lang.org/book/ch03-02-data-types.html)
