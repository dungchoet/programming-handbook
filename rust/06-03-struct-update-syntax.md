# Struct Update Syntax

Thường cần tạo instance mới giống instance cũ ở phần lớn field, chỉ đổi vài field. **Struct update syntax** (cú pháp cập nhật struct) làm việc này gọn hơn:

```rust
fn main() {
  let user1 = User {
    email: String::from("someone@example.com"),
    username: String::from("someusername123"),
    active: true,
    sign_in_count: 1,
  };

  let user2 = User {
    email: String::from("another@example.com"),
    ..user1
  };
}
```

`..user1` cho biết các field không được ghi rõ sẽ lấy giá trị từ `user1`. Phần này phải đứng cuối, nhưng có thể ghi bao nhiêu field tùy ý và theo thứ tự bất kỳ.

## Cẩn thận với move

Struct update syntax dùng `=` giống phép gán, vì nó **move** dữ liệu chứ không sao chép. Trong ví dụ trên, field `username` kiểu `String` được move từ `user1` sang `user2`, nên sau đó không dùng được `user1` nữa.

```rust
println!("{}", user1.email); // vẫn được: email không bị move
println!("{}", user1.username); // lỗi: username đã bị move
```

Nếu `user2` nhận `String` mới cho cả `email` và `username`, thì `user1` vẫn hợp lệ: chỉ các field kiểu `Copy` như `active` và `sign_in_count` được chép sang. Xem lại [Move](05-00-ownership.md#move) và [Copy](05-00-ownership.md#copy).

## Nguồn

- [The Rust Book](https://doc.rust-lang.org/book/ch05-01-defining-structs.html#creating-instances-with-struct-update-syntax)
