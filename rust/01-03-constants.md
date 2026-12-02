# Hằng số

Hằng số cũng là giá trị gắn với tên và không đổi, nhưng khác biến bất biến ở vài điểm:

- Khai báo bằng `const` và **bắt buộc chú thích kiểu**.
- Không dùng được `mut` - hằng số luôn bất biến.
- Có thể khai báo ở mọi phạm vi, kể cả phạm vi toàn cục.
- Chỉ gán được bằng **biểu thức hằng**, không phải giá trị chỉ tính được lúc chạy.
- Quy ước đặt tên: chữ in hoa, nối bằng dấu gạch dưới.

```rust
const THREE_HOURS_IN_SECONDS: u32 = 60 * 60 * 3;
```

Hằng số có hiệu lực trong suốt thời gian chạy chương trình, trong phạm vi khai báo. Đặt tên cho các giá trị hard-code giúp người bảo trì hiểu ý nghĩa và chỉ cần sửa ở một chỗ khi giá trị thay đổi.

## Nguồn

- [The Rust Book](https://doc.rust-lang.org/book/ch03-01-variables-and-mutability.html#constants)
