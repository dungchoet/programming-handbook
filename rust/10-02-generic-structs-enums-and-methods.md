# Generic Structs, Enums, and Methods

Generic không chỉ dùng cho hàm mà còn dùng cho struct, enum và method.

## Struct

Khai báo tham số kiểu ngay sau tên struct, rồi dùng nó ở các trường:

```rust
struct Point<T> {
  x: T,
  y: T,
}

fn main() {
  let integer = Point { x: 5, y: 10 };
  let float = Point { x: 1.0, y: 4.0 };
}
```

Vì cả `x` và `y` dùng chung một `T`, chúng bắt buộc cùng kiểu. Đoạn sau không biên dịch:

```rust
struct Point<T> {
  x: T,
  y: T,
}

fn main() {
  let wont_work = Point { x: 5, y: 4.0 };
}
```

Lỗi E0308: `expected integer, found floating-point number`. Khi `x` nhận `5`, compiler suy ra `T` là kiểu số nguyên; `y` nhận `4.0` là số thực nên không khớp.

Muốn hai trường khác kiểu, dùng hai tham số kiểu:

```rust
struct Point<T, U> {
  x: T,
  y: U,
}

fn main() {
  let both_integer = Point { x: 5, y: 10 };
  let both_float = Point { x: 1.0, y: 4.0 };
  let integer_and_float = Point { x: 5, y: 4.0 };
}
```

Có thể dùng bao nhiêu tham số kiểu tùy ý, nhưng nhiều quá sẽ khó đọc; khi đó nên tách code thành phần nhỏ hơn.

## Enum

Enum cũng nhận tham số kiểu. `Option<T>` và `Result<T, E>` của thư viện chuẩn là ví dụ:

```rust
enum Option<T> {
  Some(T),
  None,
}

enum Result<T, E> {
  Ok(T),
  Err(E),
}
```

`Option<T>` biểu diễn một giá trị có thể có hoặc không. `Result<T, E>` biểu diễn thao tác có thể thành công với `T` hoặc thất bại với `E`.

## Method

Có thể cài method cho struct generic. Phải khai báo lại `T` sau `impl` để compiler biết đó là kiểu generic:

```rust
struct Point<T> {
  x: T,
  y: T,
}

impl<T> Point<T> {
  fn x(&self) -> &T {
    &self.x
  }
}

fn main() {
  let p = Point { x: 5, y: 10 };

  println!("p.x = {}", p.x());
}
```

Cũng có thể cài method chỉ cho một kiểu cụ thể. Ví dụ, chỉ `Point<f32>` có method `distance_from_origin`:

```rust
impl Point<f32> {
  fn distance_from_origin(&self) -> f32 {
    (self.x.powi(2) + self.y.powi(2)).sqrt()
  }
}
```

Các `Point<T>` khác không có method này.

Tham số kiểu của struct và của method có thể khác nhau. Ví dụ, `mixup` lấy `x` từ `self` và `y` từ một `Point` khác:

```rust
struct Point<X1, Y1> {
  x: X1,
  y: Y1,
}

impl<X1, Y1> Point<X1, Y1> {
  fn mixup<X2, Y2>(self, other: Point<X2, Y2>) -> Point<X1, Y2> {
    Point {
      x: self.x,
      y: other.y,
    }
  }
}
```

`X1`, `Y1` khai báo sau `impl` vì thuộc về struct; `X2`, `Y2` khai báo sau `fn mixup` vì chỉ method dùng.

## Không tốn chi phí runtime

Generic không làm chương trình chậm hơn. Rust thực hiện **monomorphization** (đơn hình hóa) lúc biên dịch: với mỗi kiểu cụ thể được dùng, compiler sinh ra một phiên bản code riêng.

Ví dụ, `Some(5)` và `Some(5.0)` khiến compiler sinh hai enum tương đương `Option_i32` và `Option_f64`:

```rust
enum Option_i32 {
  Some(i32),
  None,
}

enum Option_f64 {
  Some(f64),
  None,
}

fn main() {
  let integer = Option_i32::Some(5);
  let float = Option_f64::Some(5.0);
}
```

Khi chạy, code generic hành xử y như code viết tay cho từng kiểu, nên không có chi phí runtime.

## Nguồn

- [The Rust Book](https://doc.rust-lang.org/book/ch10-01-syntax.html#in-struct-definitions)
- [The Rust Book](https://doc.rust-lang.org/book/ch10-01-syntax.html#in-enum-definitions)
- [The Rust Book](https://doc.rust-lang.org/book/ch10-01-syntax.html#in-method-definitions)
- [The Rust Book](https://doc.rust-lang.org/book/ch10-01-syntax.html#performance-of-code-using-generics)
