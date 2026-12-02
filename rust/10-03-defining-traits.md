# Defining Traits

**Trait** định nghĩa hành vi mà một kiểu có và có thể chia sẻ với kiểu khác. Trait tương tự interface ở nhiều ngôn ngữ: nó mô tả những method mà kiểu cài đặt phải có.

## Khai báo trait

Ví dụ, thư viện tổng hợp tin cần lấy bản tóm tắt từ nhiều loại nội dung. Ta định nghĩa trait `Summary` với một method:

```rust
pub trait Summary {
  fn summarize(&self) -> String;
}
```

Từ khóa `trait`, sau đó là tên trait. Bên trong ngoặc nhọn là các chữ ký method mô tả hành vi. Chữ ký kết thúc bằng dấu chấm phẩy thay vì thân hàm: mỗi kiểu cài đặt trait phải tự viết phần thân.

Một trait có thể có nhiều method, mỗi method một dòng và kết thúc bằng `;`.

## Cài trait cho một kiểu

Cài trait cho struct giống cài method thường, nhưng dùng thêm tên trait và từ khóa `for`:

```rust
pub struct NewsArticle {
  pub headline: String,
  pub location: String,
  pub author: String,
  pub content: String,
}

impl Summary for NewsArticle {
  fn summarize(&self) -> String {
    format!("{}, by {} ({})", self.headline, self.author, self.location)
  }
}

pub struct SocialPost {
  pub username: String,
  pub content: String,
  pub reply: bool,
  pub repost: bool,
}

impl Summary for SocialPost {
  fn summarize(&self) -> String {
    format!("{}: {}", self.username, self.content)
  }
}
```

Bên trong khối `impl`, thay dấu `;` bằng thân hàm cụ thể cho kiểu đó.

Khi dùng, phải đưa cả trait lẫn kiểu vào phạm vi:

```rust
use aggregator::{SocialPost, Summary};

fn main() {
  let post = SocialPost {
    username: String::from("horse_ebooks"),
    content: String::from("of course, as you probably already know, people"),
    reply: false,
    repost: false,
  };

  println!("1 new post: {}", post.summarize());
}
```

## Coherence và orphan rule

Chỉ được cài một trait cho một kiểu nếu trait hoặc kiểu (hoặc cả hai) thuộc crate hiện tại. Ví dụ, trong crate `aggregator`:

- Cài trait `Summary` (của crate) cho `Vec<T>` (của thư viện chuẩn): được, vì trait là của ta.
- Cài trait `Display` (thư viện chuẩn) cho `SocialPost` (của ta): được, vì kiểu là của ta.
- Cài `Display` cho `Vec<T>`: không được, vì cả hai đều của thư viện chuẩn.

Quy tắc này gọi là **coherence** (tính nhất quán), cụ thể là **orphan rule** (quy tắc mồ côi) — tên gọi xuất phát từ việc kiểu cha không có mặt trong crate. Nếu không có quy tắc, hai crate có thể cài cùng một trait cho cùng một kiểu và Rust không biết dùng bản nào.

## Nguồn

- [The Rust Book](https://doc.rust-lang.org/book/ch10-02-traits.html#defining-shared-behavior-with-traits)
- [The Rust Book](https://doc.rust-lang.org/book/ch10-02-traits.html#defining-a-trait)
- [The Rust Book](https://doc.rust-lang.org/book/ch10-02-traits.html#implementing-a-trait-on-a-type)
