# Recoverable Errors with Result

Phần lớn lỗi không nghiêm trọng tới mức phải dừng chương trình. Ví dụ, mở một tệp thất bại vì tệp chưa tồn tại thì có thể tạo tệp mới thay vì kết thúc tiến trình. Kiểu `Result<T, E>` biểu diễn những tình huống như vậy.

## Định nghĩa `Result`

```rust
enum Result<T, E> {
  Ok(T),
  Err(E),
}
```

`T` là kiểu giá trị trả về khi thành công, nằm trong variant `Ok`. `E` là kiểu lỗi, nằm trong variant `Err`. Hai variant này có sẵn trong prelude, nên không cần viết `Result::Ok` hay `Result::Err`.

## Mở tệp

`File::open` trả về `Result<std::fs::File, std::io::Error>`:

```rust
use std::fs::File;

fn main() {
  let greeting_file_result = File::open("hello.txt");

  let greeting_file = match greeting_file_result {
    Ok(file) => file,
    Err(error) => panic!("Problem opening the file: {error:?}"),
  };
}
```

Khi thành công, `greeting_file` là **file handle** (handle tệp) dùng để đọc hoặc ghi. Khi thất bại, nhánh `Err` nhận thông tin về lỗi.

## Phân biệt loại lỗi

Nhánh `Err` có thể xử lý tùy theo nguyên nhân. `io::Error` có method `kind` trả về enum `io::ErrorKind`; variant `ErrorKind::NotFound` nghĩa là tệp chưa tồn tại:

```rust
use std::fs::File;
use std::io::ErrorKind;

fn main() {
  let greeting_file_result = File::open("hello.txt");

  let greeting_file = match greeting_file_result {
    Ok(file) => file,
    Err(error) => match error.kind() {
      ErrorKind::NotFound => match File::create("hello.txt") {
        Ok(fc) => fc,
        Err(e) => panic!("Problem creating the file: {e:?}"),
      },
      _ => {
        panic!("Problem opening the file: {error:?}");
      }
    },
  };
}
```

Có thể viết gọn hơn bằng `unwrap_or_else` và closure, nhưng cách đó cần kiến thức ở chương sau.

## `unwrap` và `expect`

`unwrap` là lối tắt của `match`: trả giá trị trong `Ok`, hoặc gọi `panic!` nếu là `Err`.

```rust
use std::fs::File;

fn main() {
  let greeting_file = File::open("hello.txt").unwrap();
}
```

`expect` giống `unwrap` nhưng cho phép truyền thông báo panic:

```rust
use std::fs::File;

fn main() {
  let greeting_file = File::open("hello.txt")
    .expect("hello.txt should be included in this project");
}
```

Trong code production, nên dùng `expect` thay vì `unwrap` và ghi rõ vì sao thao tác được kỳ vọng luôn thành công. Khi giả định đó sai, thông báo sẽ giúp gỡ lỗi.

## Nguồn

- [The Rust Book](https://doc.rust-lang.org/book/ch09-02-recoverable-errors-with-result.html#recoverable-errors-with-result)
- [The Rust Book](https://doc.rust-lang.org/book/ch09-02-recoverable-errors-with-result.html#matching-on-different-errors)
- [The Rust Book](https://doc.rust-lang.org/book/ch09-02-recoverable-errors-with-result.html#alternatives-to-using-match-with-resultt-e)
- [The Rust Book](https://doc.rust-lang.org/book/ch09-02-recoverable-errors-with-result.html#shortcuts-for-panic-on-error)
