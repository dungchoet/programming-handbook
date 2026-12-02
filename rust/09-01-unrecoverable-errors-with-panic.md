# Unrecoverable Errors with panic!

Khi gặp tình huống không thể xử lý tiếp, Rust dùng macro `panic!` để dừng chương trình. Có hai cách gây panic: code vô tình làm điều sai (ví dụ truy cập ngoài cuối mảng), hoặc gọi `panic!` trực tiếp.

## Gọi `panic!`

```rust
fn main() {
  panic!("crash and burn");
}
```

Chạy chương trình sẽ in thông báo:

```text
thread 'main' panicked at src/main.rs:2:5:
crash and burn
note: run with `RUST_BACKTRACE=1` environment variable to display a backtrace
```

Dòng đầu cho biết vị trí gây panic: dòng 2, cột 5 của `src/main.rs`. Nếu panic xảy ra trong thư viện, vị trí được báo là nơi thư viện gọi `panic!`, không phải nơi code của ta gọi thư viện.

## Unwinding và aborting

Mặc định, khi panic xảy ra chương trình **unwind** (mở ngược stack): Rust đi ngược lên các hàm đã gọi và dọn dẹp dữ liệu của từng hàm. Việc dọn dẹp này tốn công.

Có thể chọn **abort** thay vì unwind: chương trình kết thúc mà không dọn dẹp, bộ nhớ được hệ điều hành thu hồi. Cách này cho tệp thực thi nhỏ hơn. Bật trong `Cargo.toml`:

```toml
[profile.release]
panic = 'abort'
```

## Truy cập ngoài phạm vi

```rust
fn main() {
  let v = vec![1, 2, 3];

  v[99];
}
```

Vector chỉ có 3 phần tử, nên chỉ số 99 không hợp lệ. Rust dừng chương trình thay vì trả về dữ liệu rác:

```text
thread 'main' panicked at src/main.rs:4:6:
index out of bounds: the len is 3 but the index is 99
```

Ở C, đọc quá cuối cấu trúc dữ liệu là **undefined behavior** và có thể thành lỗ hổng bảo mật. Kiểu tấn công đó gọi là **buffer overread** (đọc tràn bộ đệm): kẻ tấn công điều khiển chỉ số để đọc dữ liệu nằm sau cấu trúc. Rust chặn ngay bằng panic.

## Backtrace

Đặt biến môi trường `RUST_BACKTRACE=1` để xem **backtrace** (dấu vết ngăn xếp) — danh sách các hàm đã được gọi để tới điểm lỗi:

```bash
RUST_BACKTRACE=1 cargo run
```

Đọc backtrace từ trên xuống, tìm dòng đầu tiên nhắc tới tệp do mình viết; đó thường là nơi vấn đề bắt nguồn. Các dòng phía trên là code thư viện được gọi, phía dưới là code đã gọi code của ta.

Để có backtrace chi tiết, **debug symbols** (ký hiệu gỡ lỗi) phải được bật. `cargo build` và `cargo run` bật sẵn ở chế độ dev; thêm `--release` thì không.

## Nguồn

- [The Rust Book](https://doc.rust-lang.org/book/ch09-01-unrecoverable-errors-with-panic.html#unrecoverable-errors-with-panic)
- [The Rust Book](https://doc.rust-lang.org/book/ch09-01-unrecoverable-errors-with-panic.html#unwinding-the-stack-or-aborting-in-response-to-a-panic)
