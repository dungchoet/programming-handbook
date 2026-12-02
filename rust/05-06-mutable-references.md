# Mutable References

**Mutable reference** (tham chiếu khả biến) cho phép sửa giá trị đang mượn. Đổi lại, Rust đặt ra các ràng buộc chặt để tránh dữ liệu bị thay đổi bất ngờ.

## `&mut`

Muốn sửa qua tham chiếu, cả biến gốc và tham chiếu đều phải khả biến:

```rust
fn main() {
  let mut s = String::from("hello");

  change(&mut s);
}

fn change(some_string: &mut String) {
  some_string.push_str(", world");
}
```

Chữ ký hàm nói rõ `change` sẽ thay đổi giá trị được mượn.

## Chỉ một tham chiếu khả biến tại một thời điểm

Nếu đã có một tham chiếu khả biến tới giá trị, không được tạo tham chiếu nào khác tới giá trị đó:

```rust
fn main() {
  let mut s = String::from("hello");

  let r1 = &mut s;
  let r2 = &mut s; // lỗi E0499

  println!("{r1}, {r2}");
}
```

Lỗi E0499: `cannot borrow s as mutable more than once at a time`. Ràng buộc này cho phép thay đổi dữ liệu nhưng có kiểm soát.

Có thể tạo nhiều tham chiếu khả biến nếu chúng không cùng tồn tại, ví dụ đặt trong khối riêng:

```rust
fn main() {
  let mut s = String::from("hello");

  {
    let r1 = &mut s;
  } // r1 ra khỏi phạm vi

  let r2 = &mut s;
}
```

## Không trộn hai loại tham chiếu

Cũng không được có tham chiếu khả biến khi đang có tham chiếu bất biến tới cùng giá trị:

```rust
fn main() {
  let mut s = String::from("hello");

  let r1 = &s;
  let r2 = &s;
  let r3 = &mut s; // lỗi E0502

  println!("{r1}, {r2}, and {r3}");
}
```

Người dùng tham chiếu bất biến không mong giá trị bỗng thay đổi sau lưng họ. Nhiều tham chiếu bất biến thì được, vì người chỉ đọc không ảnh hưởng tới người đọc khác.

## Phạm vi tính đến lần dùng cuối

Phạm vi của tham chiếu bắt đầu từ chỗ nó xuất hiện và kéo dài tới lần sử dụng cuối. Vì vậy đoạn sau hợp lệ:

```rust
fn main() {
  let mut s = String::from("hello");

  let r1 = &s;
  let r2 = &s;
  println!("{r1} and {r2}");
  // r1 và r2 không được dùng nữa

  let r3 = &mut s; // hợp lệ
  println!("{r3}");
}
```

Hai phạm vi không chồng lên nhau, nên compiler chấp nhận.

## Data race

Ràng buộc trên giúp Rust chặn **data race** (tranh chấp dữ liệu) ngay lúc biên dịch. Data race tương tự race condition (điều kiện tranh chấp), xảy ra khi đồng thời có ba điều:

- Hai hay nhiều con trỏ cùng truy cập một dữ liệu.
- Ít nhất một con trỏ dùng để ghi.
- Không có cơ chế đồng bộ truy cập.

Data race gây undefined behavior và rất khó tìm khi chương trình đang chạy. Rust từ chối biên dịch code có data race, nên lỗi mượn tuy khó chịu nhưng là compiler chỉ ra lỗi tiềm ẩn từ sớm.

## Nguồn

- [The Rust Book](https://doc.rust-lang.org/book/ch04-02-references-and-borrowing.html#mutable-references)
