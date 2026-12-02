# Returning impl Trait

`impl Trait` cũng dùng được ở vị trí kiểu trả về, nghĩa là hàm trả một kiểu nào đó cài trait, mà không cần nêu tên kiểu cụ thể:

```rust
fn returns_summarizable() -> impl Summary {
  SocialPost {
    username: String::from("horse_ebooks"),
    content: String::from("of course, as you probably already know, people"),
    reply: false,
    repost: false,
  }
}
```

Người gọi chỉ cần biết giá trị trả về cài `Summary`, không cần biết đó là `SocialPost`.

Cách này đặc biệt hữu ích với closure và iterator ở chương sau: chúng tạo ra những kiểu mà chỉ compiler biết, hoặc tên kiểu rất dài. `impl Iterator` cho phép nêu gọn "trả về một iterator" mà không phải viết hết kiểu.

## Chỉ một kiểu cụ thể

`impl Trait` chỉ dùng được khi hàm trả về đúng một kiểu cụ thể. Hàm sau không biên dịch vì có lúc trả `NewsArticle`, lúc trả `SocialPost`:

```rust
fn returns_summarizable(switch: bool) -> impl Summary {
  if switch {
    NewsArticle { /* ... */ }
  } else {
    SocialPost { /* ... */ }
  }
}
```

Muốn trả nhiều kiểu như vậy phải dùng trait object, sẽ học ở chương về trait object.

## Cài method có điều kiện

Có thể cài method cho `Pair<T>` chỉ khi `T` thỏa một số trait. Khối `impl` có ràng buộc:

```rust
use std::fmt::Display;

struct Pair<T> {
  x: T,
  y: T,
}

impl<T> Pair<T> {
  fn new(x: T, y: T) -> Self {
    Self { x, y }
  }
}

impl<T: Display + PartialOrd> Pair<T> {
  fn cmp_display(&self) {
    if self.x >= self.y {
      println!("The largest member is x = {}", self.x);
    } else {
      println!("The largest member is y = {}", self.y);
    }
  }
}
```

Mọi `Pair<T>` đều có `new`; chỉ `Pair<T>` với `T` hiển thị và so sánh được mới có `cmp_display`.

## Blanket implementation

Có thể cài một trait cho mọi kiểu thỏa trait khác. Cách này gọi là **blanket implementation** (cài đặt phủ rộng), được dùng nhiều trong thư viện chuẩn:

```rust
impl<T: Display> ToString for T {
  // --snip--
}
```

Nhờ vậy, mọi kiểu cài `Display` đều có method `to_string`, ví dụ `3.to_string()`.

## Nguồn

- [The Rust Book](https://doc.rust-lang.org/book/ch10-02-traits.html#returning-types-that-implement-traits)
- [The Rust Book](https://doc.rust-lang.org/book/ch10-02-traits.html#using-trait-bounds-to-conditionally-implement-methods)
