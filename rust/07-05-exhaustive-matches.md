# Exhaustive Matches

Các pattern trong `match` phải bao quát **mọi** khả năng. Nếu bỏ sót một variant, code không biên dịch được:

```rust
fn plus_one(x: Option<i32>) -> Option<i32> {
  match x {
    Some(i) => Some(i + 1),
  }
}
```

```text
error[E0004]: non-exhaustive patterns: `None` not covered
 --> src/main.rs:3:15
  |
3 |         match x {
  |               ^ pattern `None` not covered
```

Compiler biết chính xác pattern nào còn thiếu. Một `match` như vậy được gọi là **exhaustive** (bao quát đầy đủ): phải xét hết mọi khả năng thì code mới hợp lệ.

Với `Option<T>`, việc bắt buộc xử lý `None` ngăn lập trình viên giả định có giá trị trong khi thực tế không có — chính là lỗi mà null hay gây ra. Đây là lý do `match` được dùng nhiều với enum.

## Nguồn

- [The Rust Book](https://doc.rust-lang.org/book/ch06-02-match.html#matches-are-exhaustive)
