# Mutability

Trong Rust, biến **immutable** (bất biến) theo mặc định. Đây là một trong những cách ngôn ngữ ép ta viết code an toàn và dễ suy luận hơn. Khi cần, ta vẫn có thể khai báo biến **mutable** (khả biến) bằng `mut`.

## Immutable

Khi một biến immutable đã gắn với một giá trị, ta không thể gán giá trị khác cho nó:

```rust
fn main() {
  let x = 5;
  x = 6; // error `E0384: cannot assign twice to immutable variable`
  println!("The value of x is: {x}");
}
```

## Mutable

Thêm `mut` trước tên biến để cho phép gán lại giá trị khác cùng kiểu:

```rust
fn main() {
  let mut x = 5;
  x = 6;
  println!("The value of x is: {x}"); // 6
}
```

## Nguồn

- [The Rust Book](https://doc.rust-lang.org/book/ch03-01-variables-and-mutability.html)
