# Closures

**Closure** là một **anonymous function** (hàm ẩn danh) có thể lưu trong biến hoặc truyền làm đối số. Khác với hàm thường, closure có thể **capture** (nắm giữ) giá trị từ môi trường nơi nó được định nghĩa.

## Cú pháp

Ví dụ, một cửa hàng áo thun tặng áo cho người trong danh sách. Nếu người được chọn có màu yêu thích thì tặng màu đó; nếu không, tặng màu còn nhiều nhất:

```rust
#[derive(Debug, PartialEq, Copy, Clone)]
enum ShirtColor {
  Red,
  Blue,
}

struct Inventory {
  shirts: Vec<ShirtColor>,
}

impl Inventory {
  fn giveaway(&self, user_preference: Option<ShirtColor>) -> ShirtColor {
    user_preference.unwrap_or_else(|| self.most_stocked())
  }

  fn most_stocked(&self) -> ShirtColor {
    // --snip--
  }
}
```

Biểu thức `|| self.most_stocked()` là closure. Hai dấu gạch đứng `||` đánh dấu danh sách tham số; ở đây closure không nhận tham số nào. Thân closure gọi `self.most_stocked()`, tức là closure đã mượn `self` từ môi trường xung quanh. Hàm thường không làm được điều này.

`unwrap_or_else` sẽ gọi closure chỉ khi `Option` là `None`; nếu là `Some`, nó trả giá trị bên trong mà không gọi closure.

## Suy luận kiểu

Không giống hàm `fn`, closure thường không cần chú thích kiểu tham số và kiểu trả về. Compiler suy ra từ cách closure được dùng:

```rust
fn add_one_v1(x: u32) -> u32 { x + 1 }
let add_one_v2 = |x: u32| -> u32 { x + 1 };
let add_one_v3 = |x| { x + 1 };
let add_one_v4 = |x| x + 1;
```

Bốn dòng trên tương đương. Dấu ngoặc nhọn có thể bỏ khi thân closure chỉ có một biểu thức.

Tuy nhiên, kiểu được suy ra sẽ bị "khóa" vào closure sau lần gọi đầu tiên:

```rust
let example_closure = |x| x;

let s = example_closure(String::from("hello"));
let n = example_closure(5);
```

Lần gọi đầu khiến compiler suy ra `x` là `String`; lần gọi sau với số nguyên gây lỗi E0308 `expected String, found integer`. Mỗi closure chỉ có một kiểu cụ thể cho tham số và giá trị trả về.

## Nguồn

- [The Rust Book](https://doc.rust-lang.org/book/ch13-01-closures.html#closures)
- [The Rust Book](https://doc.rust-lang.org/book/ch13-01-closures.html#capturing-the-environment)
- [The Rust Book](https://doc.rust-lang.org/book/ch13-01-closures.html#inferring-and-annotating-closure-types)
