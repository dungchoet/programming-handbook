# Packages and Crates

**Crate** (gói thư viện) là lượng code nhỏ nhất mà compiler xử lý tại một thời điểm. Ngay cả khi gọi `rustc` trực tiếp trên một tệp nguồn, compiler vẫn coi tệp đó là một crate. Crate có thể chứa module, và các module có thể nằm trong những tệp khác cùng được biên dịch với crate.

## Binary crate và library crate

Có hai loại crate:

- **Binary crate** (crate nhị phân) biên dịch thành chương trình chạy được, ví dụ chương trình dòng lệnh hoặc **server** (máy chủ). Mỗi binary crate phải có hàm `main` quy định điều gì xảy ra khi chạy. Mọi crate viết từ đầu sổ tay đến giờ đều là binary crate.
- **Library crate** (crate thư viện) không có hàm `main` và không biên dịch thành chương trình chạy được. Nó định nghĩa chức năng để nhiều dự án khác dùng lại, ví dụ crate `rand` dùng để sinh số ngẫu nhiên ở chương 2. Trong trao đổi thường ngày, người viết Rust hay gọi library crate ngắn gọn là "crate".

**Crate root** (gốc crate) là tệp nguồn mà compiler bắt đầu đọc, và nội dung tệp đó tạo thành module gốc của crate.

## Package

**Package** (gói) là tập hợp một hoặc nhiều crate cung cấp một nhóm chức năng. Package chứa tệp `Cargo.toml` mô tả cách biên dịch các crate bên trong. Bản thân Cargo cũng là một package: nó gồm binary crate cho công cụ dòng lệnh và library crate mà binary đó phụ thuộc.

Một package có thể chứa bao nhiêu binary crate cũng được, nhưng **tối đa một library crate**. Package phải có ít nhất một crate, dù là binary hay library.

## Quy ước thư mục

Lệnh `cargo new my-project` tạo một package như sau:

```console
$ cargo new my-project
     Created binary (application) `my-project` package
$ ls my-project
Cargo.toml
src
$ ls my-project/src
main.rs
```

Tệp `Cargo.toml` không nhắc tới `src/main.rs`; Cargo dựa vào quy ước:

- `src/main.rs` là crate root của một binary crate trùng tên package.
- Nếu thư mục package có `src/lib.rs`, package có thêm một library crate trùng tên, và `src/lib.rs` là crate root của nó.
- Cargo đưa các tệp crate root này cho `rustc` để biên dịch thư viện hoặc chương trình.

Package trong ví dụ chỉ có `src/main.rs`, nên chỉ có một binary crate tên `my-project`. Nếu có cả `src/main.rs` và `src/lib.rs`, package có hai crate: một binary và một library, cùng mang tên package.

Muốn có nhiều binary crate, đặt các tệp trong thư mục `src/bin`: mỗi tệp ở đó là một binary crate riêng.

| Tệp            | Vai trò                               |
| -------------- | ------------------------------------- |
| `src/main.rs`  | Crate root của binary crate           |
| `src/lib.rs`   | Crate root của library crate (nếu có) |
| `src/bin/*.rs` | Mỗi tệp là một binary crate riêng     |

## Nguồn

- [The Rust Book](https://doc.rust-lang.org/book/ch07-01-packages-and-crates.html)
