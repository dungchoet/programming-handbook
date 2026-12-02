# Generic Functions

Giả sử có hai hàm giống hệt nhau, chỉ khác kiểu dữ liệu: một hàm tìm phần tử lớn nhất trong `&[i32]`, một hàm tìm phần tử lớn nhất trong `&[char]`.

```rust
fn largest_i32(list: &[i32]) -> &i32 {
  let mut largest = &list[0];

  for item in list {
    if item > largest {
      largest = item;
    }
  }

  largest
}

fn largest_char(list: &[char]) -> &char {
  let mut largest = &list[0];

  for item in list {
    if item > largest {
      largest = item;
    }
  }

  largest
}
```

## Khai báo tham số kiểu

Để gộp hai hàm, đặt tên cho kiểu giống như đặt tên cho tham số giá trị. Tên **generic type parameter** khai báo trong cặp ngoặc nhọn `<>` giữa tên hàm và danh sách tham số:

```rust
fn largest<T>(list: &[T]) -> &T {
```

Đọc là: "hàm `largest` generic trên một kiểu `T` nào đó". Hàm nhận một **slice** các giá trị kiểu `T` và trả về tham chiếu tới một giá trị cùng kiểu `T`. Theo quy ước, tên tham số kiểu ngắn, thường một chữ cái, viết UpperCamelCase; `T` là lựa chọn phổ biến (viết tắt của *type*).

## Chưa đủ để biên dịch

Đoạn code sau chưa biên dịch được:

```rust
fn largest<T>(list: &[T]) -> &T {
  let mut largest = &list[0];

  for item in list {
    if item > largest {
      largest = item;
    }
  }

  largest
}
```

Compiler báo lỗi E0369:

```text
error[E0369]: binary operation `>` cannot be applied to type `&T`
help: consider restricting type parameter `T` with trait `PartialOrd`
```

Lý do: `T` có thể là bất kỳ kiểu nào, kể cả kiểu không so sánh được bằng `>`. Muốn dùng toán tử này, `T` phải là kiểu có thứ tự. Thư viện chuẩn cung cấp trait `PartialOrd` cho mục đích đó; cả `i32` lẫn `char` đều cài đặt trait này.

Cách sửa là thêm **trait bound** (ràng buộc trait) cho `T`:

```rust
fn largest<T: PartialOrd>(list: &[T]) -> &T {
```

Trait và trait bound sẽ được trình bày kỹ ở các ghi chú sau.

## Nguồn

- [The Rust Book](https://doc.rust-lang.org/book/ch10-01-syntax.html#generic-data-types)
- [The Rust Book](https://doc.rust-lang.org/book/ch10-01-syntax.html#in-function-definitions)
