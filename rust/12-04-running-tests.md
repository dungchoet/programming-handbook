# Running Tests

`cargo test` biên dịch code ở chế độ test và chạy tệp thực thi test. Mặc định, các test chạy song song và output được giữ lại, chỉ hiện khi test thất bại. Có thể thay đổi bằng tham số dòng lệnh.

Tham số có hai nhóm: nhóm dành cho `cargo test` và nhóm dành cho **test binary** (tệp thực thi test). Dấu `--` phân cách hai nhóm:

```bash
cargo test -- --help
```

Các tùy chọn sau `--` thuộc về test binary.

## Chạy song song hoặc tuần tự

Mặc định các test chạy song song bằng thread. Vì vậy test không được phụ thuộc vào nhau hoặc dùng chung trạng thái như tệp, thư mục làm việc, biến môi trường. Hai test cùng ghi một tệp có thể giẫm lên nhau và gây thất bại giả.

Muốn chạy tuần tự hoặc giới hạn số thread:

```bash
cargo test -- --test-threads=1
```

## Hiện output

Mặc định `println!` trong test thành công bị bắt lại, không hiện ra. Output của test thất bại vẫn được in kèm thông báo lỗi. Muốn xem cả output của test thành công:

```bash
cargo test -- --show-output
```

## Chạy một phần test

Truyền tên test để chỉ chạy test đó:

```bash
cargo test one_hundred
```

Chỉ tham số đầu tiên được dùng làm tên. Muốn chạy nhiều test, truyền một phần tên chung:

```bash
cargo test add
```

Lệnh này chạy mọi test có `add` trong tên. Tên module cũng là một phần tên test, nên có thể lọc theo module.

## Bỏ qua test

Test tốn thời gian có thể đánh dấu `#[ignore]`:

```rust
#[test]
#[ignore]
fn expensive_test() {
  // code chạy mất một giờ
}
```

Test này bị bỏ qua trong lần chạy thường. Chạy riêng các test bị bỏ qua:

```bash
cargo test -- --ignored
```

Chạy tất cả, kể cả test bị bỏ qua:

```bash
cargo test -- --include-ignored
```

## Nguồn

- [The Rust Book](https://doc.rust-lang.org/book/ch11-02-running-tests.html#controlling-how-tests-are-run)
- [The Rust Book](https://doc.rust-lang.org/book/ch11-02-running-tests.html#running-tests-in-parallel-or-consecutively)
- [The Rust Book](https://doc.rust-lang.org/book/ch11-02-running-tests.html#showing-function-output)
- [The Rust Book](https://doc.rust-lang.org/book/ch11-02-running-tests.html#running-a-subset-of-tests-by-name)
- [The Rust Book](https://doc.rust-lang.org/book/ch11-02-running-tests.html#ignoring-tests-unless-specifically-requested)
