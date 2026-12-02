# Strings

Rust chỉ có một kiểu **string** (chuỗi) trong ngôn ngữ lõi: **string slice** (lát cắt chuỗi) `str`, thường gặp ở dạng mượn `&str`. Còn `String` do thư viện chuẩn cung cấp: kiểu chuỗi **có thể tăng kích thước, khả biến, sở hữu dữ liệu** và mã hóa UTF-8. Cả `String` và `&str` đều là UTF-8.

`String` thực chất là **wrapper** (lớp bọc) quanh `Vec<u8>` với các bảo đảm và ràng buộc thêm, nên nhiều thao tác giống vector.

## Tạo String

```rust
let mut s = String::new(); // rỗng
```

Từ dữ liệu có sẵn:

```rust
let data = "initial contents";

let s = data.to_string();
let s = "initial contents".to_string();
let s = String::from("initial contents");
```

`to_string` dùng được với mọi kiểu cài đặt trait `Display`, bao gồm string literal. `String::from` và `to_string` làm việc tương đương; chọn cách nào là tùy phong cách.

Vì UTF-8, `String` chứa được văn bản của mọi ngôn ngữ miễn là dữ liệu được mã hóa hợp lệ.

## Thêm dữ liệu

`push_str` nối một string slice vào cuối:

```rust
let mut s = String::from("foo");
s.push_str("bar"); // foobar
```

`push_str` nhận `&str` chứ không lấy quyền sở hữu, nên biến nguồn vẫn dùng được:

```rust
let mut s1 = String::from("foo");
let s2 = "bar";
s1.push_str(s2);
println!("s2 is {s2}"); // hợp lệ
```

`push` thêm một ký tự:

```rust
let mut s = String::from("lo");
s.push('l'); // lol
```

## Nối chuỗi

**Concatenation** (phép nối) là ghép nhiều chuỗi thành một. Dùng toán tử `+`:

```rust
let s1 = String::from("Hello, ");
let s2 = String::from("world!");
let s3 = s1 + &s2; // s1 bị move, không dùng lại được
```

Toán tử `+` gọi method `add` có dạng `fn add(self, s: &str) -> String`:

- `s1` bị move vì `self` không có `&`.
- `s2` được truyền bằng tham chiếu, nên vẫn dùng được.
- `&String` được compiler chuyển thành `&str` nhờ **deref coercion** (ép giải tham chiếu tự động).

Nối nhiều chuỗi bằng `+` sẽ khó đọc:

```rust
let s = s1 + "-" + &s2 + "-" + &s3;
```

Dùng macro `format!` gọn hơn; nó trả về `String` và không lấy quyền sở hữu tham số:

```rust
let s = format!("{s1}-{s2}-{s3}"); // tic-tac-toe
```

## Nguồn

- [The Rust Book](https://doc.rust-lang.org/book/ch08-02-strings.html#creating-a-new-string)
- [The Rust Book](https://doc.rust-lang.org/book/ch08-02-strings.html#updating-a-string)
