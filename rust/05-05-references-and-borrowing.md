# References and Borrowing

Thay vì truyền quyền sở hữu vào hàm rồi nhận lại, ta có thể truyền **reference**.

## Tham chiếu là gì

Tham chiếu giống con trỏ ở chỗ là địa chỉ có thể lần theo để lấy dữ liệu, và dữ liệu đó thuộc về biến khác. Khác con trỏ ở chỗ tham chiếu được bảo đảm luôn trỏ tới một giá trị hợp lệ đúng kiểu trong suốt vòng đời của nó.

Dấu `&` tạo tham chiếu; toán tử ngược lại là **dereference** (giải tham chiếu) với dấu `*`.

```rust
fn main() {
  let s1 = String::from("hello");

  let len = calculate_length(&s1);

  println!("Độ dài của '{s1}' là {len}.");
}

fn calculate_length(s: &String) -> usize {
  s.len()
}
```

`s` là **immutable reference** (tham chiếu bất biến) tới `String`. Nhờ không giữ quyền sở hữu, khi `s` ra khỏi phạm vi thì `String` không bị drop; nơi gọi không phải trả giá trị về.

## Mượn

Tạo tham chiếu được gọi là **borrowing** (mượn). Giống mượn đồ ngoài đời: dùng xong phải trả, và không sở hữu món đồ đó.

## Không sửa được giá trị đang mượn

Biến mặc định bất biến thì tham chiếu cũng vậy. Không thể sửa giá trị qua một tham chiếu bất biến:

```rust
fn main() {
  let s = String::from("hello");

  change(&s);
}

fn change(some_string: &String) {
  some_string.push_str(", world");
}
```

Compiler báo lỗi E0596: `cannot borrow *some_string as mutable, as it is behind a & reference`. Muốn sửa qua tham chiếu thì phải dùng tham chiếu khả biến — xem [Mutable References](05-06-mutable-references.md).

## Nguồn

- [The Rust Book](https://doc.rust-lang.org/book/ch04-02-references-and-borrowing.html#references-and-borrowing)
