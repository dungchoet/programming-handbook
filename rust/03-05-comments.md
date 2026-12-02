# Comments

**Comment** (chú thích) là phần văn bản trong mã nguồn mà trình biên dịch bỏ qua nhưng người đọc mã có thể dùng để hiểu ý đồ. Chú thích không làm chương trình chậm đi vì chúng bị loại bỏ ngay từ lúc biên dịch.

## Chú thích một dòng

Trong Rust, chú thích bắt đầu bằng hai dấu gạch chéo `//` và kéo dài đến hết dòng:

```rust
fn main() {
  // hello, world
}
```

Mọi thứ sau `//` trên cùng dòng đều bị bỏ qua.

## Chú thích nhiều dòng

Rust không có cú pháp chú thích khối riêng. Muốn chú thích dài hơn một dòng, mỗi dòng phải bắt đầu bằng `//`:

```rust
fn main() {
  // So we're doing something complicated here, long enough that we need
  // multiple lines of comments to do it! Whew! Hopefully, this comment will
  // explain what's going on.
}
```

## Vị trí đặt chú thích

Chú thích có thể nằm cuối dòng chứa mã:

```rust
fn main() {
  let lucky_number = 7; // I'm feeling lucky today
}
```

Nhưng cách phổ biến hơn là đặt chú thích trên một dòng riêng, ngay trước đoạn mã được chú thích:

```rust
fn main() {
  // I'm feeling lucky today
  let lucky_number = 7;
}
```

## Doc comment

Rust còn có **doc comment** (chú thích tài liệu), bắt đầu bằng `///`, dùng để sinh tài liệu cho thư viện. Khác với `//`, doc comment được công cụ như `rustdoc` đọc và hiển thị. Nội dung này được bàn ở chương 14 của sách Rust.

## Nguồn

- [The Rust Book](https://doc.rust-lang.org/book/ch03-04-comments.html)
