# Writing Test Functions

Test trong Rust là một hàm được đánh dấu bằng thuộc tính `#[test]`. Khi chạy `cargo test`, Rust biên dịch một **test runner** (bộ chạy kiểm thử), chạy các hàm được đánh dấu và báo kết quả từng test.

## Cấu trúc cơ bản

Tạo thư viện mới bằng `cargo new adder --lib`, Cargo sinh sẵn một module test:

```rust
pub fn add(left: u64, right: u64) -> u64 {
  left + right
}

#[cfg(test)]
mod tests {
  use super::*;

  #[test]
  fn it_works() {
    let result = add(2, 2);
    assert_eq!(result, 4);
  }
}
```

- `#[test]` cho test runner biết hàm nào là test.
- `#[cfg(test)]` bảo compiler chỉ biên dịch module này khi chạy test.
- `use super::*;` đưa các item của module cha vào phạm vi để test gọi được code cần kiểm tra.
- `assert_eq!` khẳng định hai giá trị bằng nhau.

## Chạy test

```bash
cargo test
```

Kết quả:

```text
running 1 test
test tests::it_works ... ok

test result: ok. 1 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out
```

Dòng `tests::it_works` là tên đầy đủ của test: tên module cộng tên hàm. Phần `Doc-tests` ở cuối dành cho **doc test** (kiểm thử tài liệu) — các đoạn code trong tài liệu API cũng được biên dịch và chạy.

## Test thất bại

Test thất bại khi hàm test panic. Mỗi test chạy trong một thread riêng; nếu thread đó chết, test bị đánh dấu `FAILED`:

```rust
#[test]
fn another() {
  panic!("Make this test fail");
}
```

Kết quả:

```text
running 2 tests
test tests::another ... FAILED
test tests::exploration ... ok

failures:
    tests::another

test result: FAILED. 1 passed; 1 failed; 0 ignored
```

Phần `failures` liệt kê tên các test thất bại để dễ chạy lại và gỡ lỗi.

## Nguồn

- [The Rust Book](https://doc.rust-lang.org/book/ch11-01-writing-tests.html#how-to-write-tests)
- [The Rust Book](https://doc.rust-lang.org/book/ch11-01-writing-tests.html#structuring-test-functions)
