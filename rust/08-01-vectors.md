# Vectors

**Vector** (`Vec<T>`) lưu nhiều giá trị **cùng kiểu** nằm liền nhau trong bộ nhớ. Đây là collection phù hợp khi cần danh sách phần tử, ví dụ các dòng trong file hoặc giá tiền trong giỏ hàng.

## Tạo vector

Cách tạo vector rỗng:

```rust
let v: Vec<i32> = Vec::new();
```

Khi chưa đưa giá trị nào vào, compiler không biết kiểu phần tử, nên phải chú thích `Vec<i32>`.

Thường hơn, tạo vector kèm giá trị bằng macro `vec!`; compiler tự suy ra kiểu:

```rust
let v = vec![1, 2, 3]; // Vec<i32>
```

## Thêm phần tử

Muốn sửa vector, khai báo biến bằng `mut` rồi dùng method `push`:

```rust
let mut v = Vec::new();

v.push(5);
v.push(6);
v.push(7);
v.push(8);
```

Các giá trị đều là `i32`, nên compiler suy ra `v` có kiểu `Vec<i32>` mà không cần chú thích. Vector chỉ chứa một kiểu; muốn chứa nhiều kiểu, xem [Vectors of Multiple Types](08-04-vectors-of-multiple-types.md).

## Vector bị drop khi ra khỏi phạm vi

Giống mọi struct, vector bị giải phóng khi ra khỏi phạm vi, và mọi phần tử bên trong cũng bị drop theo:

```rust
fn main() {
  {
    let v = vec![1, 2, 3, 4];
    // dùng v
  } // v ra khỏi phạm vi và bị giải phóng tại đây
}
```

Borrow checker bảo đảm mọi tham chiếu tới phần tử của vector chỉ được dùng khi vector còn hợp lệ.

## Nguồn

- [The Rust Book](https://doc.rust-lang.org/book/ch08-01-vectors.html#storing-lists-of-values-with-vectors)
