# String Slices as Parameters

Biết rằng slice lấy được từ cả `String` lẫn chuỗi ký tự cố định, ta cải thiện được chữ ký hàm.

## String literal là một slice

Chuỗi ký tự cố định không nằm trong `String`; nó là một slice trỏ tới một vị trí trong tệp thực thi:

```rust
let s = "Hello, world!";
```

Kiểu của `s` là `&str`. Đó cũng là lý do string literal không sửa được: `&str` là tham chiếu bất biến.

## Nhận `&str` thay vì `&String`

Hàm nhận `&String` chỉ dùng được với `String`. Đổi tham số thành `&str` thì dùng được với cả `&String`, slice của `String` và string literal:

```rust
fn first_word(s: &str) -> &str {
  let bytes = s.as_bytes();

  for (i, &item) in bytes.iter().enumerate() {
    if item == b' ' {
      return &s[0..i];
    }
  }

  &s[..]
}

fn main() {
  let my_string = String::from("hello world");

  let word = first_word(&my_string[0..6]);
  let word = first_word(&my_string[..]);
  let word = first_word(&my_string);

  let my_string_literal = "hello world";

  let word = first_word(&my_string_literal[0..6]);
  let word = first_word(&my_string_literal[..]);
  let word = first_word(my_string_literal);
}
```

Truyền `&String` cho tham số `&str` được là nhờ **deref coercion** (ép giải tham chiếu tự động). Nhờ vậy API tổng quát hơn mà không mất chức năng nào.

## Các slice khác

Slice không chỉ dành cho chuỗi. Mảng cũng cắt được:

```rust
fn main() {
  let a = [1, 2, 3, 4, 5];

  let slice = &a[1..3];

  assert_eq!(slice, &[2, 3]);
}
```

Slice này có kiểu `&[i32]`, hoạt động giống string slice: lưu tham chiếu tới phần tử đầu và độ dài. Cách dùng tương tự áp dụng cho các collection khác, như [Vectors](09-01-vectors.md).

## Tóm lại

Ownership, borrowing và slice cùng bảo đảm an toàn bộ nhớ lúc biên dịch. Rust vẫn cho kiểm soát bộ nhớ như ngôn ngữ hệ thống khác, nhưng chủ sở hữu tự dọn dữ liệu khi ra khỏi phạm vi, nên không phải viết thêm code giải phóng và gỡ lỗi cho việc đó.

## Nguồn

- [The Rust Book](https://doc.rust-lang.org/book/ch04-03-slices.html#string-literals-as-slices)
- [The Rust Book](https://doc.rust-lang.org/book/ch04-03-slices.html#string-slices-as-parameters)
- [The Rust Book](https://doc.rust-lang.org/book/ch04-03-slices.html#other-slices)
- [The Rust Book](https://doc.rust-lang.org/book/ch04-03-slices.html#summary)
