# Adding Functionality with Test-Driven Development

Logic tìm kiếm đã nằm trong `src/lib.rs`, tách khỏi `main`, nên có thể gọi trực tiếp hàm với nhiều đầu vào và kiểm tra kết quả mà không cần chạy binary từ dòng lệnh.

Phần này cài đặt `search` theo quy trình **test-driven development** (TDD, phát triển hướng kiểm thử):

1. Viết một test thất bại, chạy để chắc chắn nó thất bại đúng lý do.
2. Viết hoặc sửa vừa đủ code để test mới chạy qua.
3. Tái cấu trúc code vừa thêm, giữ mọi test tiếp tục chạy qua.
4. Lặp lại từ bước 1.

TDD là một trong nhiều cách viết phần mềm, nhưng nó định hướng thiết kế code: viết test trước giúp giữ **test coverage** (độ bao phủ kiểm thử) cao trong suốt quá trình.

## Viết test thất bại

Thêm module `tests` với một test mô tả hành vi mong muốn: nhận query và văn bản, chỉ trả về những dòng chứa query.

```rust
pub fn search<'a>(query: &str, contents: &'a str) -> Vec<&'a str> {
  unimplemented!();
}

#[cfg(test)]
mod tests {
  use super::*;

  #[test]
  fn one_result() {
    let query = "duct";
    let contents = "\
Rust:
safe, fast, productive.
Pick three.";

    assert_eq!(vec!["safe, fast, productive."], search(query, contents));
  }
}
```

Dấu `\` ngay sau dấu nháy mở cho Rust biết không thêm ký tự xuống dòng ở đầu chuỗi. Test hiện thất bại vì `unimplemented!` panic. Theo TDD, bước kế là thêm vừa đủ code để test biên dịch được và thất bại vì lý do đúng — trả về vector rỗng:

```rust
pub fn search<'a>(query: &str, contents: &'a str) -> Vec<&'a str> {
  vec![]
}
```

## Vì sao cần vòng đời `'a`

Chữ ký hàm khai báo `'a` và gắn nó với `contents` cùng giá trị trả về. Điều này nói với compiler rằng vector trả về chứa các string slice mượn từ `contents`, không phải từ `query`. Dữ liệu mà slice trỏ tới phải còn sống chừng nào slice còn dùng; nếu compiler hiểu nhầm là mượn `query`, phần kiểm tra an toàn sẽ sai.

Nếu bỏ chú thích vòng đời, compiler báo lỗi:

```console
error[E0106]: missing lifetime specifier
 --> src/lib.rs:1:51
  |
1 | pub fn search(query: &str, contents: &str) -> Vec<&str> {
  |                ----          ----         ^ expected named lifetime parameter
  |
  = help: this function's return type contains a borrowed value, but the signature does not say whether it is borrowed from `query` or `contents`
```

Gợi ý của compiler đề nghị gắn cùng một vòng đời cho mọi tham số và kiểu trả về, nhưng như vậy là sai: chỉ `contents` chứa toàn bộ văn bản được cắt ra, nên chỉ nó cần gắn với giá trị trả về.

## Viết code để test chạy qua

Hàm `search` cần làm bốn việc: duyệt từng dòng của `contents`, kiểm tra dòng có chứa `query`, thêm dòng khớp vào danh sách kết quả, rồi trả danh sách đó.

### Duyệt từng dòng

Chuỗi có method `lines` trả về iterator trên các dòng:

```rust
pub fn search<'a>(query: &str, contents: &'a str) -> Vec<&'a str> {
  for line in contents.lines() {
    // xử lý dòng này
  }
}
```

### Kiểm tra dòng chứa query

Chuỗi cũng có method `contains`:

```rust
for line in contents.lines() {
  if line.contains(query) {
    // xử lý dòng này
  }
}
```

### Lưu các dòng khớp

Tạo vector khả biến trước vòng lặp, `push` dòng khớp vào, rồi trả vector:

```rust
pub fn search<'a>(query: &str, contents: &'a str) -> Vec<&'a str> {
  let mut results = Vec::new();

  for line in contents.lines() {
    if line.contains(query) {
      results.push(line);
    }
  }

  results
}
```

Chạy test:

```console
$ cargo test
running 1 test
test tests::one_result ... ok

test result: ok. 1 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out
```

Có thể tiếp tục tái cấu trúc `search` khi test vẫn chạy qua. Code hiện tại chưa dùng thế mạnh của iterator; chương 13 sẽ quay lại ví dụ này và viết gọn hơn bằng `filter` và `collect`.

Chương trình đã chạy được. Thử với một từ chỉ khớp một dòng:

```console
$ cargo run -- frog poem.txt
How public, like a frog
```

Với từ khớp nhiều dòng:

```console
$ cargo run -- body poem.txt
I'm nobody! Who are you?
Are you nobody, too?
How dreary to be somebody!
```

Và với từ không có trong bài thơ, chương trình không in gì:

```console
$ cargo run -- monomorphization poem.txt
```

## Nguồn

- [The Rust Book](https://doc.rust-lang.org/book/ch12-04-testing-the-librarys-functionality.html#adding-functionality-with-test-driven-development)
- [The Rust Book](https://doc.rust-lang.org/book/ch12-04-testing-the-librarys-functionality.html#writing-a-failing-test)
- [The Rust Book](https://doc.rust-lang.org/book/ch12-04-testing-the-librarys-functionality.html#writing-code-to-pass-the-test)
