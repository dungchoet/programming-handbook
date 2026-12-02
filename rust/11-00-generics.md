# Generic Types, Traits, and Lifetimes

**Generic** (tổng quát) là công cụ trừu tượng hóa kiểu dữ liệu: thay vì viết cùng một logic cho nhiều kiểu cụ thể, ta viết một lần với tham số kiểu đóng vai trò giữ chỗ. Compiler sẽ điền kiểu thật vào khi cần.

Ta đã gặp generic từ trước: `Option<T>`, `Vec<T>`, `HashMap<K, V>` và `Result<T, E>`. Chương này đi sâu vào ba công cụ liên quan:

- **Generic type parameter**: viết hàm, struct, enum dùng được với nhiều kiểu.
- **Trait**: định nghĩa hành vi chung mà nhiều kiểu có thể chia sẻ.
- **Lifetime**: cho compiler biết các tham chiếu liên hệ với nhau như thế nào.

## Loại bỏ trùng lặp bằng cách tách hàm

Trước khi viết generic, hãy xem cách loại bỏ trùng lặp bằng hàm thường. Đoạn code tìm số lớn nhất trong một danh sách:

```rust
fn main() {
  let number_list = vec![34, 50, 25, 100, 65];

  let mut largest = &number_list[0];

  for number in &number_list {
    if number > largest {
      largest = number;
    }
  }

  println!("The largest number is {largest}");
}
```

Nếu phải tìm số lớn nhất trong hai danh sách, ta có thể chép nguyên đoạn code. Cách tốt hơn là tách thành hàm:

```rust
fn largest(list: &[i32]) -> &i32 {
  let mut largest = &list[0];

  for item in list {
    if item > largest {
      largest = item;
    }
  }

  largest
}
```

Các bước thực hiện:

1. Nhận ra đoạn code bị lặp.
2. Tách đoạn lặp vào thân hàm, khai báo đầu vào và giá trị trả về trong chữ ký.
3. Thay hai chỗ lặp bằng lời gọi hàm.

Generic áp dụng đúng ý tưởng này ở mức kiểu: thay giá trị cụ thể bằng tham số kiểu, để code chạy được với nhiều kiểu dữ liệu.

## Nội dung chương

- [Generic Functions](11-01-generic-functions.md)
- [Generic Structs, Enums, and Methods](11-02-generic-structs-enums-and-methods.md)
- [Defining Traits](11-03-defining-traits.md)
- [Default Implementations](11-04-default-implementations.md)
- [Traits as Parameters](11-05-traits-as-parameters.md)
- [Returning impl Trait](11-06-returning-impl-trait.md)
- [Lifetime Annotations](11-07-lifetime-annotations.md)
- [Lifetime Elision and 'static](11-08-lifetime-elision-and-static.md)

## Nguồn

- [The Rust Book](https://doc.rust-lang.org/book/ch10-00-generics.html#generic-types-traits-and-lifetimes)
- [The Rust Book](https://doc.rust-lang.org/book/ch10-00-generics.html#removing-duplication-by-extracting-a-function)
