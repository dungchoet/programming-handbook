# The Option Enum

**Option** là enum trong thư viện chuẩn dùng cho tình huống rất phổ biến: một giá trị có thể có thứ gì đó, hoặc không có gì. Ví dụ, lấy phần tử đầu của danh sách không rỗng thì có giá trị; danh sách rỗng thì không.

```rust
enum Option<T> {
  None,
  Some(T),
}
```

Đây là định nghĩa của thư viện chuẩn, không phải để tự viết lại. `Option<T>` nằm trong **prelude** (phần được nạp sẵn), nên dùng được `Some` và `None` mà không cần tiền tố `Option::`.

`<T>` là **generic type parameter** (tham số kiểu tổng quát): `Some` chứa được một giá trị kiểu bất kỳ. Mỗi kiểu cụ thể thay cho `T` tạo ra một kiểu `Option<T>` khác.

```rust
fn main() {
  let some_number = Some(5); // Option<i32>
  let some_char = Some('e'); // Option<char>

  let absent_number: Option<i32> = None;
}
```

Với `Some`, compiler suy ra `T` từ giá trị bên trong. Với `None`, không có gì để suy ra, nên phải chú thích kiểu của cả `Option`.

## Vì sao không dùng null

Rust không có **null** (giá trị biểu thị không có giá trị). Vấn đề của null là rất dễ dùng một giá trị null như thể nó không null, gây lỗi. Tony Hoare, người phát minh null reference, từng gọi đó là "sai lầm tỷ đô".

`Option<T>` vẫn biểu diễn được ý tưởng "có hoặc không", nhưng an toàn hơn vì `Option<T>` và `T` là hai kiểu khác nhau:

```rust
fn main() {
  let x: i8 = 5;
  let y: Option<i8> = Some(5);

  let sum = x + y; // error[E0277]: cannot add `Option<i8>` to `i8`
}
```

Compiler không cho cộng `i8` với `Option<i8>`. Muốn dùng giá trị bên trong, phải chuyển `Option<T>` thành `T` trước. Nhờ vậy, ở mọi nơi có kiểu `T`, có thể tin chắc giá trị không null; chỉ khi kiểu là `Option<T>` mới phải xử lý khả năng không có giá trị.

`Option<T>` có nhiều method hữu ích để lấy giá trị ra trong từng tình huống. Cách phổ biến để xử lý từng variant là `match`, trình bày ở [Match](07-03-match.md).

## Nguồn

- [The Rust Book](https://doc.rust-lang.org/book/ch06-01-defining-an-enum.html#the-option-enum)
