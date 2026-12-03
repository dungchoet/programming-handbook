# Redirecting Errors to Standard Error

Chương trình đang in mọi thứ bằng `println!`. Hầu hết **terminal** (cửa sổ dòng lệnh) phân biệt hai luồng xuất: **standard output** (stdout, luồng xuất chuẩn) cho thông tin thông thường, và **standard error** (stderr, luồng lỗi chuẩn) cho thông báo lỗi. Nhờ tách hai luồng, người dùng có thể **redirect** (chuyển hướng) kết quả thành công vào tệp mà vẫn thấy lỗi trên màn hình.

`println!` chỉ ghi được vào luồng xuất chuẩn, nên cần macro khác cho luồng lỗi chuẩn.

## Kiểm tra nơi lỗi được ghi

Chuyển hướng luồng xuất chuẩn vào `output.txt` trong khi cố tình gây lỗi, không chuyển hướng luồng lỗi:

```console
$ cargo run > output.txt
```

Cú pháp `>` bảo cửa sổ dòng lệnh ghi nội dung luồng xuất chuẩn vào tệp thay vì hiện trên màn hình. Không thấy thông báo lỗi trên màn hình, nghĩa là nó đã nằm trong tệp. `output.txt` chứa:

```text
Problem parsing arguments: not enough arguments
```

Lỗi đang bị ghi vào luồng xuất chuẩn. Chương trình dòng lệnh nên ghi lỗi vào luồng lỗi chuẩn để chỉ dữ liệu của lần chạy thành công mới vào tệp.

## Ghi lỗi vào luồng lỗi chuẩn

Nhờ đã tái cấu trúc, mọi chỗ in lỗi đều nằm trong `main`. Thư viện chuẩn có macro `eprintln!` ghi vào luồng lỗi chuẩn; thay hai chỗ gọi `println!` in lỗi bằng `eprintln!`:

```rust
fn main() {
  let args: Vec<String> = env::args().collect();

  let config = Config::build(&args).unwrap_or_else(|err| {
    eprintln!("Problem parsing arguments: {err}");
    process::exit(1);
  });

  if let Err(e) = run(config) {
    eprintln!("Application error: {e}");
    process::exit(1);
  }
}
```

Chạy lại không kèm đối số và chuyển hướng luồng xuất chuẩn:

```console
$ cargo run > output.txt
Problem parsing arguments: not enough arguments
```

Lỗi hiện trên màn hình, còn `output.txt` rỗng — đúng hành vi mong muốn.

Chạy với đối số hợp lệ và vẫn chuyển hướng:

```console
$ cargo run -- to poem.txt > output.txt
```

Màn hình không in gì; `output.txt` chứa kết quả:

```text
Are you nobody, too?
How dreary to be somebody!
```

Giờ chương trình dùng luồng xuất chuẩn cho kết quả thành công và luồng lỗi chuẩn cho lỗi.

## Tổng kết

Dự án đã đi qua các thao tác I/O thường gặp: đọc đối số dòng lệnh, đọc tệp, đọc biến môi trường, và ghi lỗi bằng `eprintln!`. Kết hợp với các chương trước, code được tổ chức tốt, lưu dữ liệu trong cấu trúc phù hợp, xử lý lỗi rõ ràng và có kiểm thử.

## Nguồn

- [The Rust Book](https://doc.rust-lang.org/book/ch12-06-writing-to-stderr-instead-of-stdout.html#redirecting-errors-to-standard-error)
- [The Rust Book](https://doc.rust-lang.org/book/ch12-06-writing-to-stderr-instead-of-stdout.html#checking-where-errors-are-written)
- [The Rust Book](https://doc.rust-lang.org/book/ch12-06-writing-to-stderr-instead-of-stdout.html#printing-errors-to-standard-error)
- [The Rust Book](https://doc.rust-lang.org/book/ch12-06-writing-to-stderr-instead-of-stdout.html#summary)
