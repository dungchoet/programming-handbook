# Default Implementations

Trait có thể cung cấp **default implementation** (cài đặt mặc định) cho một hoặc toàn bộ method. Kiểu cài đặt trait có thể giữ nguyên hoặc ghi đè hành vi mặc định đó.

## Method có thân mặc định

Thay vì chỉ khai báo chữ ký, viết luôn thân hàm trong trait:

```rust
pub trait Summary {
  fn summarize(&self) -> String {
    String::from("(Read more...)")
  }
}

pub struct NewsArticle {
  pub headline: String,
  pub location: String,
  pub author: String,
  pub content: String,
}

impl Summary for NewsArticle {}
```

Khối `impl Summary for NewsArticle {}` để trống nghĩa là dùng nguyên cài đặt mặc định. Vẫn có thể gọi `article.summarize()` và nhận `"(Read more...)"`.

Kiểu khác có thể ghi đè bằng cách tự viết thân hàm, cú pháp giống hệt khi cài method không có mặc định:

```rust
impl Summary for SocialPost {
  fn summarize(&self) -> String {
    format!("{}: {}", self.username, self.content)
  }
}
```

## Mặc định gọi method bắt buộc

Cài đặt mặc định có thể gọi các method khác trong cùng trait, kể cả method không có mặc định. Nhờ vậy, trait chỉ bắt buộc cài một phần nhỏ nhưng vẫn cung cấp nhiều chức năng:

```rust
pub trait Summary {
  fn summarize_author(&self) -> String;

  fn summarize(&self) -> String {
    format!("(Read more from {}...)", self.summarize_author())
  }
}

impl Summary for SocialPost {
  fn summarize_author(&self) -> String {
    format!("@{}", self.username)
  }
}
```

Kiểu `SocialPost` chỉ cần cài `summarize_author`; method `summarize` được thừa hưởng từ trait và tự gọi method vừa cài.

Lưu ý: không thể gọi cài đặt mặc định từ bên trong một cài đặt ghi đè cùng method.

## Nguồn

- [The Rust Book](https://doc.rust-lang.org/book/ch10-02-traits.html#using-default-implementations)
