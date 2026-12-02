# Reading Vector Elements

Có hai cách lấy tham chiếu tới phần tử trong vector: dùng **index** (chỉ số) với `[]`, hoặc dùng method `get`.

```rust
fn main() {
  let v = vec![1, 2, 3, 4, 5];

  let third: &i32 = &v[2];
  println!("The third element is {third}");

  let third: Option<&i32> = v.get(2);
  match third {
    Some(third) => println!("The third element is {third}"),
    None => println!("There is no third element."),
  }
}
```

Chỉ số bắt đầu từ 0, nên `2` là phần tử thứ ba. `&v[2]` trả về `&i32`; `v.get(2)` trả về `Option<&i32>`.

## Khi chỉ số nằm ngoài phạm vi

```rust
let v = vec![1, 2, 3, 4, 5];

let does_not_exist = &v[100]; // panic
let does_not_exist = v.get(100); // None
```

- `&v[100]` làm chương trình **panic** vì tham chiếu phần tử không tồn tại. Dùng cách này khi vượt phạm vi là lỗi nghiêm trọng.
- `v.get(100)` trả `None` mà không panic. Dùng cách này khi việc truy cập ngoài phạm vi có thể xảy ra bình thường, ví dụ chỉ số do người dùng nhập; khi đó có thể báo lỗi và cho nhập lại thay vì sập chương trình.

## Quy tắc mượn

Không thể vừa giữ tham chiếu tới một phần tử vừa thêm phần tử vào vector:

```rust
fn main() {
  let mut v = vec![1, 2, 3, 4, 5];

  let first = &v[0];

  v.push(6);

  println!("The first element is: {first}");
}
```

```text
error[E0502]: cannot borrow `v` as mutable because it is also borrowed as immutable
```

Lý do: vector lưu các phần tử liền nhau. Khi `push` làm hết chỗ, vector phải cấp vùng nhớ mới và chép các phần tử sang; tham chiếu cũ sẽ trỏ tới vùng nhớ đã bị giải phóng. Quy tắc mượn ngăn tình huống đó.

## Nguồn

- [The Rust Book](https://doc.rust-lang.org/book/ch08-01-vectors.html#reading-elements-of-vectors)
