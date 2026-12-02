# Tuple

Tuple gom nhiều giá trị, **có thể khác kiểu**, vào một kiểu hợp nhất. Độ dài cố định: khai báo xong không thêm hay bớt phần tử.

```rust
fn main() {
  let tup: (i32, f64, u8) = (500, 6.4, 1);
}
```

Biến `tup` gắn với cả tuple vì tuple được coi là một phần tử hợp nhất.

## Destructuring

Dùng pattern với `let` để tách tuple thành các biến riêng:

```rust
fn main() {
  let tup = (500, 6.4, 1);
  let (x, y, z) = tup;

  println!("The value of y is: {y}"); // 6.4
}
```

## Truy cập theo chỉ số

Hoặc truy cập trực tiếp bằng dấu chấm và chỉ số, bắt đầu từ 0:

```rust
fn main() {
  let x: (i32, f64, u8) = (500, 6.4, 1);

  let five_hundred = x.0;
  let six_point_four = x.1;
  let one = x.2;
}
```

Chỉ số vượt quá độ dài là **lỗi biên dịch**, ví dụ `x.3` với tuple ba phần tử.

Tuple một phần tử cần dấu phẩy cuối: `(1,)`. Viết `(1)` chỉ là số `1` nằm trong ngoặc.

## Kiểu unit

Tuple rỗng có tên riêng là **unit**, viết là `()`. Nó biểu diễn giá trị rỗng hoặc kiểu trả về rỗng: biểu thức không trả về giá trị nào sẽ ngầm trả `()`.

## Nguồn

- [The Rust Book](https://doc.rust-lang.org/book/ch03-02-data-types.html#the-tuple-type)
