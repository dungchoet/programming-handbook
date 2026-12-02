# Associated Functions

Mọi hàm định nghĩa trong khối `impl` đều gọi là **associated function** (hàm liên kết) vì gắn với kiểu đứng sau `impl`. Hàm không có `self` làm tham số đầu không phải method, vì không cần instance để chạy.

`String::from` đã gặp ở chương 5 là một associated function như vậy.

## Hàm khởi tạo

Associated function không phải method thường dùng làm **constructor** (hàm khởi tạo) trả về instance mới. Tên `new` là quy ước phổ biến nhưng không bắt buộc và không có gì đặc biệt trong ngôn ngữ.

```rust
impl Rectangle {
  fn square(size: u32) -> Self {
    Self {
      width: size,
      height: size,
    }
  }
}

fn main() {
  let sq = Rectangle::square(3);
}
```

`Self` trong kiểu trả về và trong thân hàm là bí danh cho `Rectangle`. Gọi associated function bằng cú pháp `::` với tên kiểu: `Rectangle::square(3)`. Cú pháp này còn dùng cho namespace do module tạo ra (chương 7).

## Nhiều khối impl

Một struct được phép có nhiều khối `impl`:

```rust
impl Rectangle {
  fn area(&self) -> u32 {
    self.width * self.height
  }
}

impl Rectangle {
  fn can_hold(&self, other: &Rectangle) -> bool {
    self.width > other.width && self.height > other.height
  }
}
```

Tách ra như vậy hợp lệ nhưng thường không cần thiết. Chương 10 sẽ gặp trường hợp nhiều khối `impl` thực sự hữu ích khi bàn về generic và trait.

## Nguồn

- [The Rust Book](https://doc.rust-lang.org/book/ch05-03-method-syntax.html#associated-functions)
