# Tuple Structs

**Tuple struct** (cấu trúc tuple) có tên kiểu như struct thường nhưng field không có tên, chỉ có kiểu:

```rust
struct Color(i32, i32, i32);
struct Point(i32, i32, i32);

fn main() {
  let black = Color(0, 0, 0);
  let origin = Point(0, 0, 0);
}
```

Tuple struct hữu ích khi muốn đặt tên cho cả tuple và biến nó thành một kiểu khác với các tuple khác, trong khi đặt tên từng field sẽ dài dòng hoặc thừa.

## Mỗi tuple struct là một kiểu riêng

`black` và `origin` khác kiểu vì thuộc hai tuple struct khác nhau, dù cả hai đều chứa ba `i32`. Một hàm nhận tham số `Color` không nhận được `Point`.

## Truy cập và destructuring

Truy cập phần tử bằng dấu chấm và chỉ số, như tuple: `origin.0`.

Có thể destructure như tuple, nhưng phải ghi tên tuple struct:

```rust
let Point(x, y, z) = origin;
```

Khác với tuple thường, không thể viết `let (x, y, z) = origin;` — compiler cần biết đây là `Point`.

## Nguồn

- [The Rust Book](https://doc.rust-lang.org/book/ch05-01-defining-structs.html#creating-different-types-with-tuple-structs)
