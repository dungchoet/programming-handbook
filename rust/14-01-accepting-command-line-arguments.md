# Accepting Command Line Arguments

Bắt đầu bằng việc tạo package:

```console
$ cargo new minigrep
     Created binary (application) `minigrep` package
$ cd minigrep
```

Mục tiêu là chạy chương trình với hai đối số: chuỗi cần tìm và đường dẫn tệp. Hai dấu gạch ngang `--` cho Cargo biết các đối số phía sau dành cho chương trình, không phải cho Cargo:

```console
$ cargo run -- searchstring example-filename.txt
```

Chương trình do `cargo new` tạo ra chưa xử lý được đối số. Có crate trên crates.io làm việc này, nhưng ở đây ta tự cài đặt để hiểu cách hoạt động.

## Đọc giá trị đối số

Thư viện chuẩn cung cấp hàm `std::env::args`, trả về một **iterator** (bộ lặp) trên các đối số dòng lệnh. Chương 13 đã nói kỹ về iterator; ở đây chỉ cần hai điểm: iterator sinh ra lần lượt từng giá trị, và method `collect` biến nó thành một collection như vector.

```rust
use std::env;

fn main() {
  let args: Vec<String> = env::args().collect();
  dbg!(args);
}
```

`use std::env;` đưa module `env` vào phạm vi. Hàm `args` nằm sâu hai cấp module; đưa module cha vào phạm vi (thay vì `use std::env::args`) giúp dùng được các hàm khác của `env` và tránh nhầm `args` với hàm định nghĩa trong module hiện tại.

`env::args()` trả về iterator; `collect` gom các giá trị thành `Vec<String>`. Kiểu phải ghi rõ vì `collect` có thể tạo nhiều loại collection khác nhau và compiler không tự suy ra. `dbg!` in vector ra **stderr** (luồng lỗi chuẩn).

`std::env::args` sẽ panic nếu một đối số không phải Unicode hợp lệ. Nếu chương trình cần nhận cả đối số như vậy, dùng `std::env::args_os`; hàm này trả về iterator của `OsString` thay vì `String`. `OsString` khác nhau giữa các nền tảng và phức tạp hơn `String`, nên ở đây ta dùng `args` cho đơn giản.

Chạy thử không có đối số và có hai đối số:

```console
$ cargo run -- needle haystack
   Compiling minigrep v0.1.0 (file:///projects/minigrep)
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 1.57s
     Running `target/debug/minigrep needle haystack`
[src/main.rs:5:5] args = [
    "target/debug/minigrep",
    "needle",
    "haystack",
]
```

Phần tử đầu tiên là tên tệp thực thi. C giữ hành vi tương tự để chương trình biết mình được gọi bằng tên nào. Ở đây ta bỏ qua phần tử này và chỉ lấy hai đối số cần dùng.

## Lưu đối số vào biến

```rust
use std::env;

fn main() {
  let args: Vec<String> = env::args().collect();

  let query = &args[1];
  let file_path = &args[2];

  println!("Searching for {query}");
  println!("In file {file_path}");
}
```

`args[0]` là tên chương trình, nên đối số đầu tiên nằm ở `args[1]`. Biến `query` giữ tham chiếu tới chuỗi cần tìm, `file_path` giữ tham chiếu tới đường dẫn tệp. Hai dòng `println!` chỉ để kiểm tra tạm:

```console
$ cargo run -- test sample.txt
Searching for test
In file sample.txt
```

Chương trình chưa xử lý trường hợp thiếu đối số; việc đó để sau, khi thêm khả năng đọc tệp.

## Nguồn

- [The Rust Book](https://doc.rust-lang.org/book/ch12-01-accepting-command-line-arguments.html#accepting-command-line-arguments)
- [The Rust Book](https://doc.rust-lang.org/book/ch12-01-accepting-command-line-arguments.html#reading-the-argument-values)
- [The Rust Book](https://doc.rust-lang.org/book/ch12-01-accepting-command-line-arguments.html#the-args-function-and-invalid-unicode)
- [The Rust Book](https://doc.rust-lang.org/book/ch12-01-accepting-command-line-arguments.html#saving-the-argument-values-in-variables)
