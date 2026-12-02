# Tham số

Một **parameter** (tham số) là biến nằm trong chữ ký hàm; một **argument** (đối số) là giá trị cụ thể truyền vào khi gọi. Trong cách nói thường ngày, hai từ này hay được dùng lẫn cho nhau.

```rust
fn main() {
  another_function(5);
}

fn another_function(x: i32) {
  println!("The value of x is: {x}"); // 5
}
```

Trong chữ ký hàm, **bắt buộc khai báo kiểu của từng tham số**. Đây là quyết định có chủ đích: khi hàm đã ghi rõ kiểu, compiler hiếm khi cần bạn chú thích kiểu ở nơi khác, và thông báo lỗi cũng chính xác hơn.

Nhiều tham số thì phân cách bằng dấu phẩy:

```rust
fn main() {
  print_labeled_measurement(5, 'h');
}

fn print_labeled_measurement(value: i32, unit_label: char) {
  println!("The measurement is: {value}{unit_label}"); // 5h
}
```

Lưu ý: `5` được truyền cho `value` kiểu `i32`, còn `'h'` cho `unit_label` kiểu `char`. Truyền sai kiểu là lỗi biên dịch, không phải lỗi lúc chạy.

## Nguồn

- [The Rust Book](https://doc.rust-lang.org/book/ch03-03-how-functions-work.html#parameters)
