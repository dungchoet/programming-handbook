# Mảng

Kiểu array (mảng) gom nhiều giá trị **cùng kiểu** với độ dài **cố định**. Khác tuple ở hai điểm: mọi phần tử cùng kiểu và truy cập đồng nhất qua chỉ số.

```rust
fn main() {
  let a = [1, 2, 3, 4, 5];
}
```

Mảng hữu ích khi muốn dữ liệu nằm trên **stack** thay vì heap, hoặc khi chắc chắn số phần tử không đổi. Ví dụ, tên 12 tháng luôn đủ 12 phần tử:

```rust
fn main() {
  let months = ["January", "February", "March", "April", "May", "June",
                "July", "August", "September", "October", "November", "December"];
}
```

## Kiểu và khởi tạo

Khai báo kiểu mảng gồm kiểu phần tử, dấu `;` và độ dài:

```rust
let a: [i32; 5] = [1, 2, 3, 4, 5];
```

Khởi tạo mọi phần tử cùng một giá trị bằng cú pháp `[giá_trị; độ_dài]`:

```rust
let a = [3; 5]; // [3, 3, 3, 3, 3]
```

## Truy cập phần tử

```rust
fn main() {
  let a = [1, 2, 3, 4, 5];

  let first = a[0];  // 1
  let second = a[1]; // 2
}
```

## Truy cập ngoài phạm vi

Chỉ số được kiểm tra lúc chạy. Nếu chỉ số `>=` độ dài, chương trình panic thay vì đọc bộ nhớ không hợp lệ:

```rust
use std::io;

fn main() {
  let a = [1, 2, 3, 4, 5];

  println!("Please enter an array index.");

  let mut index = String::new();
  io::stdin()
    .read_line(&mut index)
    .expect("Failed to read line");

  let index: usize = index
    .trim()
    .parse()
    .expect("Index entered was not a number");

  let element = a[index];

  println!("The value of the element at index {index} is: {element}");
}
```

Nhập `10` sẽ nhận:

```console
thread 'main' panicked at src/main.rs:19:19:
index out of bounds: the len is 5 but the index is 10
note: run with `RUST_BACKTRACE=1` environment variable to display a backtrace
```

Trình biên dịch không biết trước người dùng sẽ nhập gì, nên phép kiểm tra phải chạy lúc runtime. Đây là ví dụ về nguyên tắc an toàn bộ nhớ của Rust: gặp chỉ số sai thì dừng ngay, không cho truy cập bộ nhớ không hợp lệ.

## Mảng hay vector?

Vector (`Vec<T>`, chương 8) tương tự mảng nhưng nội dung nằm trên heap nên co giãn được. Nếu chưa chắc độ dài có thay đổi hay không, hãy dùng vector; chỉ dùng mảng khi số phần tử cố định.

## Nguồn

- [The Rust Book](https://doc.rust-lang.org/book/ch03-02-data-types.html#the-array-type)
