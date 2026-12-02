# Ownership

**Ownership** (quyền sở hữu) là tập quy tắc quyết định cách chương trình Rust quản lý bộ nhớ. Đây là đặc điểm làm Rust khác phần lớn ngôn ngữ khác, và là nền tảng để Rust bảo đảm an toàn bộ nhớ mà không cần garbage collector.

| Cách quản lý bộ nhớ          | Ai giải phóng                                        | Cái giá                                                    |
| ---------------------------- | ---------------------------------------------------- | ---------------------------------------------------------- |
| Garbage collector (Java, Go) | Bộ thu gom, lúc chạy                                 | Tốn thêm tài nguyên khi chạy                               |
| Thủ công (C)                 | Lập trình viên                                       | Dễ quên giải phóng, giải phóng sớm hoặc giải phóng hai lần |
| Ownership (Rust)             | Chương trình, tại vị trí do trình biên dịch xác định | Phải viết code theo đúng quy tắc                           |

Các quy tắc ownership được kiểm tra lúc biên dịch: vi phạm thì không biên dịch được, còn chương trình đã biên dịch xong thì không chạy chậm đi. Phần lớn công việc của ownership là theo dõi dữ liệu trên heap: phần nào đang được dùng, có bị trùng lặp không, và khi nào cần dọn. Nên đọc [Stack](00-02-stack.md) và [Heap](00-03-heap.md) trước.

Chương này gồm:

- [What Is Ownership](05-01-what-is-ownership.md): ba quy tắc, phạm vi của biến, kiểu `String` và thời điểm bộ nhớ được giải phóng.
- [Move Semantics](05-02-move-semantics.md): gán một `String` cho biến khác thực chất là chuyển quyền sở hữu.
- [Clone and Copy](05-03-clone-and-copy.md): khi nào cần sao chép độc lập, khi nào Rust tự chép giá trị.
- [Ownership and Functions](05-04-ownership-and-functions.md): truyền tham số và trả về giá trị cũng chuyển quyền sở hữu.
- [References and Borrowing](05-05-references-and-borrowing.md): dùng giá trị mà không lấy quyền sở hữu.
- [Mutable References](05-06-mutable-references.md): tham chiếu khả biến và các ràng buộc đi kèm.
- [Dangling References](05-07-dangling-references.md): vì sao compiler không cho trả về tham chiếu tới dữ liệu đã hết phạm vi.
- [String Slices](05-08-string-slices.md): lát cắt chuỗi giải quyết bài toán tìm từ đầu tiên.
- [String Slices as Parameters](05-09-string-slices-as-parameters.md): nhận `&str` để hàm dùng được với cả `String` và chuỗi ký tự cố định.

## Ghi nhớ

| Tình huống                        | Điều xảy ra                             |
| --------------------------------- | --------------------------------------- |
| Gán hoặc truyền kiểu không `Copy` | Move: biến cũ hết hiệu lực              |
| Gán hoặc truyền kiểu `Copy`       | Chép giá trị: biến cũ vẫn dùng được     |
| Gọi `clone`                       | Tạo bản sao độc lập                     |
| Chủ sở hữu ra khỏi phạm vi        | Giá trị bị drop                         |
| Dùng `&` hoặc `&mut`              | Mượn giá trị, không chuyển quyền sở hữu |

## Nguồn

- [The Rust Book](https://doc.rust-lang.org/book/ch04-00-understanding-ownership.html)
