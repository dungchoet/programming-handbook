# Let Else

Một mẫu code hay gặp: tính toán khi giá trị có mặt, còn không thì trả về giá trị mặc định hoặc thoát sớm. Dùng `if let` lồng nhau hoặc gán kết quả của `if let` thường làm luồng code khó theo dõi.

Ví dụ, muốn lấy `state` ra khỏi `Coin::Quarter` và trả `None` nếu đồng xu không phải quarter. `Coin` và `UsState` như ở [Patterns That Bind to Values](07-04-patterns-that-bind-values.md); giả sử `UsState` có method `existed_in` kiểm tra tiểu bang đã tồn tại vào một năm nhất định:

```rust
fn describe_state_quarter(coin: Coin) -> Option<String> {
  let state = if let Coin::Quarter(state) = coin {
    state
  } else {
    return None;
  };

  if state.existed_in(1900) {
    Some(format!("{state:?} is pretty old, for America!"))
  } else {
    Some(format!("{state:?} is relatively new."))
  }
}
```

`let...else` viết gọn trường hợp này:

```rust
fn describe_state_quarter(coin: Coin) -> Option<String> {
  let Coin::Quarter(state) = coin else {
    return None;
  };

  if state.existed_in(1900) {
    Some(format!("{state:?} is pretty old, for America!"))
  } else {
    Some(format!("{state:?} is relatively new."))
  }
}
```

Cú pháp gồm pattern bên trái, `=`, biểu thức bên phải, rồi `else`. Khác `if let`, nó không có nhánh `if`, chỉ có nhánh `else`:

- Pattern khớp: giá trị được ràng buộc vào biến ở phạm vi bên ngoài, và code tiếp tục.
- Pattern không khớp: chương trình đi vào khối `else`, khối này **bắt buộc** phải thoát khỏi hàm (bằng `return`, `break`, `continue` hoặc panic).

Nhờ vậy thân hàm chính chạy theo **happy path** (luồng thuận lợi) mà không phải lồng điều kiện hay tách luồng phức tạp. `let...else` là lựa chọn bổ sung bên cạnh `match` và `if let` khi xử lý enum.

## Nguồn

- [The Rust Book](https://doc.rust-lang.org/book/ch06-03-if-let.html#staying-on-the-happy-path-with-letelse)
