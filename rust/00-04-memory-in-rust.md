# Sơ lược quản lý bộ nhớ trong Rust

[Chương trước](00-03-heap.md) đã chỉ ra hai cách quản lý bộ nhớ quen thuộc: tự giải phóng như C - toàn quyền kiểm soát nhưng rất dễ sai, hoặc nhờ garbage collector dọn dẹp - an toàn hơn nhưng tốn thêm tài nguyên lúc chạy.

Để hiểu cách tiếp cận của Rust, ta cần phân biệt hai khái niệm thời điểm. **Compile time** (thời điểm biên dịch) là lúc **compiler** (trình biên dịch) đọc mã nguồn và tạo ra chương trình. **Runtime** (thời điểm chạy) là khi chương trình đó thực sự hoạt động trên máy người dùng.

Rust chọn hướng đi _quản lý bộ nhớ ở compile time_. Compiler sẽ tính toán và "chèn" sẵn các lệnh giải phóng bộ nhớ vào đúng chỗ. Mọi lỗi bị phát hiện ở compile time đều bị chặn đứng.

## Giới thiệu cách tiếp cận của Rust

Hãy xem cách thực hiện công việc tương tự như ví dụ C ở bài trước, nhưng viết bằng Rust. Bạn chưa cần hiểu hết cú pháp, chỉ cần chú ý vào các ghi chú giải thích:

```rust
fn main() {
  let greeting = String::from("hello");
  // Rust tự tính kích thước, cấp phát trên heap và chép "hello" vào đó.
  // `String` lưu sẵn độ dài nên không cần byte '\0' ở cuối.
  // Không có giá trị NULL phải kiểm tra:
  // nếu cấp phát thất bại, mặc định chương trình abort (dừng ngay).

  println!("{greeting}");
} // greeting ra khỏi phạm vi, vùng nhớ được giải phóng tự động
```

Việc chuyển giao quyền quản lý bộ nhớ cho compiler mang lại 4 lợi ích:

- Không phải tự gọi free: Bộ nhớ tự động được dọn dẹp ngay khi biến ra khỏi phạm vi.
- Không cần Garbage Collector: Không tốn tài nguyên chạy ngầm, chương trình vẫn chạy nhanh và mượt.
- An toàn tuyệt đối từ lúc viết code: Các lỗi kinh điển như dangling pointer hay double free bị chặn đứng ngay tại compile time.
- Kiểm soát truy cập chặt chẽ: Việc đọc/ghi vượt quá kích thước bị phát hiện ngay lập tức, thay vì âm thầm ghi đè sang vùng nhớ khác.

Để đổi lấy sự an toàn đó, Rust đưa ra các quy tắc quản lý bộ nhớ nghiêm ngặt. Thời gian đầu, bạn sẽ gặp khá nhiều lỗi biên dịch. Tuy nhiên, hãy nhớ rằng: sửa lỗi lúc viết code luôn dễ dàng và ít tốn kém hơn nhiều so với việc săn tìm lỗi khi chương trình đã chạy trên máy của người dùng.

## Giới hạn

Rust quản lý bộ nhớ rất tốt nhưng vẫn có điểm yếu:

- Những đảm bảo trên đúng với code Rust tiêu chuẩn. Nếu bạn dùng khối `unsafe` (khối mã không được kiểm tra an toàn) để can thiệp sâu ở mức hệ thống, bạn phải tự chịu trách nhiệm về bộ nhớ.
- Rust ngăn chặn hầu hết lỗi, nhưng không thể ngăn 100% trường hợp nếu lập trình viên cố tình viết code để giữ dữ liệu sống mãi.

Các quy tắc cụ thể được trình bày ở chương [Ownership](04-00-ownership.md), sau khi đã nắm cú pháp cơ bản.
