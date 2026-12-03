# Refactoring to Improve Modularity and Error Handling

Chương trình hiện tại có bốn vấn đề về cấu trúc và xử lý lỗi:

1. `main` vừa phân tích đối số vừa đọc tệp. Càng nhiều việc, hàm càng khó hiểu, khó kiểm thử và dễ hỏng khi sửa một phần.
2. Các biến cấu hình (`query`, `file_path`) lẫn với biến dùng cho logic (`contents`). Càng nhiều biến trong phạm vi, càng khó nhớ mục đích từng biến.
3. `expect` in cùng một thông báo cho mọi lỗi đọc tệp, dù lý do có thể là tệp không tồn tại hoặc không có quyền mở.
4. Thiếu đối số gây lỗi chỉ số ngoài phạm vi, thông báo không nói rõ người dùng cần làm gì.

## Tách trách nhiệm trong dự án binary

Với dự án có binary, cách làm quen thuộc là tách dần khi `main` phình to:

1. Chia chương trình thành `src/main.rs` và `src/lib.rs`; chuyển logic sang `lib.rs`.
2. Khi phần phân tích đối số còn nhỏ, giữ nó trong `main`.
3. Khi phần này phức tạp lên, tách thành hàm hoặc kiểu riêng.

Sau khi tách, `main` chỉ còn:

- Gọi phần phân tích đối số với các giá trị nhận được.
- Thiết lập cấu hình khác nếu có.
- Gọi hàm `run` trong `lib.rs`.
- Xử lý lỗi nếu `run` trả về lỗi.

Cách chia này gọi là tách trách nhiệm: `main.rs` lo chạy chương trình, `lib.rs` lo logic. Vì không kiểm thử trực tiếp được `main`, chuyển logic ra ngoài giúp kiểm thử toàn bộ phần logic; phần còn lại trong `main` đủ ngắn để đọc và kiểm tra bằng mắt.

## Tách phần phân tích đối số

```rust
fn main() {
  let args: Vec<String> = env::args().collect();

  let (query, file_path) = parse_config(&args);

  // --snip--

  println!("Searching for {query}");
  println!("In file {file_path}");

  let contents = fs::read_to_string(file_path)
    .expect("Should have been able to read the file");

  println!("With text:\n{contents}");
}

fn parse_config(args: &[String]) -> (&str, &str) {
  let query = &args[1];
  let file_path = &args[2];

  (query, file_path)
}
```

`main` chuyển cả vector cho `parse_config`; hàm này quyết định đối số nào vào biến nào rồi trả kết quả về. `main` không còn phải biết cách ánh xạ đối số.

Thay đổi có vẻ thừa với chương trình nhỏ, nhưng tái cấu trúc nên làm từng bước nhỏ và chạy thử sau mỗi bước để dễ phát hiện nguyên nhân khi có lỗi.

## Gom các giá trị cấu hình

Trả về tuple rồi bóc ngay ra từng phần là dấu hiệu cách trừu tượng hóa chưa đúng. Tên `parse_config` cũng cho thấy hai giá trị có liên quan và cùng thuộc một cấu hình. Gom chúng vào struct có tên trường rõ nghĩa:

```rust
fn main() {
  let args: Vec<String> = env::args().collect();

  let config = parse_config(&args);

  println!("Searching for {}", config.query);
  println!("In file {}", config.file_path);

  let contents = fs::read_to_string(config.file_path)
    .expect("Should have been able to read the file");

  // --snip--

  println!("With text:\n{contents}");
}

struct Config {
  query: String,
  file_path: String,
}

fn parse_config(args: &[String]) -> Config {
  let query = args[1].clone();
  let file_path = args[2].clone();

  Config { query, file_path }
}
```

`args` sở hữu các chuỗi và chỉ cho `parse_config` mượn. Nếu `Config` giữ `&str` trỏ vào `args`, nó sẽ vi phạm quy tắc mượn khi `args` bị drop. Cách đơn giản nhất là `clone` để `Config` sở hữu dữ liệu riêng.

`clone` tốn thời gian và bộ nhớ hơn giữ tham chiếu, nhưng ở đây chỉ sao chép hai chuỗi nhỏ, một lần, và tránh phải quản lý vòng đời. Đổi một chút hiệu năng lấy sự rõ ràng là hợp lý; chương 13 chỉ cách tránh `clone` bằng iterator khi cần.

## Tạo hàm khởi tạo cho `Config`

Mục đích của `parse_config` giờ là tạo một `Config`, nên đổi nó thành hàm `new` gắn với struct. Tạo `String` bằng `String::new`, tạo `Config` bằng `Config::new` — cách viết quen thuộc:

```rust
impl Config {
  fn new(args: &[String]) -> Config {
    let query = args[1].clone();
    let file_path = args[2].clone();

    Config { query, file_path }
  }
}
```

## Sửa xử lý lỗi

Nếu vector có ít hơn ba phần tử, truy cập `args[1]` hoặc `args[2]` làm chương trình panic:

```console
thread 'main' panicked at src/main.rs:27:21:
index out of bounds: the len is 1 but the index is 1
```

Thông báo này dành cho lập trình viên, không giúp người dùng hiểu cần làm gì. Thêm kiểm tra độ dài trước khi truy cập:

```rust
fn new(args: &[String]) -> Config {
  if args.len() < 3 {
    panic!("not enough arguments");
  }
  // --snip--
}
```

Thông báo đã rõ hơn, nhưng vẫn kèm thông tin thừa như `thread 'main'` và gợi ý `RUST_BACKTRACE`. `panic!` phù hợp với lỗi lập trình hơn là lỗi do người dùng sử dụng sai. Cách đúng hơn là trả về `Result`.

## Trả về `Result` thay vì panic

Đổi tên `new` thành `build`, vì nhiều lập trình viên hiểu `new` là không bao giờ thất bại:

```rust
impl Config {
  fn build(args: &[String]) -> Result<Config, &'static str> {
    if args.len() < 3 {
      return Err("not enough arguments");
    }

    let query = args[1].clone();
    let file_path = args[2].clone();

    Ok(Config { query, file_path })
  }
}
```

Hàm trả `Result` chứa `Config` khi thành công, hoặc chuỗi lỗi có vòng đời `'static` khi thất bại. `main` có thể xử lý `Err` và thoát chương trình gọn gàng.

## Gọi `Config::build` và xử lý lỗi

```rust
use std::process;

fn main() {
  let args: Vec<String> = env::args().collect();

  let config = Config::build(&args).unwrap_or_else(|err| {
    println!("Problem parsing arguments: {err}");
    process::exit(1);
  });

  // --snip--
}
```

`unwrap_or_else` có trên `Result<T, E>`: nếu là `Ok`, trả giá trị bên trong; nếu là `Err`, gọi closure — hàm ẩn danh truyền vào — với giá trị lỗi. Ở đây closure in `err` rồi gọi `process::exit(1)`.

`process::exit` dừng chương trình ngay và trả mã thoát về cho tiến trình gọi. Mã thoát khác 0 là quy ước báo chương trình kết thúc trong trạng thái lỗi. Cách này không in thêm thông tin rườm rà như `panic!`:

```console
$ cargo run
Problem parsing arguments: not enough arguments
```

## Tách logic khỏi `main`

Phần còn lại của logic (đọc tệp, in nội dung) chuyển vào hàm `run`:

```rust
fn main() {
  // --snip--
  let config = Config::build(&args).unwrap_or_else(|err| {
    println!("Problem parsing arguments: {err}");
    process::exit(1);
  });

  println!("Searching for {}", config.query);
  println!("In file {}", config.file_path);

  run(config);
}

fn run(config: Config) {
  let contents = fs::read_to_string(config.file_path)
    .expect("Should have been able to read the file");

  println!("With text:\n{contents}");
}
```

## Trả lỗi từ `run`

Để `main` xử lý lỗi tập trung, cho `run` trả `Result` thay vì panic:

```rust
use std::error::Error;

fn run(config: Config) -> Result<(), Box<dyn Error>> {
  let contents = fs::read_to_string(config.file_path)?;

  println!("With text:\n{contents}");

  Ok(())
}
```

Ba thay đổi:

- Kiểu trả về là `Result<(), Box<dyn Error>>`. Khi thành công, hàm trả kiểu đơn vị `()` bọc trong `Ok`.
- `Box<dyn Error>` là một **trait object** (đối tượng trait): nó nghĩa là "một kiểu bất kỳ cài trait `Error`", không cần chỉ rõ kiểu cụ thể. Nhờ vậy hàm trả được nhiều loại lỗi khác nhau. `dyn` viết tắt của **dynamic** (động).
- Bỏ `expect`, dùng toán tử `?`: nếu có lỗi, trả lỗi về cho hàm gọi thay vì panic.

Khi chạy, compiler cảnh báo `Result` của `run` bị bỏ qua:

```console
warning: unused `Result` that must be used
  --> src/main.rs:19:5
   |
19 |   run(config);
   |   ^^^^^^^^^^^
   |
   = note: this `Result` may be an `Err` variant, which should be handled
```

Compiler nhắc rằng có thể đã xảy ra lỗi mà chưa ai xử lý. Sửa bằng `if let`:

```rust
if let Err(e) = run(config) {
  println!("Application error: {e}");
  process::exit(1);
}
```

Dùng `if let` thay `unwrap_or_else` vì khi thành công `run` trả `()`, không có giá trị nào cần lấy ra; ta chỉ cần phát hiện lỗi.

## Tách code sang library crate

Chuyển logic tìm kiếm sang `src/lib.rs` để kiểm thử được và để cả binary lẫn thư viện dùng chung. Trước hết khai báo chữ ký hàm, thân tạm dùng macro `unimplemented!`:

```rust
pub fn search<'a>(query: &str, contents: &'a str) -> Vec<&'a str> {
  unimplemented!();
}
```

`pub` đưa `search` vào **public API** (API công khai) của library crate. Trong `src/main.rs`, đưa hàm vào phạm vi và gọi:

```rust
use minigrep::search;

fn run(config: Config) -> Result<(), Box<dyn Error>> {
  let contents = fs::read_to_string(config.file_path)?;

  for line in search(&config.query, &contents) {
    println!("{line}");
  }

  Ok(())
}
```

`run` giờ in từng dòng khớp thay vì toàn bộ nội dung, nên bỏ hai dòng `println!` in query và đường dẫn trong `main`. Hàm `search` gom hết kết quả vào vector rồi mới trả về; với tệp lớn, cách này chậm hiển thị vì chưa in được dòng nào cho tới khi quét xong. Chương 13 chỉ cách sửa bằng iterator.

Từ đây gần như mọi việc sẽ diễn ra trong `src/lib.rs`, và vì logic đã tách khỏi `main`, ta có thể viết kiểm thử.

## Nguồn

- [The Rust Book](https://doc.rust-lang.org/book/ch12-03-improving-error-handling-and-modularity.html#refactoring-to-improve-modularity-and-error-handling)
- [The Rust Book](https://doc.rust-lang.org/book/ch12-03-improving-error-handling-and-modularity.html#separating-concerns-in-binary-projects)
- [The Rust Book](https://doc.rust-lang.org/book/ch12-03-improving-error-handling-and-modularity.html#the-trade-offs-of-using-clone)
- [The Rust Book](https://doc.rust-lang.org/book/ch12-03-improving-error-handling-and-modularity.html#fixing-the-error-handling)
- [The Rust Book](https://doc.rust-lang.org/book/ch12-03-improving-error-handling-and-modularity.html#extracting-logic-from-main)
- [The Rust Book](https://doc.rust-lang.org/book/ch12-03-improving-error-handling-and-modularity.html#splitting-code-into-a-library-crate)
