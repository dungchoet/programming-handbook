# Move Semantics

Khi viết `let second = first;`, câu hỏi là cái gì được chép. Với số nguyên, giá trị được chép và cả hai biến cùng dùng được. Với `String`, quyền sở hữu được chuyển từ biến này sang biến kia.

## Một `String` gồm những gì

`String` gồm ba phần nằm trên stack:

- **Pointer** (con trỏ) tới vùng nhớ chứa nội dung trên heap.
- **Length** (độ dài): số byte nội dung đang dùng.
- **Capacity** (sức chứa): tổng số byte đã được allocator cấp.

```text
Stack                          Heap
first  [con trỏ, 5, 5] ------> | h | e | l | l | o |
```

Phần nội dung thật nằm trên heap; ba phần trên stack chỉ mô tả nó.

## Move

Phép gán `let second = first;` chỉ chép ba phần trên stack, không chép dữ liệu trên heap:

```text
Stack                          Heap
first  (hết hiệu lực)
second [con trỏ, 5, 5] ------> | h | e | l | l | o |
```

Nếu cả hai biến cùng còn hiệu lực, khi ra khỏi phạm vi chúng sẽ cùng giải phóng một vùng nhớ — lỗi double free, có thể làm hỏng bộ nhớ và mở ra lỗ hổng bảo mật. Để tránh, Rust coi biến cũ không còn hợp lệ sau khi gán. Thao tác này gọi là **move** (chuyển quyền sở hữu), hay nói `first` đã bị move vào `second`.

```rust
fn main() {
  let first = String::from("hello");
  let second = first; // quyền sở hữu chuyển sang second

  println!("{first}"); // lỗi E0382: borrow of moved value
  println!("{second}");
}
```

Compiler báo lỗi vì giá trị đã bị move:

```text
error[E0382]: borrow of moved value: `first`
  = note: move occurs because `first` has type `String`,
          which does not implement the `Copy` trait
```

## Shallow copy

Copy (sao chép) ba phần trên stack mà không chép dữ liệu trên heap giống thao tác **shallow copy** (sao chép nông) ở ngôn ngữ khác. Khác biệt là Rust còn vô hiệu hoá biến cũ, nên cách gọi đúng là move.

## Không tự deep copy

Rust không bao giờ tự tạo deep copy (sao chép sâu). Nhờ vậy mọi thao tác chép tự động đều rẻ. Khi thật sự cần bản sao độc lập của dữ liệu trên heap, phải gọi `clone` — xem [Clone and Copy](05-03-clone-and-copy.md).

## Nguồn

- [The Rust Book](https://doc.rust-lang.org/book/ch04-01-what-is-ownership.html#variables-and-data-interacting-with-move)
