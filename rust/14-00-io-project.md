# An I/O Project: Building a Command Line Program

Chương này là một dự án tổng hợp: dùng những kiến thức đã học để viết một công cụ dòng lệnh hoàn chỉnh, đồng thời làm quen thêm vài tính năng của thư viện chuẩn. Chương trình làm việc với **I/O** (input/output, vào/ra dữ liệu) qua tệp và đối số dòng lệnh.

Dự án là phiên bản đơn giản của `grep` — công cụ tìm kiếm chuỗi quen thuộc. `grep` nhận một **query** (chuỗi cần tìm) và một đường dẫn tệp, đọc tệp rồi in những dòng chứa query. Phiên bản của ta tên `minigrep`, được xây dựng dần qua từng mục:

- Nhận **command line argument** (đối số dòng lệnh).
- Đọc nội dung tệp.
- Tách cấu hình, logic và xử lý lỗi cho rõ ràng.
- Viết kiểm thử theo quy trình **test-driven development** (TDD, phát triển hướng kiểm thử).
- Đọc **environment variable** (biến môi trường) để bật tìm kiếm **case-insensitive** (không phân biệt chữ hoa, chữ thường).
- Ghi thông báo lỗi ra **standard error** (luồng lỗi chuẩn) thay vì **standard output** (luồng xuất chuẩn).

Dự án ghép lại nội dung các chương trước: tổ chức code bằng module (chương 8), dùng vector và chuỗi (chương 9), xử lý lỗi (chương 10), vòng đời (chương 11), kiểm thử (chương 12), closure và iterator (chương 13).

## Nội dung chương

- [Accepting Command Line Arguments](14-01-accepting-command-line-arguments.md): đọc đối số dòng lệnh vào một vector.
- [Reading a File](14-02-reading-a-file.md): đọc nội dung tệp bằng `fs::read_to_string`.
- [Refactoring to Improve Modularity and Error Handling](14-03-improving-error-handling-and-modularity.md): tách hàm, gom cấu hình vào struct, trả về `Result`.
- [Adding Functionality with Test-Driven Development](14-04-testing-the-librarys-functionality.md): viết kiểm thử trước, rồi cài đặt hàm `search`.
- [Working with Environment Variables](14-05-working-with-environment-variables.md): đọc biến môi trường và tìm kiếm không phân biệt chữ hoa, chữ thường.
- [Redirecting Errors to Standard Error](14-06-writing-to-stderr-instead-of-stdout.md): tách luồng xuất chuẩn và luồng lỗi chuẩn.

## Nguồn

- [The Rust Book](https://doc.rust-lang.org/book/ch12-00-an-io-project.html)
