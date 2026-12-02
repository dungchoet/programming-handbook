# Example: Rectangle

Ví dụ kinh điển để thấy lợi ích của struct: tính diện tích hình chữ nhật, bắt đầu từ các biến rời rồi refactor dần.

## Biến rời

```rust
fn main() {
  let width1 = 30;
  let height1 = 50;

  println!(
    "The area of the rectangle is {} square pixels.",
    area(width1, height1)
  );
}

fn area(width: u32, height: u32) -> u32 {
  width * height
}
```

Code chạy đúng, nhưng chữ ký `area(width: u32, height: u32)` không cho biết hai tham số có liên quan với nhau. Không có gì ngăn truyền nhầm thứ tự.

## Refactor bằng tuple

```rust
fn main() {
  let rect1 = (30, 50);

  println!(
    "The area of the rectangle is {} square pixels.",
    area(rect1)
  );
}

fn area(dimensions: (u32, u32)) -> u32 {
  dimensions.0 * dimensions.1
}
```

Cách này gom hai giá trị thành một tham số, nhưng tuple không có tên field. Phải nhớ chỉ số `0` là chiều rộng, `1` là chiều cao — dễ nhầm và khó đọc.

## Refactor bằng struct

```rust
struct Rectangle {
  width: u32,
  height: u32,
}

fn main() {
  let rect1 = Rectangle {
    width: 30,
    height: 50,
  };

  println!(
    "The area of the rectangle is {} square pixels.",
    area(&rect1)
  );
}

fn area(rectangle: &Rectangle) -> u32 {
  rectangle.width * rectangle.height
}
```

Cách này vừa có tên cho cả nhóm (`Rectangle`), vừa có tên cho từng phần (`width`, `height`). Chữ ký hàm giờ nói rõ: tính diện tích của một `Rectangle` dựa trên hai field của nó.

Hàm nhận `&Rectangle` (mượn thay vì lấy quyền sở hữu) để `main` vẫn dùng được `rect1` sau lời gọi. Truy cập field của struct được mượn không move giá trị field.

Bước tiếp theo là biến `area` thành method của `Rectangle`: xem [Methods](06-09-methods.md).

## Nguồn

- [The Rust Book](https://doc.rust-lang.org/book/ch05-02-example-structs.html#an-example-program-using-structs)
