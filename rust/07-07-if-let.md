# If Let

**If let** kết hợp `if` và `let` thành cách ngắn gọn để xử lý giá trị khớp một pattern, bỏ qua các pattern còn lại.

Xét `match` chỉ quan tâm variant `Some`:

```rust
let config_max = Some(3u8);
match config_max {
  Some(max) => println!("The maximum is configured to be {max}"),
  _ => (),
}
```

Arm `_ => ()` là mã rườm rà chỉ để thỏa yêu cầu exhaustive. Viết lại bằng `if let`:

```rust
let config_max = Some(3u8);
if let Some(max) = config_max {
  println!("The maximum is configured to be {max}");
}
```

Cú pháp gồm pattern, dấu `=` và biểu thức. Nó hoạt động như `match` với pattern là arm đầu tiên: nếu khớp, biến `max` ràng buộc giá trị bên trong `Some`, và khối code chạy. Nếu không khớp, khối bị bỏ qua.

`if let` ít gõ hơn, ít thụt lề hơn, nhưng mất kiểm tra exhaustive của `match`. Có thể xem `if let` là **syntactic sugar** (đường cú pháp) cho `match` xử lý một pattern rồi bỏ qua phần còn lại.

## Thêm else

`if let` dùng được với `else`; khối `else` tương đương arm `_` của `match`:

```rust
let coin = Coin::Penny;
let mut count = 0;

if let Coin::Quarter(state) = coin {
  println!("State quarter from {state:?}!");
} else {
  count += 1;
}
```

Với `Coin` ở [Patterns That Bind to Values](07-04-patterns-that-bind-values.md), đoạn code đếm các đồng không phải quarter và in tiểu bang của quarter.

Chọn `match` hay `if let` tùy tình huống: `match` khi cần xử lý đủ mọi trường hợp, `if let` khi chỉ quan tâm một trường hợp và chấp nhận bỏ qua phần còn lại.

## Nguồn

- [The Rust Book](https://doc.rust-lang.org/book/ch06-03-if-let.html#concise-control-flow-with-if-let-and-letelse)
