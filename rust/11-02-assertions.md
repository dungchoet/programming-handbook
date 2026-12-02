# Assertions

Các **assertion** (phép khẳng định), cụ thể là các macro khẳng định, giúp kiểm tra kết quả của code. Nếu điều kiện sai, macro gọi `panic!` và test thất bại.

## `assert!`

`assert!` nhận một biểu thức boolean. Nếu đúng, không có gì xảy ra; nếu sai, test thất bại. Ví dụ, kiểm tra method `can_hold` của struct `Rectangle`:

```rust
#[derive(Debug)]
struct Rectangle {
  width: u32,
  height: u32,
}

impl Rectangle {
  fn can_hold(&self, other: &Rectangle) -> bool {
    self.width > other.width && self.height > other.height
  }
}

#[cfg(test)]
mod tests {
  use super::*;

  #[test]
  fn larger_can_hold_smaller() {
    let larger = Rectangle { width: 8, height: 7 };
    let smaller = Rectangle { width: 5, height: 1 };

    assert!(larger.can_hold(&smaller));
  }

  #[test]
  fn smaller_cannot_hold_larger() {
    let larger = Rectangle { width: 8, height: 7 };
    let smaller = Rectangle { width: 5, height: 1 };

    assert!(!smaller.can_hold(&larger));
  }
}
```

Nếu đổi dấu so sánh trong `can_hold` để tạo bug, test `larger_can_hold_smaller` sẽ thất bại ngay.

## `assert_eq!` và `assert_ne!`

Hai macro này so sánh bằng và khác, đồng thời in cả hai giá trị khi thất bại:

```rust
pub fn add_two(a: u64) -> u64 {
  a + 2
}

#[cfg(test)]
mod tests {
  use super::*;

  #[test]
  fn it_adds_two() {
    let result = add_two(2);
    assert_eq!(result, 4);
  }
}
```

Khi thất bại, thông báo cho biết `left` và `right`:

```text
assertion `left == right` failed
  left: 5
 right: 4
```

Không cần nhớ thứ tự "expected" và "actual" như nhiều framework khác; Rust gọi đơn giản là `left` và `right`.

`assert_ne!` thành công khi hai giá trị khác nhau, hữu ích khi chưa biết chính xác kết quả nhưng biết nó không được bằng đầu vào.

Hai macro dùng `==` và `!=`, nên các kiểu được so sánh phải cài `PartialEq`. Khi thất bại, chúng in giá trị bằng **debug formatting** (định dạng gỡ lỗi), nên kiểu cũng phải cài `Debug`. Với struct hoặc enum tự định nghĩa, thường chỉ cần thêm:

```rust
#[derive(PartialEq, Debug)]
```

## Thông báo lỗi tùy chỉnh

Có thể truyền thêm chuỗi định dạng sau các tham số bắt buộc:

```rust
#[test]
fn greeting_contains_name() {
  let result = greeting("Carol");
  assert!(
    result.contains("Carol"),
    "Greeting did not contain name, value was `{result}`"
  );
}
```

Thông báo này hiện khi test thất bại, giúp biết giá trị thực tế là gì.

## Nguồn

- [The Rust Book](https://doc.rust-lang.org/book/ch11-01-writing-tests.html#checking-results-with-assert)
- [The Rust Book](https://doc.rust-lang.org/book/ch11-01-writing-tests.html#testing-equality-with-assert_eq-and-assert_ne)
- [The Rust Book](https://doc.rust-lang.org/book/ch11-01-writing-tests.html#adding-custom-failure-messages)
