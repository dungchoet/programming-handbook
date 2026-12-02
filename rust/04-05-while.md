# While (trong khi)

`while` (trong khi) kiểm tra **condition** (điều kiện) trước mỗi lần lặp và chạy thân vòng lặp khi điều kiện còn đúng:

```rust
fn main() {
  let mut number = 3;

  while number != 0 {
    println!("{number}!");

    number -= 1;
  }

  println!("LIFTOFF!!!");
}
```

`while` gọn hơn và ít lồng nhau hơn cách dùng `loop` + `if` + `else` + `break`. Khi điều kiện sai ngay từ đầu, thân vòng lặp không chạy lần nào.

Khi duyệt collection, [For](04-06-for.md) thường an toàn và gọn hơn `while` + index.

## Nguồn

- [The Rust Book, mục "Streamlining Conditional Loops with while"](https://doc.rust-lang.org/book/ch03-05-control-flow.html#streamlining-conditional-loops-with-while)
