# Field Init Shorthand

Khi tên tham số trùng đúng tên field, không cần viết lặp `field: field`. Chỉ ghi tên một lần, Rust tự hiểu lấy giá trị từ biến cùng tên. Cách viết này gọi là **field init shorthand** (viết tắt khởi tạo trường).

```rust
fn build_user(email: String, username: String) -> User {
  User {
    active: true,
    username,
    email,
    sign_in_count: 1,
  }
}
```

Đoạn `username,` tương đương `username: username,`, và `email,` tương đương `email: email,`. Hành vi của hàm không đổi, chỉ bớt phần lặp.

Shorthand chỉ dùng được khi tên biến và tên field giống hệt nhau. Nếu khác tên, vẫn phải viết đầy đủ `field: value`.

## Nguồn

- [The Rust Book](https://doc.rust-lang.org/book/ch05-01-defining-structs.html#using-the-field-init-shorthand)
