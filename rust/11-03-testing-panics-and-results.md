# Testing Panics and Results

Ngoài kiểm tra giá trị trả về, test còn có thể kiểm tra rằng code panic đúng lúc, hoặc viết test trả về `Result` thay vì panic.

## `should_panic`

Thêm thuộc tính `#[should_panic]` để test thành công khi code bên trong panic và thất bại khi code không panic:

```rust
pub struct Guess {
  value: i32,
}

impl Guess {
  pub fn new(value: i32) -> Guess {
    if value < 1 || value > 100 {
      panic!("Guess value must be between 1 and 100, got {value}.");
    }

    Guess { value }
  }
}

#[cfg(test)]
mod tests {
  use super::*;

  #[test]
  #[should_panic]
  fn greater_than_100() {
    Guess::new(200);
  }
}
```

Test này chỉ kiểm tra "có panic", chưa kiểm tra panic vì lý do gì. Muốn chính xác hơn, thêm tham số `expected` với một đoạn chuỗi phải xuất hiện trong thông báo panic:

```rust
#[test]
#[should_panic(expected = "less than or equal to 100")]
fn greater_than_100() {
  Guess::new(200);
}
```

Nếu code panic với thông báo không chứa đoạn đó, test vẫn thất bại.

## Test trả về `Result`

Test cũng có thể trả `Result<(), E>`:

```rust
#[test]
fn it_works() -> Result<(), String> {
  let result = add(2, 2);

  if result == 4 {
    Ok(())
  } else {
    Err(String::from("two plus two does not equal four"))
  }
}
```

Test thành công khi trả `Ok(())`, thất bại khi trả `Err`. Kiểu này cho phép dùng toán tử `?` trong test, rất tiện khi mọi bước đều có thể thất bại.

Không thể dùng `#[should_panic]` trên test trả `Result`. Muốn khẳng định một thao tác trả `Err`, đừng dùng `?`; hãy dùng:

```rust
assert!(value.is_err());
```

## Nguồn

- [The Rust Book](https://doc.rust-lang.org/book/ch11-01-writing-tests.html#checking-for-panics-with-should_panic)
- [The Rust Book](https://doc.rust-lang.org/book/ch11-01-writing-tests.html#using-resultt-e-in-tests)
