# Giới thiệu

Rust quản lý bộ nhớ mà không cần garbage collector, cũng không bắt bạn tự giải phóng. Để hiểu vì sao làm được như vậy, bạn cần nắm vài khái niệm nền về bộ nhớ.

Sổ tay dành cho người đã biết lập trình cơ bản (biến, hàm, vòng lặp). Bạn không cần biết trước C.

Chương này trả lời ba câu hỏi:

1. Chương trình tìm đến dữ liệu bằng cách nào?
2. Dữ liệu nằm ở đâu và sống đến khi nào?
3. Ai chịu trách nhiệm dọn dẹp?

Đọc theo thứ tự:

- [Pointers](00-01-pointers.md): con trỏ, địa chỉ và giải tham chiếu, minh hoạ bằng C.
- [Stack và heap](00-02-stack-and-heap.md): hai cách tổ chức bộ nhớ và những rủi ro khi quản lý thủ công.
- [Rust quản lý bộ nhớ thế nào](00-03-memory-in-rust.md): nguyên lý giúp Rust tránh các lỗi đó.

Nếu đã quen với con trỏ, stack và heap từ ngôn ngữ khác, bạn có thể chuyển thẳng đến bài cuối. Chi tiết về ownership nằm ở [chương 4](04-00-ownership.md).

Ví dụ C chạy được trên [OneCompiler](https://onecompiler.com/c), ví dụ Rust trên [Rust Playground](https://play.rust-lang.org). Bạn chưa cần cài đặt gì.
