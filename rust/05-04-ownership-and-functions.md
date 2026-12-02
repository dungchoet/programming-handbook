# Ownership and Functions

Truyền giá trị vào hàm cũng giống phép gán: kiểu không `Copy` bị move, kiểu `Copy` được chép. Trả về cũng vậy: giá trị trả về chuyển quyền sở hữu ra nơi gọi.

## Truyền vào hàm

```rust
fn main() {
  let text = String::from("hello");
  takes_ownership(text); // text được move vào hàm, từ đây không dùng được nữa

  let number = 5;
  makes_copy(number); // i32 là Copy nên number vẫn dùng được
  println!("{number}");
}

fn takes_ownership(some_string: String) {
  println!("{some_string}");
} // some_string ra khỏi phạm vi và bị drop, bộ nhớ được trả lại

fn makes_copy(some_integer: i32) {
  println!("{some_integer}");
}
```

Nếu dùng `text` sau lời gọi `takes_ownership`, compiler báo lỗi. Đây là kiểm tra tĩnh bảo vệ khỏi sai sót.

## Trả về từ hàm

Giá trị trả về chuyển quyền sở hữu từ hàm ra nơi gọi:

```rust
fn main() {
  let first = gives_ownership(); // nhận quyền sở hữu từ hàm

  let second = String::from("hello");
  let third = takes_and_gives_back(second); // second move vào, kết quả move ra third

  println!("{first} {third}");
}

fn gives_ownership() -> String {
  String::from("yours")
}

fn takes_and_gives_back(a_string: String) -> String {
  a_string
}
```

Quy tắc luôn như nhau: gán cho biến khác thì move; biến có dữ liệu trên heap ra khỏi phạm vi thì bị `drop`, trừ khi quyền sở hữu đã được move đi nơi khác.

## Trả về nhiều giá trị bằng tuple

Lấy quyền sở hữu rồi trả lại ở mọi hàm thì rườm rà. Nếu nơi gọi vẫn cần giá trị, hàm có thể trả nó về cùng kết quả, chẳng hạn trong một tuple:

```rust
fn main() {
  let original = String::from("hello");
  let (text, length) = measure(original);

  println!("Độ dài của '{text}' là {length}.");
}

fn measure(text: String) -> (String, usize) {
  let length = text.len(); // số byte
  (text, length)
}
```

Cách này vẫn phiền vì phải trả lại mọi thứ đã truyền vào. **Tham chiếu** giải quyết việc đó: cho hàm dùng giá trị mà không lấy quyền sở hữu.

## Nguồn

- [The Rust Book](https://doc.rust-lang.org/book/ch04-01-what-is-ownership.html#ownership-and-functions)
- [The Rust Book](https://doc.rust-lang.org/book/ch04-01-what-is-ownership.html#return-values-and-scope)
