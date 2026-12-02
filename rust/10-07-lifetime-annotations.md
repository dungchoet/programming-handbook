# Lifetime Annotations

Mọi tham chiếu trong Rust đều có lifetime: phạm vi mà tham chiếu còn hợp lệ. Phần lớn lifetime được suy ra tự động, giống như kiểu dữ liệu. Chỉ khi compiler không thể xác định quan hệ giữa các tham chiếu, ta mới phải viết **lifetime annotation** (chú thích vòng đời).

## Tham chiếu treo

Mục đích chính của lifetime là ngăn tham chiếu treo. Đoạn code sau không biên dịch:

```rust
fn main() {
  let r;

  {
    let x = 5;
    r = &x;
  }

  println!("r: {r}");
}
```

Lỗi E0597: `` `x` does not live long enough ``. Biến `x` bị drop khi khối trong kết thúc, trong khi `r` vẫn được dùng ở phạm vi ngoài. Nếu Rust cho phép, `r` sẽ trỏ tới vùng nhớ đã được giải phóng.

## Borrow checker

**Borrow checker** (bộ kiểm tra mượn) so sánh phạm vi của các biến để bảo đảm mọi tham chiếu đều hợp lệ. Với ví dụ trên, `r` có lifetime `'a` lớn hơn, còn `x` có lifetime `'b` nhỏ hơn; `r` trỏ tới `x` nên bị từ chối vì `'b` ngắn hơn `'a`.

Đảo ngược thứ tự khai báo để `x` sống lâu hơn `r` thì code hợp lệ.

## Lifetime trong chữ ký hàm

Xét hàm trả về lát cắt chuỗi dài hơn trong hai lát cắt:

```rust
fn longest(x: &str, y: &str) -> &str {
  if x.len() > y.len() { x } else { y }
}
```

Code không biên dịch, lỗi E0106: `missing lifetime specifier`. Compiler không biết tham chiếu trả về mượn từ `x` hay `y`, nên không thể kiểm tra tính hợp lệ.

Cú pháp chú thích lifetime bắt đầu bằng dấu nháy đơn, thường đặt tên `'a`, và nằm sau dấu `&`:

```rust
&i32        // tham chiếu thường
&'a i32     // tham chiếu có lifetime 'a
&'a mut i32 // tham chiếu khả biến có lifetime 'a
```

Khai báo tham số lifetime trong ngoặc nhọn giữa tên hàm và danh sách tham số:

```rust
fn longest<'a>(x: &'a str, y: &'a str) -> &'a str {
  if x.len() > y.len() { x } else { y }
}
```

Chữ ký nói rằng: với một lifetime `'a` nào đó, cả hai tham số và giá trị trả về đều sống ít nhất bằng `'a`. Thực tế, `'a` nhận lifetime nhỏ hơn trong hai lifetime của `x` và `y`, nên tham chiếu trả về chỉ hợp lệ trong khoảng giao nhau đó.

Chú thích lifetime không làm thay đổi thời gian sống thật của giá trị; nó chỉ mô tả quan hệ để borrow checker kiểm tra.

## Quan hệ giữa các tham số

Không phải tham số nào cũng cần chung lifetime. Nếu hàm luôn trả về `x`, chỉ `x` và kiểu trả về cần `'a`:

```rust
fn longest<'a>(x: &'a str, y: &str) -> &'a str {
  x
}
```

Nếu giá trị trả về không liên quan tới tham số nào, nó phải trỏ tới dữ liệu được tạo bên trong hàm. Trường hợp này sẽ thành tham chiếu treo vì dữ liệu bị drop khi hàm kết thúc:

```rust
fn longest<'a>(x: &str, y: &str) -> &'a str {
  let result = String::from("really long string");
  result.as_str()
}
```

Lỗi E0515: `cannot return value referencing local variable`. Cách sửa là trả về kiểu sở hữu dữ liệu, ví dụ `String`, thay vì tham chiếu.

## Nguồn

- [The Rust Book](https://doc.rust-lang.org/book/ch10-03-lifetime-syntax.html#validating-references-with-lifetimes)
- [The Rust Book](https://doc.rust-lang.org/book/ch10-03-lifetime-syntax.html#dangling-references)
- [The Rust Book](https://doc.rust-lang.org/book/ch10-03-lifetime-syntax.html#the-borrow-checker)
- [The Rust Book](https://doc.rust-lang.org/book/ch10-03-lifetime-syntax.html#generic-lifetimes-in-functions)
- [The Rust Book](https://doc.rust-lang.org/book/ch10-03-lifetime-syntax.html#lifetime-annotation-syntax)
- [The Rust Book](https://doc.rust-lang.org/book/ch10-03-lifetime-syntax.html#in-function-signatures)
- [The Rust Book](https://doc.rust-lang.org/book/ch10-03-lifetime-syntax.html#relationships)
