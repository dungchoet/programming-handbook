# Khai báo và gọi hàm

Khai báo hàm bằng `fn`, sau đó là tên hàm, cặp ngoặc đơn và thân hàm trong ngoặc nhọn:

```rust
fn main() {
  println!("Hello, world!");

  another_function();
}

fn another_function() {
  println!("Another function.");
}
```

Gọi hàm bằng tên kèm `()`. Khi chạy, chương trình in `Hello, world!` trước rồi mới tới `Another function.`, vì các dòng trong `main` thực thi theo thứ tự xuất hiện.

`another_function` được khai báo **sau** `main` mà vẫn gọi được. Rust không quan tâm thứ tự khai báo, miễn hàm nằm trong phạm vi mà nơi gọi nhìn thấy.

## Quy ước đặt tên

Tên hàm và tên biến dùng **snake case**: toàn chữ thường, các từ phân cách bằng `_`, ví dụ `another_function`, `print_labeled_measurement`. Viết kiểu `anotherFunction` sẽ bị lint `non_snake_case` cảnh báo.

## Nguồn

- [The Rust Book](https://doc.rust-lang.org/book/ch03-03-how-functions-work.html#functions)
