# Unit-Like Structs

Có thể định nghĩa struct không có field nào. Loại này gọi là **unit-like struct** (cấu trúc kiểu đơn vị) vì hành vi giống kiểu unit `()`:

```rust
struct AlwaysEqual;

fn main() {
  let subject = AlwaysEqual;
}
```

Khai báo chỉ cần từ khóa `struct`, tên kiểu và dấu chấm phẩy — không ngoặc nhọn, không ngoặc đơn. Tạo instance cũng chỉ cần ghi tên kiểu.

Unit-like struct hữu ích khi cần cài đặt một **trait** cho kiểu nào đó mà bản thân kiểu không cần lưu dữ liệu. Ví dụ, có thể định nghĩa mọi instance của `AlwaysEqual` luôn bằng mọi instance của kiểu khác để phục vụ kiểm thử. Chương 10 sẽ trình bày cách định nghĩa và cài đặt trait.

## Nguồn

- [The Rust Book](https://doc.rust-lang.org/book/ch05-01-defining-structs.html#defining-unit-like-structs)
