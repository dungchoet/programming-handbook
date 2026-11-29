# Rust quản lý bộ nhớ thế nào

[Bài trước](00-02-stack-and-heap.md) cho thấy hai hướng quen thuộc: tự giải phóng như C, hoặc giao cho garbage collector. Hướng đầu cho toàn quyền kiểm soát nhưng dễ sai. Hướng sau an toàn hơn nhưng tốn thêm tài nguyên lúc chạy.

**Lúc biên dịch** (compile time) là khi trình biên dịch đọc mã nguồn và tạo ra chương trình. **Lúc chạy** (runtime) là khi chương trình đó được thực thi. Lỗi bị phát hiện lúc biên dịch thì chưa kịp đến tay người dùng.

Rust đi hướng khác: trình biên dịch xác định **ngay lúc biên dịch** vị trí mà mỗi vùng nhớ được giải phóng. Bộ quy tắc làm nên điều đó gọi là **ownership** (quyền sở hữu): mỗi giá trị có một nơi chịu trách nhiệm, khi nơi đó hết tồn tại thì giá trị được dọn dẹp.

## Một ví dụ

Cùng công việc như ví dụ C ở bài trước, viết bằng Rust. Bạn chưa cần hiểu hết cú pháp, chỉ cần chú ý các ghi chú:

```rust
fn main() {
  let greeting = String::from("hello");
  // Rust tự tính kích thước, cấp phát trên heap và chép "hello" vào đó.
  // `String` lưu sẵn độ dài nên không cần byte '\0' ở cuối.
  // Không có giá trị NULL phải kiểm tra:
  // nếu cấp phát thất bại, mặc định chương trình dừng ngay (abort).

  println!("{greeting}");
} // greeting ra khỏi phạm vi, vùng nhớ được giải phóng tự động
```

## Bạn được gì

- Không phải tự gọi `free`.
- Không cần garbage collector.
- Dùng sau khi đã giải phóng và giải phóng hai lần bị chặn ngay lúc biên dịch.
- Truy cập vượt quá kích thước mảng hay chuỗi bị phát hiện, muộn nhất là lúc chạy, thay vì âm thầm đọc ghi sang vùng nhớ khác.

## Cái giá

Code phải tuân theo quy tắc thì mới biên dịch được. Thời gian đầu bạn sẽ gặp nhiều lỗi biên dịch liên quan đến việc này.

## Giới hạn

- Các đảm bảo trên áp dụng cho code Rust thông thường. Khối `unsafe` cho phép thao tác cấp thấp, và khi đó bạn tự chịu trách nhiệm.
- Rust không ngăn được mọi trường hợp rò rỉ bộ nhớ.

Các quy tắc cụ thể và cách viết code theo chúng nằm ở chương [Ownership](04-00-ownership.md), nên đọc sau khi đã nắm cú pháp cơ bản.
