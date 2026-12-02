# Break và Continue (thoát và bỏ qua)

`break` và `continue` điều khiển vòng lặp từ bên trong thân vòng lặp. Cả hai dùng được với `loop`, `while` và `for`.

## Break

`break` (thoát vòng lặp) thoát ngay vòng lặp hiện tại. Với `loop`, `break` có thể mang theo giá trị trả ra ngoài:

```rust
fn main() {
  let mut counter = 0;

  let result = loop {
    counter += 1;

    if counter == 10 {
      break counter * 2;
    }
  };

  println!("The result is {result}"); // 20
}
```

Đây là cách `loop` trả về một giá trị. `break` chỉ thoát vòng lặp hiện tại; `return` luôn thoát khỏi hàm.

## Continue

`continue` (bỏ qua phần còn lại) bỏ qua phần còn lại của **iteration** (lần lặp) hiện tại và chuyển sang lần lặp kế tiếp:

```rust
fn main() {
  let mut number = 0;

  loop {
    number += 1;

    if number % 2 == 0 {
      continue;
    }

    if number > 5 {
      break;
    }

    println!("{number}"); // 1 3 5
  }
}
```

Khi `number` chẵn, `continue` bỏ qua `println!` và quay lại đầu vòng lặp. Vòng lặp dừng khi `number` vượt quá `5`.

## Nguồn

- [The Rust Book, mục "Returning Values from Loops"](https://doc.rust-lang.org/book/ch03-05-control-flow.html#returning-values-from-loops)
