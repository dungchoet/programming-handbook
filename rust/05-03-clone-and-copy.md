# Clone and Copy

Khi không muốn mất biến cũ sau khi gán, có hai cách: gọi `clone` để sao chép cả dữ liệu trên heap, hoặc dựa vào trait `Copy` nếu kiểu đó nằm hoàn toàn trên stack.

## Clone

`clone` tạo bản sao độc lập, kể cả dữ liệu trên heap:

```rust
fn main() {
  let first = String::from("hello");
  let second = first.clone(); // xin vùng nhớ mới và chép nội dung

  println!("first = {first}, second = {second}");
}
```

Thấy `clone` là biết có code đang chạy và có thể tốn kém; đây là dấu hiệu trực quan rằng chỗ đó không phải phép chép thông thường.

## Kiểu `Copy`

Với kiểu nằm hoàn toàn trên stack và kích thước biết trước, chép giá trị rất rẻ, nên không có lý do vô hiệu hoá biến cũ. Các kiểu như vậy cài đặt trait `Copy`: sau khi gán, biến cũ vẫn dùng được.

```rust
fn main() {
  let x = 5;
  let y = x;

  println!("x = {x}, y = {y}");
}
```

Ở đây không có `clone` mà `x` vẫn hợp lệ: giá trị được chép, không bị move.

## Những kiểu `Copy`

- Mọi kiểu số nguyên, ví dụ `u32`.
- `bool`.
- Mọi kiểu số thực, ví dụ `f64`.
- `char`.
- Tuple mà mọi phần tử đều `Copy`: `(i32, i32)` được, `(i32, String)` không.

## `Copy` không đi với `Drop`

Rust không cho gắn `Copy` cho kiểu đã cài đặt `Drop`, hoặc có thành phần cài đặt `Drop`. Nếu kiểu cần làm gì đặc biệt khi ra khỏi phạm vi thì không thể vừa `Copy` vừa `Drop`.

## Nguồn

- [The Rust Book](https://doc.rust-lang.org/book/ch04-01-what-is-ownership.html#variables-and-data-interacting-with-clone)
- [The Rust Book](https://doc.rust-lang.org/book/ch04-01-what-is-ownership.html#stack-only-data-copy)
