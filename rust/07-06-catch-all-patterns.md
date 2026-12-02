# Catch-All Patterns

Có thể xử lý riêng vài giá trị cụ thể và dùng một hành động chung cho mọi giá trị còn lại. Ví dụ trò chơi: đổ được `3` thì nhận mũ, `7` thì mất mũ, còn lại thì di chuyển số ô bằng giá trị đổ:

```rust
fn main() {
  let dice_roll = 9;
  match dice_roll {
    3 => add_fancy_hat(),
    7 => remove_fancy_hat(),
    other => move_player(other),
  }
}

fn add_fancy_hat() {}
fn remove_fancy_hat() {}
fn move_player(num_spaces: u8) {}
```

Arm cuối dùng biến `other`, gọi là **catch-all pattern** (pattern bắt tất cả): nó khớp mọi giá trị chưa được liệt kê và ràng buộc giá trị đó vào `other`. Nhờ vậy `match` vẫn exhaustive dù không liệt kê hết các số `u8`.

Catch-all phải đặt cuối vì các pattern được xét theo thứ tự. Đặt nó sớm hơn thì các arm sau không bao giờ chạy, và Rust sẽ cảnh báo nếu có arm nằm sau catch-all.

## Dùng dấu gạch dưới

Nếu không cần dùng giá trị bắt được, dùng `_` — **wildcard pattern** (pattern ký tự đại diện), còn gọi là **placeholder** (ký tự giữ chỗ). `_` khớp mọi giá trị nhưng không ràng buộc, nên không gây cảnh báo biến không dùng:

```rust
match dice_roll {
  3 => add_fancy_hat(),
  7 => remove_fancy_hat(),
  _ => reroll(),
}
```

Muốn mọi giá trị khác không làm gì, dùng unit `()`:

```rust
match dice_roll {
  3 => add_fancy_hat(),
  7 => remove_fancy_hat(),
  _ => (),
}
```

## Nguồn

- [The Rust Book](https://doc.rust-lang.org/book/ch06-02-match.html#catch-all-patterns-and-the-_-placeholder)
