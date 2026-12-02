# Propagating Errors

Khi hàm gọi một thao tác có thể thất bại, thay vì tự xử lý lỗi, ta có thể trả lỗi về cho bên gọi. Cách này gọi là **propagate** (lan truyền) lỗi: bên gọi có nhiều thông tin và ngữ cảnh hơn để quyết định nên làm gì.

## Lan truyền bằng `match`

```rust
use std::fs::File;
use std::io::{self, Read};

fn read_username_from_file() -> Result<String, io::Error> {
  let username_file_result = File::open("hello.txt");

  let mut username_file = match username_file_result {
    Ok(file) => file,
    Err(e) => return Err(e),
  };

  let mut username = String::new();

  match username_file.read_to_string(&mut username) {
    Ok(_) => Ok(username),
    Err(e) => Err(e),
  }
}
```

Hàm trả về `Result<String, io::Error>`: thành công thì có `String` là tên người dùng, thất bại thì có lỗi `io::Error` từ `File::open` hoặc `read_to_string`.

## Toán tử `?`

Mẫu lan truyền lỗi phổ biến tới mức Rust có **question mark operator** (toán tử `?`) để viết ngắn gọn:

```rust
use std::fs::File;
use std::io::{self, Read};

fn read_username_from_file() -> Result<String, io::Error> {
  let mut username_file = File::open("hello.txt")?;
  let mut username = String::new();
  username_file.read_to_string(&mut username)?;
  Ok(username)
}
```

Đặt `?` sau một `Result`:

- Nếu là `Ok`, giá trị bên trong được trả ra và chương trình tiếp tục.
- Nếu là `Err`, lỗi được trả về khỏi hàm ngay, như dùng `return`.

Khác với `match`, `?` gọi hàm `from` của trait `From` để chuyển kiểu lỗi nhận được thành kiểu lỗi trong chữ ký hàm. Nhờ vậy, một hàm có thể trả về một kiểu lỗi chung cho nhiều nguồn lỗi khác nhau.

Có thể nối tiếp method sau `?`:

```rust
use std::fs::File;
use std::io::{self, Read};

fn read_username_from_file() -> Result<String, io::Error> {
  let mut username = String::new();

  File::open("hello.txt")?.read_to_string(&mut username)?;

  Ok(username)
}
```

Hoặc dùng `fs::read_to_string` có sẵn:

```rust
use std::fs;
use std::io;

fn read_username_from_file() -> Result<String, io::Error> {
  fs::read_to_string("hello.txt")
}
```

## Nơi được dùng `?`

`?` chỉ dùng được trong hàm có kiểu trả về tương thích: hàm trả `Result` thì dùng `?` trên `Result`, hàm trả `Option` thì dùng `?` trên `Option`. Dùng sai sẽ gặp lỗi E0277:

```text
error[E0277]: the `?` operator can only be used in a function that returns `Result` or `Option`
```

Với `Option`, `?` trả `None` sớm nếu giá trị là `None`; nếu là `Some`, nó lấy giá trị bên trong:

```rust
fn last_char_of_first_line(text: &str) -> Option<char> {
  text.lines().next()?.chars().last()
}
```

Không thể trộn `Result` và `Option`: `?` không tự chuyển đổi hai kiểu này. Muốn chuyển, dùng `ok` trên `Result` hoặc `ok_or` trên `Option`.

## `main` trả về `Result`

Hàm `main` cũng có thể trả `Result<(), E>`:

```rust
use std::error::Error;
use std::fs::File;

fn main() -> Result<(), Box<dyn Error>> {
  let greeting_file = File::open("hello.txt")?;

  Ok(())
}
```

`Box<dyn Error>` là một trait object, đọc là "bất kỳ loại lỗi nào". Khi `main` trả `Ok(())`, tiến trình thoát với **exit code** (mã thoát) 0; khi trả `Err`, mã thoát khác 0. Ngoài ra, `main` có thể trả bất kỳ kiểu nào cài trait `std::process::Termination`, trait này có hàm `report` trả về `ExitCode`.

## Nguồn

- [The Rust Book](https://doc.rust-lang.org/book/ch09-02-recoverable-errors-with-result.html#propagating-errors)
- [The Rust Book](https://doc.rust-lang.org/book/ch09-02-recoverable-errors-with-result.html#the--operator-shortcut)
- [The Rust Book](https://doc.rust-lang.org/book/ch09-02-recoverable-errors-with-result.html#where-to-use-the--operator)
