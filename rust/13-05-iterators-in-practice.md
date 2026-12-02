# Iterators in Practice

Iterator không chỉ dùng để duyệt collection; nó còn giúp cấu trúc code gọn hơn và tránh sao chép không cần thiết. Ví dụ sau xây dựng cấu hình chương trình từ tham số dòng lệnh.

## Nhận iterator thay vì slice

Cách cũ nhận `&[String]`, phải đánh chỉ số và `clone` từng chuỗi để cấu hình sở hữu dữ liệu. Cách mới nhận quyền sở hữu iterator:

```rust
struct Config {
  query: String,
  file_path: String,
  ignore_case: bool,
}

impl Config {
  fn build(mut args: impl Iterator<Item = String>) -> Result<Config, &'static str> {
    args.next(); // bỏ qua tên chương trình

    let query = match args.next() {
      Some(arg) => arg,
      None => return Err("Didn't get a query string"),
    };

    let file_path = match args.next() {
      Some(arg) => arg,
      None => return Err("Didn't get a file path"),
    };

    let ignore_case = std::env::var("IGNORE_CASE").is_ok();

    Ok(Config {
      query,
      file_path,
      ignore_case,
    })
  }
}
```

`impl Iterator<Item = String>` nghĩa là tham số nhận bất kỳ iterator nào trả về `String`. Tham số phải khai báo `mut` vì `next` thay đổi trạng thái iterator. Vì hàm sở hữu iterator, các giá trị `String` có thể được move thẳng vào `Config`, không cần `clone`.

Gọi hàm với iterator từ môi trường:

```rust
let config = Config::build(std::env::args());
```

`env::args()` trả về iterator; giá trị đầu tiên là tên chương trình nên được bỏ qua bằng một lần `next`.

## Viết hàm tìm kiếm bằng adapter

Cách viết vòng lặp truyền thống:

```rust
fn search<'a>(query: &str, contents: &'a str) -> Vec<&'a str> {
  let mut results = Vec::new();

  for line in contents.lines() {
    if line.contains(query) {
      results.push(line);
    }
  }

  results
}
```

Dùng iterator adapter:

```rust
fn search<'a>(query: &str, contents: &'a str) -> Vec<&'a str> {
  contents
    .lines()
    .filter(|line| line.contains(query))
    .collect()
}
```

Không còn vector trung gian và trạng thái khả biến. Cách viết này cũng dễ mở rộng để tìm kiếm song song sau này, vì không phải quản lý truy cập đồng thời vào vector kết quả.

Có thể bỏ `collect` và đổi kiểu trả về thành `impl Iterator<Item = &'a str>` để trả chính iterator. Khi đó kết quả được xử lý dần theo kiểu lazy: dòng khớp đầu tiên có thể được dùng ngay, không phải chờ quét xong toàn bộ tệp.

## Chọn vòng lặp hay iterator

Hầu hết lập trình viên Rust chọn iterator khi đã quen. Ban đầu có thể khó hơn, nhưng sau khi nắm các adapter, code tập trung vào mục tiêu cấp cao thay vì chi tiết vòng lặp và vector trung gian. Điều kiện lọc, phép biến đổi hiện rõ ngay trong chuỗi method.

Về hiệu năng, hai cách gần như tương đương; xem ghi chú tiếp theo.

## Nguồn

- [The Rust Book](https://doc.rust-lang.org/book/ch13-03-improving-our-io-project.html#improving-our-io-project)
- [The Rust Book](https://doc.rust-lang.org/book/ch13-03-improving-our-io-project.html#removing-a-clone-using-an-iterator)
- [The Rust Book](https://doc.rust-lang.org/book/ch13-03-improving-our-io-project.html#using-the-returned-iterator-directly)
- [The Rust Book](https://doc.rust-lang.org/book/ch13-03-improving-our-io-project.html#using-iterator-trait-methods)
- [The Rust Book](https://doc.rust-lang.org/book/ch13-03-improving-our-io-project.html#clarifying-code-with-iterator-adapters)
- [The Rust Book](https://doc.rust-lang.org/book/ch13-03-improving-our-io-project.html#choosing-between-loops-and-iterators)
