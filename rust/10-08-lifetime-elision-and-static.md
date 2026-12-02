# Lifetime Elision and 'static

## Struct chứa tham chiếu

Struct có thể chứa tham chiếu, nhưng mọi tham chiếu trong định nghĩa phải có chú thích lifetime:

```rust
struct ImportantExcerpt<'a> {
  part: &'a str,
}

fn main() {
  let novel = String::from("Call me Ishmael. Some years ago...");
  let first_sentence = novel.split('.').next().unwrap();
  let i = ImportantExcerpt {
    part: first_sentence,
  };
}
```

Chú thích nghĩa là instance `ImportantExcerpt` không được sống lâu hơn tham chiếu trong trường `part`.

## Lifetime elision

Nhiều hàm dùng tham chiếu nhưng không cần chú thích lifetime, ví dụ `first_word`:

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
```

Compiler áp dụng **lifetime elision** (lược bỏ vòng đời) — một bộ quy tắc suy ra lifetime thay vì bắt lập trình viên viết ra.

Lifetime trên tham số gọi là **input lifetime** (vòng đời đầu vào); lifetime trên giá trị trả về gọi là **output lifetime** (vòng đời đầu ra). Ba quy tắc:

1. Mỗi tham số là tham chiếu nhận một lifetime riêng.
2. Nếu có đúng một input lifetime, lifetime đó được gán cho mọi output lifetime.
3. Nếu có nhiều input lifetime nhưng có `&self` hoặc `&mut self` (method), lifetime của `self` được gán cho mọi output lifetime.

Áp dụng cho `first_word`: quy tắc 1 gán `'a` cho `s`; quy tắc 2 gán `'a` cho kiểu trả về, thành `fn first_word<'a>(s: &'a str) -> &'a str`. Vì vậy không cần viết tay.

Với `longest(x: &str, y: &str) -> &str`, quy tắc 1 cho hai lifetime khác nhau, quy tắc 2 và 3 không áp dụng, nên compiler không suy ra được và báo lỗi. Đây chính là lý do phải chú thích thủ công.

## Method

Khi cài method cho struct có lifetime, khai báo lifetime sau `impl` và dùng sau tên struct:

```rust
impl<'a> ImportantExcerpt<'a> {
  fn level(&self) -> i32 {
    3
  }
}

impl<'a> ImportantExcerpt<'a> {
  fn announce_and_return_part(&self, announcement: &str) -> &str {
    println!("Attention please: {announcement}");
    self.part
  }
}
```

Trong method thứ hai, quy tắc 3 gán lifetime của `&self` cho giá trị trả về, nên không cần chú thích thêm.

## Lifetime `'static`

**Static lifetime** (vòng đời tĩnh) `'static` nghĩa là tham chiếu sống suốt chương trình. Mọi chuỗi ký tự cố định đều có lifetime này vì nội dung được gắn thẳng vào tệp thực thi:

```rust
let s: &'static str = "I have a static lifetime.";
```

Thông báo lỗi đôi khi gợi ý dùng `'static`. Trước khi làm vậy, hãy kiểm tra xem tham chiếu có thật sự cần sống suốt chương trình không. Phần lớn trường hợp, gợi ý này xuất hiện vì có tham chiếu treo hoặc các lifetime không khớp; cách sửa đúng là xử lý nguyên nhân, không phải gắn `'static`.

## Kết hợp generic, trait bound và lifetime

Cả ba loại tham số có thể xuất hiện trong cùng một chữ ký:

```rust
use std::fmt::Display;

fn longest_with_an_announcement<'a, T>(
  x: &'a str,
  y: &'a str,
  ann: T,
) -> &'a str
where
  T: Display,
{
  println!("Announcement! {ann}");
  if x.len() > y.len() { x } else { y }
}
```

Lifetime `'a` và tham số kiểu `T` nằm chung trong ngoặc nhọn sau tên hàm; ràng buộc `T: Display` đặt trong where clause.

## Nguồn

- [The Rust Book](https://doc.rust-lang.org/book/ch10-03-lifetime-syntax.html#in-struct-definitions)
- [The Rust Book](https://doc.rust-lang.org/book/ch10-03-lifetime-syntax.html#lifetime-elision)
- [The Rust Book](https://doc.rust-lang.org/book/ch10-03-lifetime-syntax.html#in-method-definitions)
- [The Rust Book](https://doc.rust-lang.org/book/ch10-03-lifetime-syntax.html#the-static-lifetime)
- [The Rust Book](https://doc.rust-lang.org/book/ch10-03-lifetime-syntax.html#generic-type-parameters-trait-bounds-and-lifetimes)
