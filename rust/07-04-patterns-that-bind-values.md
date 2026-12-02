# Patterns That Bind to Values

Arm của `match` không chỉ so khớp; nó còn có thể **bind** (ràng buộc) biến vào phần dữ liệu bên trong giá trị khớp. Đây là cách lấy dữ liệu ra khỏi variant của enum.

Giả sử variant `Quarter` mang thêm tiểu bang:

```rust
#[derive(Debug)]
enum UsState {
  Alabama,
  Alaska,
  // --snip--
}

enum Coin {
  Penny,
  Nickel,
  Dime,
  Quarter(UsState),
}
```

Pattern `Coin::Quarter(state)` khớp với mọi `Quarter` và ràng buộc `state` với giá trị `UsState` bên trong:

```rust
fn value_in_cents(coin: Coin) -> u8 {
  match coin {
    Coin::Penny => 1,
    Coin::Nickel => 5,
    Coin::Dime => 10,
    Coin::Quarter(state) => {
      println!("State quarter from {state:?}!");
      25
    }
  }
}
```

Gọi `value_in_cents(Coin::Quarter(UsState::Alaska))` thì ở arm cuối, `state` nhận `UsState::Alaska`.

## Match với Option<T>

Cùng cách đó dùng được với `Option<T>`:

```rust
fn plus_one(x: Option<i32>) -> Option<i32> {
  match x {
    None => None,
    Some(i) => Some(i + 1),
  }
}

fn main() {
  let five = Some(5);
  let six = plus_one(five); // Some(6)
  let none = plus_one(None); // None
}
```

Với `plus_one(Some(5))`, giá trị `Some(5)` không khớp `None`, nên xét arm tiếp theo. `Some(5)` khớp `Some(i)`, biến `i` nhận `5`, code tạo `Some(6)`.

Với `plus_one(None)`, arm đầu khớp ngay và trả `None`; các arm sau không được xét.

Match enum, ràng buộc biến vào dữ liệu bên trong rồi xử lý là mẫu code rất thường gặp trong Rust.

## Nguồn

- [The Rust Book](https://doc.rust-lang.org/book/ch06-02-match.html#patterns-that-bind-to-values)
- [The Rust Book](https://doc.rust-lang.org/book/ch06-02-match.html#the-optiont-match-pattern)
