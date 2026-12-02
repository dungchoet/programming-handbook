# Dangling References

**Dangling reference** (tham chiếu treo) là tham chiếu trỏ tới dữ liệu đã bị giải phóng. Ở ngôn ngữ dùng con trỏ, lỗi này rất dễ xảy ra; Rust chặn ngay lúc biên dịch.

## Vì sao compiler chặn

```rust
fn main() {
  let reference_to_nothing = dangle();
}

fn dangle() -> &String {
  let s = String::from("hello");

  &s
}
```

Compiler báo lỗi E0106: `missing lifetime specifier`. Thông điệp có câu quan trọng: hàm trả về một giá trị mượn, nhưng không có giá trị nào để mượn từ đó. Biến `s` được tạo trong `dangle`, nên khi hàm kết thúc, `s` bị giải phóng và tham chiếu trả về sẽ trỏ tới vùng nhớ không còn hợp lệ.

Lỗi nhắc tới **lifetime** (vòng đời), một tính năng sẽ học sau. Tạm thời chỉ cần hiểu: không thể trả về tham chiếu tới dữ liệu được tạo bên trong hàm.

## Trả về giá trị sở hữu

Cách sửa là trả về `String` để chuyển quyền sở hữu ra ngoài:

```rust
fn main() {
  let string = no_dangle();
}

fn no_dangle() -> String {
  let s = String::from("hello");

  s
}
```

Quyền sở hữu được move ra, không có gì bị giải phóng khi hàm kết thúc.

## Quy tắc của tham chiếu

Tổng kết chương mượn:

- Tại một thời điểm, hoặc có một tham chiếu khả biến, hoặc có bao nhiêu tham chiếu bất biến cũng được.
- Tham chiếu phải luôn hợp lệ.

## Nguồn

- [The Rust Book](https://doc.rust-lang.org/book/ch04-02-references-and-borrowing.html#dangling-references)
- [The Rust Book](https://doc.rust-lang.org/book/ch04-02-references-and-borrowing.html#the-rules-of-references)
