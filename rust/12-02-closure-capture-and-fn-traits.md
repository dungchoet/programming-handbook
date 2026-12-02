# Closure Capture and Fn Traits

Closure có thể lấy giá trị từ **environment** (môi trường) theo ba cách, tương ứng ba cách hàm nhận tham số: mượn bất biến, mượn khả biến, hoặc lấy quyền sở hữu. Closure tự chọn cách phù hợp dựa trên thân hàm.

## Mượn bất biến

```rust
fn main() {
  let list = vec![1, 2, 3];
  println!("Before defining closure: {list:?}");

  let only_borrows = || println!("From closure: {list:?}");

  println!("Before calling closure: {list:?}");
  only_borrows();
  println!("After calling closure: {list:?}");
}
```

Closure chỉ đọc `list` nên mượn bất biến. Vì có thể có nhiều tham chiếu bất biến cùng lúc, `list` vẫn dùng được trước, trong và sau khi closure chạy.

## Mượn khả biến

Nếu thân closure thay đổi `list`, closure mượn khả biến:

```rust
fn main() {
  let mut list = vec![1, 2, 3];
  println!("Before defining closure: {list:?}");

  let mut borrows_mutably = || list.push(7);

  borrows_mutably();
  println!("After calling closure: {list:?}");
}
```

Khi closure đang mượn khả biến, không được có tham chiếu nào khác tới `list`. Vì vậy không thể đặt `println!` giữa lúc định nghĩa và lúc gọi closure.

## Ép lấy quyền sở hữu bằng `move`

Thêm từ khóa `move` trước danh sách tham số để closure lấy quyền sở hữu các giá trị nó dùng:

```rust
use std::thread;

fn main() {
  let list = vec![1, 2, 3];
  println!("Before defining closure: {list:?}");

  thread::spawn(move || println!("From thread: {list:?}"))
    .join()
    .unwrap();
}
```

Cách này đặc biệt cần khi truyền closure cho thread mới. Nếu thread chính giữ quyền sở hữu `list` và drop nó trước khi thread mới chạy xong, tham chiếu trong thread sẽ không còn hợp lệ. `move` chuyển `list` vào closure để thread mới sở hữu dữ liệu.

## Ba trait `Fn`

Cách closure xử lý giá trị đã capture quyết định nó cài trait nào. Có ba trait, được cài theo kiểu cộng dồn:

- `FnOnce`: closure gọi được một lần. Mọi closure đều cài trait này. Closure đưa giá trị ra khỏi thân hàm chỉ cài `FnOnce`.
- `FnMut`: closure không đưa giá trị ra ngoài nhưng có thể thay đổi giá trị đã capture. Gọi được nhiều lần.
- `Fn`: closure không đưa giá trị ra ngoài và không thay đổi giá trị đã capture, hoặc không capture gì. Gọi được nhiều lần.

Ví dụ, `unwrap_or_else` nhận closure `FnOnce` vì nó gọi closure nhiều nhất một lần:

```rust
impl<T> Option<T> {
  pub fn unwrap_or_else<F>(self, f: F) -> T
  where
    F: FnOnce() -> T
  {
    match self {
      Some(x) => x,
      None => f(),
    }
  }
}
```

Ngược lại, `sort_by_key` cần `FnMut` vì gọi closure cho từng phần tử:

```rust
list.sort_by_key(|r| r.width);
```

Nếu closure đưa một `String` ra khỏi môi trường bằng cách push vào vector khác, nó chỉ cài `FnOnce` và không dùng được với `sort_by_key`; compiler báo lỗi E0507. Cách sửa là thay đổi thân closure để không move giá trị ra ngoài, ví dụ dùng một biến đếm và tăng nó lên.

## Nguồn

- [The Rust Book](https://doc.rust-lang.org/book/ch13-01-closures.html#capturing-references-or-moving-ownership)
- [The Rust Book](https://doc.rust-lang.org/book/ch13-01-closures.html#moving-captured-values-out-of-closures)
