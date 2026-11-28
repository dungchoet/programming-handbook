# Tính khả biến

Trong Rust, biến **bất biến** (immutable) theo mặc định. Đây là một trong những cách ngôn ngữ ép ta viết code an toàn và dễ suy luận hơn. Khi cần, ta vẫn có thể khai báo biến **khả biến** (mutable) bằng `mut`.

## Bất biến

Khi một biến bất biến đã gắn với một giá trị, ta không thể gán giá trị khác cho nó:

```rust
fn main() {
  let x = 5;
  x = 6; // error `E0384: cannot assign twice to immutable variable`
}
```

## Khả biến

Thêm `mut` trước tên biến để cho phép gán lại:

```rust
fn main() {
  let mut x = 5;
  x = 6;
  println!("The value of x is: {x}"); // 6
}
```
