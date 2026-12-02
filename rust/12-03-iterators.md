# Iterators

Iterator xử lý lần lượt từng phần tử của một chuỗi. Nó chịu trách nhiệm logic duyệt và biết khi nào chuỗi kết thúc, nên ta không phải tự viết vòng lặp chỉ số.

Iterator trong Rust là **lazy** (lười): nó không làm gì cho tới khi có method tiêu thụ nó. Đoạn sau chỉ tạo iterator, chưa có tác dụng:

```rust
fn main() {
  let v1 = vec![1, 2, 3];

  let v1_iter = v1.iter();
}
```

## Vòng lặp `for`

`for` nhận quyền sở hữu iterator và tiêu thụ nó:

```rust
fn main() {
  let v1 = vec![1, 2, 3];

  let v1_iter = v1.iter();

  for val in v1_iter {
    println!("Got: {val}");
  }
}
```

Thực ra mọi vòng lặp `for` đều ngầm tạo và tiêu thụ một iterator.

## Trait `Iterator` và method `next`

Mọi iterator cài trait `Iterator` của thư viện chuẩn:

```rust
pub trait Iterator {
  type Item;

  fn next(&mut self) -> Option<Self::Item>;

  // các method có cài đặt mặc định được lược bỏ
}
```

`type Item` là **associated type** (kiểu liên kết) — kiểu của phần tử mà iterator trả về. Trait chỉ bắt buộc cài một method: `next`, trả `Some(phần_tử)` cho tới khi hết thì trả `None`.

Gọi trực tiếp `next`:

```rust
#[test]
fn iterator_demonstration() {
  let v1 = vec![1, 2, 3];

  let mut v1_iter = v1.iter();

  assert_eq!(v1_iter.next(), Some(&1));
  assert_eq!(v1_iter.next(), Some(&2));
  assert_eq!(v1_iter.next(), Some(&3));
  assert_eq!(v1_iter.next(), None);
}
```

Phải khai báo `mut` vì mỗi lần gọi `next` thay đổi trạng thái bên trong iterator. Mỗi lần gọi "ăn" một phần tử; khi hết, iterator cạn.

## Ba cách tạo iterator

- `iter()`: duyệt qua tham chiếu bất biến (`&T`).
- `into_iter()`: lấy quyền sở hữu collection và trả giá trị sở hữu (`T`).
- `iter_mut()`: duyệt qua tham chiếu khả biến (`&mut T`).

## Consuming adapter

Các method gọi `next` bên trong được gọi là **consuming adapter** (bộ điều hợp tiêu thụ), vì chúng dùng hết iterator. Ví dụ `sum` lấy quyền sở hữu iterator, cộng dồn các phần tử và trả tổng:

```rust
#[test]
fn iterator_sum() {
  let v1 = vec![1, 2, 3];

  let v1_iter = v1.iter();

  let total: i32 = v1_iter.sum();

  assert_eq!(total, 6);
}
```

Sau khi gọi `sum`, không dùng lại `v1_iter` được nữa.

## Nguồn

- [The Rust Book](https://doc.rust-lang.org/book/ch13-02-iterators.html#processing-a-series-of-items-with-iterators)
- [The Rust Book](https://doc.rust-lang.org/book/ch13-02-iterators.html#the-iterator-trait-and-the-next-method)
- [The Rust Book](https://doc.rust-lang.org/book/ch13-02-iterators.html#methods-that-consume-the-iterator)
