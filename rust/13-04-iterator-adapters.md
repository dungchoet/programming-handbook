# Iterator Adapters

**Iterator adapter** (bộ điều hợp iterator) là method không tiêu thụ iterator mà tạo ra iterator mới, đã biến đổi theo một cách nào đó.

## `map`

`map` nhận một closure và áp dụng closure lên từng phần tử:

```rust
fn main() {
  let v1: Vec<i32> = vec![1, 2, 3];

  v1.iter().map(|x| x + 1);
}
```

Đoạn này chỉ tạo iterator mới, chưa có gì xảy ra, nên compiler cảnh báo `unused Map that must be used` và nhắc iterator là lazy. Phải tiêu thụ iterator thì closure mới được gọi.

## `collect`

`collect` tiêu thụ iterator và gom các giá trị vào một collection:

```rust
fn main() {
  let v1: Vec<i32> = vec![1, 2, 3];

  let v2: Vec<i32> = v1.iter().map(|x| x + 1).collect();

  assert_eq!(v2, vec![2, 3, 4]);
}
```

Có thể nối nhiều adapter để diễn đạt thao tác phức tạp một cách dễ đọc, nhưng cuối cùng vẫn phải gọi một method tiêu thụ như `collect` hoặc `sum`.

## `filter` và closure capture

`filter` nhận closure trả `bool`. Phần tử được giữ lại nếu closure trả `true`. Closure thường capture giá trị từ môi trường:

```rust
#[derive(PartialEq, Debug)]
struct Shoe {
  size: u32,
  style: String,
}

fn shoes_in_size(shoes: Vec<Shoe>, shoe_size: u32) -> Vec<Shoe> {
  shoes.into_iter().filter(|s| s.size == shoe_size).collect()
}
```

Closure `|s| s.size == shoe_size` capture `shoe_size` từ tham số của hàm. `into_iter` lấy quyền sở hữu vector, `filter` giữ lại giày đúng cỡ, `collect` gom kết quả thành vector mới.

## Nguồn

- [The Rust Book](https://doc.rust-lang.org/book/ch13-02-iterators.html#methods-that-produce-other-iterators)
- [The Rust Book](https://doc.rust-lang.org/book/ch13-02-iterators.html#closures-that-capture-their-environment)
