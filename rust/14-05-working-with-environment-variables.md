# Working with Environment Variables

Thêm tính năng tìm kiếm không phân biệt chữ hoa, chữ thường, bật tắt bằng biến môi trường. Nếu làm thành tùy chọn dòng lệnh, người dùng phải gõ mỗi lần; dùng biến môi trường thì chỉ cần đặt một lần cho cả phiên làm việc.

## Viết test thất bại cho tìm kiếm không phân biệt hoa thường

Thêm hàm `search_case_insensitive`, tiếp tục theo TDD: viết test trước. Đổi tên test cũ từ `one_result` thành `case_sensitive` (**case-sensitive**, phân biệt chữ hoa, chữ thường) và bổ sung dòng `Duct tape.` để chắc rằng tìm kiếm phân biệt hoa thường không khớp nhầm:

```rust
#[cfg(test)]
mod tests {
  use super::*;

  #[test]
  fn case_sensitive() {
    let query = "duct";
    let contents = "\
Rust:
safe, fast, productive.
Pick three.
Duct tape.";

    assert_eq!(vec!["safe, fast, productive."], search(query, contents));
  }

  #[test]
  fn case_insensitive() {
    let query = "rUsT";
    let contents = "\
Rust:
safe, fast, productive.
Pick three.
Trust me.";

    assert_eq!(
      vec!["Rust:", "Trust me."],
      search_case_insensitive(query, contents)
    );
  }
}
```

Test mới chưa biên dịch được vì `search_case_insensitive` chưa tồn tại. Có thể thêm thân tạm trả vector rỗng để thấy test biên dịch nhưng thất bại, giống bước trước với `search`.

## Cài đặt `search_case_insensitive`

Hàm gần giống `search`; khác ở chỗ chuyển cả query và từng dòng về chữ thường trước khi so sánh:

```rust
pub fn search_case_insensitive<'a>(
  query: &str,
  contents: &'a str,
) -> Vec<&'a str> {
  let query = query.to_lowercase();
  let mut results = Vec::new();

  for line in contents.lines() {
    if line.to_lowercase().contains(&query) {
      results.push(line);
    }
  }

  results
}
```

`to_lowercase` trả về `String` mới, nên biến `query` ở đây che khuất tham số `query` và đổi kiểu thành `String`. Vì `contains` nhận string slice, khi truyền `query` vào phải thêm `&`. `to_lowercase` xử lý được Unicode cơ bản nhưng không chính xác tuyệt đối; với ứng dụng thật cần làm kỹ hơn, còn ở đây trọng tâm là biến môi trường.

Chạy test:

```console
$ cargo test
running 2 tests
test tests::case_insensitive ... ok
test tests::case_sensitive ... ok

test result: ok. 2 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out
```

## Thêm tùy chọn vào `Config`

Thêm trường `ignore_case` để `run` biết chọn hàm nào:

```rust
pub struct Config {
  pub query: String,
  pub file_path: String,
  pub ignore_case: bool,
}
```

Trong `run`, chọn hàm theo giá trị trường này:

```rust
fn run(config: Config) -> Result<(), Box<dyn Error>> {
  let contents = fs::read_to_string(config.file_path)?;

  let results = if config.ignore_case {
    search_case_insensitive(&config.query, &contents)
  } else {
    search(&config.query, &contents)
  };

  for line in results {
    println!("{line}");
  }

  Ok(())
}
```

## Đọc biến môi trường

`std::env` đã có trong phạm vi. Hàm `env::var` nhận tên biến môi trường và trả `Result`: `Ok` chứa giá trị nếu biến được đặt, `Err` nếu không. Chỉ cần biết biến có được đặt hay không, nên dùng `is_ok`:

```rust
impl Config {
  fn build(args: &[String]) -> Result<Config, &'static str> {
    if args.len() < 3 {
      return Err("not enough arguments");
    }

    let query = args[1].clone();
    let file_path = args[2].clone();

    let ignore_case = env::var("IGNORE_CASE").is_ok();

    Ok(Config {
      query,
      file_path,
      ignore_case,
    })
  }
}
```

Không quan tâm giá trị cụ thể, chỉ quan tâm biến có tồn tại, nên dùng `is_ok` thay vì `unwrap`, `expect` hay các method khác của `Result`.

## Chạy thử

Không đặt biến môi trường, tìm `to` — chỉ khớp chữ thường:

```console
$ cargo run -- to poem.txt
Are you nobody, too?
How dreary to be somebody!
```

Đặt `IGNORE_CASE=1` rồi chạy lại, kết quả có thêm các dòng chứa `To`:

```console
$ IGNORE_CASE=1 cargo run -- to poem.txt
Are you nobody, too?
How dreary to be somebody!
To tell your name the livelong day
To an admiring bog!
```

Trên PowerShell, đặt biến và chạy chương trình bằng hai lệnh:

```powershell
PS> $Env:IGNORE_CASE=1; cargo run -- to poem.txt
```

Biến tồn tại tới hết phiên làm việc hiện tại. Bỏ đặt bằng:

```powershell
PS> Remove-Item Env:IGNORE_CASE
```

Có thể tự luyện thêm: cho phép bật tắt phân biệt hoa thường bằng cả đối số dòng lệnh lẫn biến môi trường, rồi quyết định cái nào được ưu tiên khi cả hai cùng được đặt. Module `std::env` còn nhiều hàm hữu ích khác cho biến môi trường.

## Nguồn

- [The Rust Book](https://doc.rust-lang.org/book/ch12-05-working-with-environment-variables.html#working-with-environment-variables)
- [The Rust Book](https://doc.rust-lang.org/book/ch12-05-working-with-environment-variables.html#writing-a-failing-test-for-case-insensitive-search)
- [The Rust Book](https://doc.rust-lang.org/book/ch12-05-working-with-environment-variables.html#implementing-the-search_case_insensitive-function)
