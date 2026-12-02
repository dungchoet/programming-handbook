# Writing Automated Tests

Edsger W. Dijkstra từng nói kiểm thử có thể chứng minh sự hiện diện của bug nhưng không thể chứng minh sự vắng mặt của chúng. Dù vậy, kiểm thử vẫn là cách quan trọng để bảo đảm code làm đúng điều mình muốn, nhất là sau mỗi lần sửa đổi.

Hệ thống kiểu của Rust loại bỏ được nhiều lỗi, nhưng không thể biết một hàm cộng 2 có thật sự cộng 2 hay không. Đó là việc của test: gọi code với dữ liệu cụ thể và khẳng định kết quả mong đợi.

Rust cung cấp:

- Thuộc tính `#[test]` để đánh dấu hàm kiểm thử.
- Các macro `assert!`, `assert_eq!`, `assert_ne!` để kiểm tra kết quả.
- Thuộc tính `should_panic` để kiểm tra code có panic đúng lúc.
- Lệnh `cargo test` để biên dịch và chạy toàn bộ test.

Có hai loại test:

- **Unit test** (kiểm thử đơn vị): nhỏ, tập trung vào một module, có thể kiểm tra cả hàm private.
- **Integration test** (kiểm thử tích hợp): nằm ngoài thư viện, dùng thư viện như code bên ngoài và chỉ qua giao diện công khai.

## Nội dung chương

- [Writing Test Functions](12-01-writing-test-functions.md)
- [Assertions](12-02-assertions.md)
- [Testing Panics and Results](12-03-testing-panics-and-results.md)
- [Running Tests](12-04-running-tests.md)
- [Unit Tests](12-05-unit-tests.md)
- [Integration Tests](12-06-integration-tests.md)

## Nguồn

- [The Rust Book](https://doc.rust-lang.org/book/ch11-00-testing.html#writing-automated-tests)
