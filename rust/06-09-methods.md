# Methods

**Method** (phương thức) giống hàm: khai báo bằng `fn`, có tham số và giá trị trả về, chứa code chạy khi được gọi. Khác hàm ở hai điểm:

- Được định nghĩa bên trong ngữ cảnh của struct hoặc enum.
- Tham số đầu tiên luôn là `self`, đại diện cho instance mà method được gọi trên.

## Cú pháp method

Đặt hàm vào khối **impl** (implementation — khối triển khai) của kiểu:

```rust
#[derive(Debug)]
struct Rectangle {
  width: u32,
  height: u32,
}

impl Rectangle {
  fn area(&self) -> u32 {
    self.width * self.height
  }
}

fn main() {
  let rect1 = Rectangle {
    width: 30,
    height: 50,
  };

  println!(
    "The area of the rectangle is {} square pixels.",
    rect1.area()
  );
}
```

Mọi thứ trong khối `impl Rectangle` được gắn với kiểu `Rectangle`. Gọi method bằng **method syntax** (cú pháp phương thức): instance, dấu chấm, tên method, ngoặc đơn.

`&self` là viết tắt của `self: &Self`. Trong khối `impl`, `Self` là bí danh cho chính kiểu đang được triển khai. Method bắt buộc có tham số đầu tên `self` kiểu `Self`, nên Rust cho viết gọn chỉ còn `self`.

## Ba cách nhận self

- `&self`: mượn instance bất biến, chỉ đọc — dùng ở ví dụ trên.
- `&mut self`: mượn instance khả biến, có thể sửa dữ liệu.
- `self`: lấy quyền sở hữu instance; hiếm dùng, thường khi method biến đổi `self` thành thứ khác và muốn nơi gọi không dùng lại instance cũ.

## Method trùng tên field và getter

Có thể đặt method trùng tên field:

```rust
impl Rectangle {
  fn width(&self) -> bool {
    self.width > 0
  }
}
```

`rect1.width()` gọi method; `rect1.width` truy cập field. Dấu ngoặc đơn quyết định ý nghĩa.

Method kiểu này thường được gọi là **getter** (phương thức truy xuất): chỉ trả về giá trị field. Rust không tự sinh getter. Getter hữu ích khi muốn field là riêng tư nhưng vẫn cho đọc qua method công khai; chương 7 sẽ nói về kiểm soát truy cập.

## Không có toán tử ->

Trong C và C++, gọi method trên object trực tiếp dùng `.`, còn trên con trỏ dùng `->` để giải tham chiếu trước. Rust không có `->`. Thay vào đó, Rust tự động thêm `&`, `&mut` hoặc `*` sao cho khớp chữ ký method — gọi là **automatic referencing and dereferencing** (tự động tham chiếu và giải tham chiếu):

```rust
p1.distance(&p2);
(&p1).distance(&p2); // tương đương
```

Cơ chế này hoạt động vì method có **receiver** (đối tượng nhận) rõ ràng: kiểu của `self`. Từ receiver và tên method, Rust biết method đang đọc (`&self`), sửa (`&mut self`) hay tiêu thụ (`self`).

## Method có nhiều tham số

Tham số sau `self` hoạt động như tham số hàm thường:

```rust
impl Rectangle {
  fn area(&self) -> u32 {
    self.width * self.height
  }

  fn can_hold(&self, other: &Rectangle) -> bool {
    self.width > other.width && self.height > other.height
  }
}

fn main() {
  let rect1 = Rectangle { width: 30, height: 50 };
  let rect2 = Rectangle { width: 10, height: 40 };
  let rect3 = Rectangle { width: 60, height: 45 };

  println!("Can rect1 hold rect2? {}", rect1.can_hold(&rect2));
  println!("Can rect1 hold rect3? {}", rect1.can_hold(&rect3));
}
```

`can_hold` nhận `&Rectangle` vì chỉ cần đọc `other`, và để `main` giữ quyền sở hữu `rect2`, `rect3`.

## Nguồn

- [The Rust Book](https://doc.rust-lang.org/book/ch05-03-method-syntax.html#methods)
