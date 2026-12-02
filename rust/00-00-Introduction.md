# Giới thiệu

Phần mở đầu này giới thiệu kiến thức nền tảng trước khi học Rust: dữ liệu và bộ nhớ. Hiểu phần này giúp bạn hình dung nguyên lý hoạt động của Rust.

Nội dung mở đầu với [pointer (con trỏ)](00-01-pointers.md), thứ ghi lại địa chỉ của dữ liệu thay vì chính dữ liệu. Bạn sẽ thấy vì sao cần đến nó, dùng nó ra sao, và vì sao một địa chỉ sai có thể làm hỏng cả tiến trình.

Mỗi giá trị trong chương trình đều phải nằm ở đâu đó trong bộ nhớ, trong một khoảng thời gian nhất định. 2 chương này tìm hiểu hai cách tổ chức bộ nhớ: [Stack](00-02-stack.md) và [Heap](00-03-heap.md). Đây là khái niệm chung của mọi ngôn ngữ — chúng chỉ khác nhau ở chỗ ai quyết định đặt dữ liệu vào đâu và ai dọn dẹp.

Cuối cùng, giới thiệu sơ lược [cách Rust quản lý bộ nhớ](00-04-memory-in-rust.md).

Các ví dụ minh họa dùng ngôn ngữ C để thấy vấn đề gốc, rồi so sánh với cách Rust xử lý.

## Cài đặt

### Cài Rust trên máy

Rust được cài và quản lý bằng `rustup`, công cụ dòng lệnh quản lý phiên bản Rust cùng các công cụ đi kèm. Mở [Rust](https://rust-lang.org/tools/install/) và làm theo hướng dẫn cho hệ điều hành.

### Dùng trình duyệt web

Nếu chưa muốn cài, có thể chạy thử ngay trên web:

- [OneCompiler](https://onecompiler.com/): chọn C hoặc Rust, dán code rồi bấm nút chạy. Cách này tiện để chạy các ví dụ C ở chương này.
- [Rust Playground](https://play.rust-lang.org/): môi trường thử Rust trên trình duyệt chính thức từ nhà phát hành.

## Nguồn

- [The Rust Book](https://doc.rust-lang.org/book/ch01-01-installation.html)
- [Rust](https://rust-lang.org/tools/install/)
