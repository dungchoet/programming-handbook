# Error Handling

**Error handling** (xử lý lỗi) là việc xử lý các tình huống sai trong chương trình. Chương trình nào rồi cũng gặp lỗi. Rust không có **exception** (ngoại lệ) như nhiều ngôn ngữ khác; thay vào đó, compiler buộc ta nhận diện khả năng lỗi và xử lý trước khi code chạy được. Cách làm này khiến chương trình chắc chắn hơn, vì lỗi được phát hiện lúc biên dịch thay vì lúc đã đưa lên production.

## Hai loại lỗi

Rust chia lỗi thành hai nhóm:

| Loại                                             | Ví dụ                    | Cách xử lý                     |
| ------------------------------------------------ | ------------------------ | ------------------------------ |
| **Recoverable error** (lỗi có thể phục hồi)      | Không tìm thấy tệp       | Báo cho người dùng rồi thử lại |
| **Unrecoverable error** (lỗi không thể phục hồi) | Truy cập ngoài cuối mảng | Dừng chương trình ngay         |

Với lỗi có thể phục hồi, ta dùng kiểu `Result<T, E>`. Với lỗi không thể phục hồi, ta dùng macro `panic!`.

## Nội dung chương

- [Unrecoverable Errors with panic!](10-01-unrecoverable-errors-with-panic.md): dừng chương trình, unwinding và backtrace.
- [Recoverable Errors with Result](10-02-recoverable-errors-with-result.md): kiểu `Result`, `match`, `unwrap` và `expect`.
- [Propagating Errors](10-03-propagating-errors.md): toán tử `?` và cách trả lỗi về cho bên gọi.
- [To panic! or Not to panic!](10-04-to-panic-or-not-to-panic.md): khi nào nên dừng, khi nào nên trả `Result`.

## Ghi nhớ

- `panic!` dành cho lỗi lập trình viên không thể xử lý tại chỗ.
- `Result` dành cho lỗi mà bên gọi có thể quyết định cách xử lý.
- Mặc định nên trả `Result` cho hàm có khả năng thất bại.

## Nguồn

- [The Rust Book](https://doc.rust-lang.org/book/ch09-00-error-handling.html)
