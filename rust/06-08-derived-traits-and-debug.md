# Derived Traits and Debug

Khi gỡ lỗi, thường muốn in toàn bộ field của một instance. Thử dùng `println!` với `{}`:

```rust
println!("rect1 is {rect1}");
```

Sẽ lỗi:

```text
error[E0277]: `Rectangle` doesn't implement `std::fmt::Display`
```

`{}` yêu cầu định dạng **Display**, tức đầu ra dành cho người dùng cuối. Các kiểu nguyên thủy có sẵn `Display` vì chỉ có một cách hợp lý để hiển thị số `1`. Với struct, có nhiều khả năng hiển thị (có dấu phẩy không, có in ngoặc nhọn không, có in mọi field không), nên Rust không tự đoán.

## Dùng Debug

`{:?}` yêu cầu định dạng **Debug**, dành cho lập trình viên:

```rust
println!("rect1 is {rect1:?}");
```

Vẫn lỗi, lần này là `Rectangle` chưa cài đặt `Debug`. Rust có sẵn khả năng sinh cài đặt này, nhưng phải bật tường minh bằng **derive** (dẫn xuất) — thêm attribute `#[derive(Debug)]` ngay trước định nghĩa struct:

```rust
#[derive(Debug)]
struct Rectangle {
  width: u32,
  height: u32,
}

fn main() {
  let rect1 = Rectangle {
    width: 30,
    height: 50,
  };

  println!("rect1 is {rect1:?}");
}
```

Kết quả:

```text
rect1 is Rectangle { width: 30, height: 50 }
```

Với struct lớn, dùng `{:#?}` để in nhiều dòng dễ đọc hơn:

```text
rect1 is Rectangle {
    width: 30,
    height: 50,
}
```

## Macro dbg!

`dbg!` lấy quyền sở hữu biểu thức (khác `println!` chỉ lấy tham chiếu), in tên file, số dòng và giá trị ra **stderr** (luồng lỗi chuẩn), rồi trả lại quyền sở hữu giá trị:

```rust
fn main() {
  let scale = 2;
  let rect1 = Rectangle {
    width: dbg!(30 * scale),
    height: 50,
  };

  dbg!(&rect1);
}
```

Kết quả:

```text
[src/main.rs:10:16] 30 * scale = 60
[src/main.rs:14:5] &rect1 = Rectangle {
    width: 60,
    height: 50,
}
```

Vì `dbg!` trả lại quyền sở hữu, `width` nhận đúng `60`. Lời gọi thứ hai dùng `&rect1` để không move `rect1`.

`#[derive(Debug)]` chỉ là một trong nhiều trait có thể derive; danh sách đầy đủ ở Phụ lục C của The Rust Book. Chương 10 sẽ trình bày cách tự cài đặt trait và tự định nghĩa trait.

## Nguồn

- [The Rust Book](https://doc.rust-lang.org/book/ch05-02-example-structs.html#adding-functionality-with-derived-traits)
