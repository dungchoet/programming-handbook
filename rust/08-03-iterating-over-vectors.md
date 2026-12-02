# Iterating Over Vectors

Để xử lý từng phần tử, duyệt vector bằng vòng lặp `for` thay vì truy cập theo chỉ số.

Duyệt bằng tham chiếu bất biến:

```rust
fn main() {
  let v = vec![100, 32, 57];
  for i in &v {
    println!("{i}");
  }
}
```

Duyệt bằng tham chiếu khả biến để sửa từng phần tử:

```rust
fn main() {
  let mut v = vec![100, 32, 57];
  for i in &mut v {
    *i += 50;
  }
}
```

`i` là `&mut i32`, nên phải **dereference** (giải tham chiếu) bằng `*` để lấy giá trị bên trong trước khi dùng `+=`.

Duyệt an toàn nhờ quy tắc của borrow checker. Không thể thêm hoặc xóa phần tử trong thân vòng lặp: vòng lặp đang giữ tham chiếu tới vector, nên việc sửa cấu trúc vector sẽ bị compiler từ chối.

## Nguồn

- [The Rust Book](https://doc.rust-lang.org/book/ch08-01-vectors.html#iterating-over-the-values-in-a-vector)
