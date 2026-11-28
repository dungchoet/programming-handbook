# Biến và tính khả biến

Chương này giải quyết việc lưu trữ và thay đổi dữ liệu trong Rust: khi nào một giá trị được phép thay đổi, khi nào không, và trình biên dịch bảo vệ ta khỏi những thay đổi ngoài ý muốn như thế nào. Đây là nền tảng cho các chương sau về kiểu dữ liệu và quyền sở hữu.

Ba nội dung chính:

- **Biến và tính khả biến.** Biến trong Rust bất biến theo mặc định; muốn gán lại phải khai báo bằng `let mut`. Cách này giúp code dễ suy luận và an toàn khi chạy song song.
- **Shadowing.** Dùng lại `let` để tạo biến mới cùng tên, che biến cũ trong phạm vi hiện tại. Khác `mut` ở chỗ có thể đổi kiểu và vẫn giữ được tính bất biến sau khi biến đổi.
- **Hằng số.** Khai báo bằng `const`, luôn bất biến, bắt buộc có kiểu và có thể đặt ở phạm vi toàn cục. Hằng số phù hợp cho những giá trị cố định dùng chung trong chương trình.

Sau chương này, bạn sẽ biết chọn `let`, `let mut` hay `const` cho từng tình huống.
