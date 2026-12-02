# Unit Tests

Unit test kiểm tra từng đơn vị code riêng lẻ, giúp khoanh vùng nhanh chỗ nào đúng chỗ nào sai. Chúng nằm ngay trong tệp chứa code được kiểm tra, trong module tên `tests` và được đánh dấu `#[cfg(test)]`.

## Module `tests` và `#[cfg(test)]`

```rust
pub fn add_two(a: u64) -> u64 {
  internal_adder(a, 2)
}

fn internal_adder(left: u64, right: u64) -> u64 {
  left + right
}

#[cfg(test)]
mod tests {
  use super::*;

  #[test]
  fn internal() {
    let result = internal_adder(2, 2);
    assert_eq!(result, 4);
  }
}
```

`cfg` viết tắt của **configuration** (cấu hình). `#[cfg(test)]` bảo Rust chỉ biên dịch module này khi chạy `cargo test`, không biên dịch khi `cargo build`. Nhờ vậy tiết kiệm thời gian biên dịch và không đưa code test vào tệp thực thi.

Thuộc tính này áp dụng cho cả module, bao gồm mọi hàm phụ trợ bên trong, không chỉ các hàm `#[test]`.

## Kiểm tra hàm private

Rust cho phép test gọi hàm private. Module `tests` là module con của module chứa code, mà item trong module con được phép dùng item của module cha. Dòng `use super::*;` đưa toàn bộ item của module cha vào phạm vi, nên test gọi được `internal_adder` dù hàm này không `pub`.

Việc có nên test trực tiếp hàm private hay không là chủ đề tranh luận; Rust không ép buộc lựa chọn nào.

## Nguồn

- [The Rust Book](https://doc.rust-lang.org/book/ch11-03-test-organization.html#unit-tests)
- [The Rust Book](https://doc.rust-lang.org/book/ch11-03-test-organization.html#the-tests-module-and-cfgtest)
- [The Rust Book](https://doc.rust-lang.org/book/ch11-03-test-organization.html#private-function-tests)
