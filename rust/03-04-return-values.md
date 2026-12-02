# Giá trị trả về

Hàm có thể trả giá trị về nơi gọi. Giá trị trả về không có tên, nhưng phải khai báo kiểu sau mũi tên `->`. Trong Rust, giá trị trả về **chính là giá trị của biểu thức cuối cùng** trong thân hàm.

```rust
fn five() -> i32 {
  5
}

fn main() {
  let x = five();

  println!("The value of x is: {x}"); // 5
}
```

Hàm `five` không có lời gọi hàm, macro hay `let` nào — chỉ một số `5` đứng một mình. Đó vẫn là hàm hợp lệ: `5` là biểu thức cuối nên là giá trị trả về, khớp với `-> i32`.

Ví dụ khác, dùng tham số:

```rust
fn main() {
  let x = plus_one(5);

  println!("The value of x is: {x}"); // 6
}

fn plus_one(x: i32) -> i32 {
  x + 1
}
```

## Dấu chấm phẩy thừa

Thêm `;` sau `x + 1` sẽ biến biểu thức thành câu lệnh:

```rust
fn plus_one(x: i32) -> i32 {
  x + 1; // error[E0308]: mismatched types
}
```

Lỗi `mismatched types`: hàm khai báo trả `i32`, nhưng thân hàm không còn biểu thức cuối nên ngầm trả `()` — kiểu unit. Compiler còn gợi ý `help: remove this semicolon to return this value`.

## Lệnh `return`

Có thể thoát sớm bằng `return` kèm giá trị:

```rust
fn max(a: i32, b: i32) -> i32 {
  if a > b {
    return a;
  }

  b
}
```

Phần lớn hàm trả về biểu thức cuối một cách ngầm định; `return` dành cho trường hợp cần thoát giữa chừng, ví dụ trong một nhánh `if`.

## Nguồn

- [The Rust Book](https://doc.rust-lang.org/book/ch03-03-how-functions-work.html#functions-with-return-values)
