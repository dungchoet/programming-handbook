# Ownership of Struct Data

Trong định nghĩa `User`, các field dùng `String` (kiểu sở hữu) chứ không dùng `&str` (chuỗi tham chiếu). Đây là lựa chọn có chủ đích: mỗi instance sở hữu toàn bộ dữ liệu của nó, và dữ liệu còn hợp lệ chừng nào cả struct còn hợp lệ.

Struct cũng có thể lưu tham chiếu tới dữ liệu do nơi khác sở hữu, nhưng phải khai báo **lifetime** (vòng đời) để compiler biết dữ liệu được tham chiếu sống ít nhất bằng struct:

```rust
struct User {
  active: bool,
  username: &str,
  email: &str,
  sign_in_count: u64,
}
```

Đoạn code trên không biên dịch được:

```text
error[E0106]: missing lifetime specifier
 --> src/main.rs:3:15
  |
3 |     username: &str,
  |               ^ expected named lifetime parameter
```

Compiler gợi ý thêm tham số lifetime có tên, ví dụ `struct User<'a>` với `username: &'a str`. Chương 10 sẽ trình bày cách sửa. Trước đó, cách đơn giản là dùng kiểu sở hữu như `String` thay cho tham chiếu như `&str`.

## Nguồn

- [The Rust Book](https://doc.rust-lang.org/book/ch05-01-defining-structs.html#ownership-of-struct-data)
