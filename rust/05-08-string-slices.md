# String Slices

**Slice** (lát cắt) cho phép tham chiếu tới một dãy phần tử liền nhau trong một collection mà không lấy quyền sở hữu. Với chuỗi, đó là **string slice** (lát cắt chuỗi).

## Bài toán: từ đầu tiên

Viết hàm nhận một chuỗi các từ cách nhau bởi dấu cách và trả về từ đầu tiên; nếu không có dấu cách thì cả chuỗi là một từ.

Không lấy quyền sở hữu, nên tham số là `&String`. Nhưng trả về gì? Chưa có cách nói về "một phần của chuỗi", nên thử trả về chỉ số kết thúc của từ:

```rust
fn first_word(s: &String) -> usize {
  let bytes = s.as_bytes();

  for (i, &item) in bytes.iter().enumerate() {
    if item == b' ' {
      return i;
    }
  }

  s.len()
}
```

## Duyệt chuỗi theo byte

`as_bytes` chuyển `String` thành mảng byte. `iter` trả về một **iterator** (bộ lặp) duyệt từng phần tử của mảng; `enumerate` bọc iterator đó và sinh ra các cặp `(chỉ số, tham chiếu tới phần tử)`. Vòng `for` dùng pattern để tách cặp đó thành `i` và `&item`.

`b' '` là **byte literal** (ký tự byte) biểu diễn dấu cách. Phần này chỉ xét ASCII (bảng mã ASCII), tức mỗi ký tự là một byte; xử lý UTF-8 đầy đủ sẽ bàn ở chương [Strings](08-05-strings.md).

## Vấn đề của chỉ số

Chỉ số trả về chỉ có ý nghĩa trong bối cảnh của `&String`, và không có gì bảo đảm nó còn đúng về sau:

```rust
fn main() {
  let mut s = String::from("hello world");

  let word = first_word(&s); // word = 5

  s.clear(); // chuỗi thành ""

  // word vẫn là 5, nhưng s không còn nội dung để dùng với 5
}
```

Chương trình vẫn biên dịch, nhưng `word` đã vô nghĩa. Viết thêm `second_word` còn tệ hơn: phải giữ đồng bộ hai chỉ số với dữ liệu.

## String slice

Slice chuỗi là tham chiếu tới một dãy liên tiếp các phần tử của `String`:

```rust
fn main() {
  let s = String::from("hello world");

  let hello = &s[0..5];
  let world = &s[6..11];
}
```

Cú pháp `[starting_index..ending_index]`: `starting_index` là vị trí đầu, `ending_index` là một sau vị trí cuối. Bên trong, slice lưu vị trí bắt đầu và độ dài (`ending_index - starting_index`).

Có thể bỏ một đầu của khoảng:

```rust
let slice = &s[0..2]; // bằng &s[..2]
let slice = &s[3..s.len()]; // bằng &s[3..]
let slice = &s[0..s.len()]; // bằng &s[..]
```

Chỉ số của slice phải nằm trên **char boundary** (ranh giới ký tự) hợp lệ của UTF-8; cắt giữa một ký tự nhiều byte thì chương trình dừng với lỗi.

## Trả về `&str`

Kiểu biểu diễn string slice là `&str`. Viết lại `first_word` để trả về slice:

```rust
fn first_word(s: &String) -> &str {
  let bytes = s.as_bytes();

  for (i, &item) in bytes.iter().enumerate() {
    if item == b' ' {
      return &s[0..i];
    }
  }

  &s[..]
}
```

Giờ kết quả gắn chặt với dữ liệu gốc. Gọi `s.clear()` sau khi lấy `word` sẽ không biên dịch được, vì `clear` cần tham chiếu khả biến trong khi `word` vẫn đang mượn `s`:

```text
error[E0502]: cannot borrow `s` as mutable because it is also borrowed as immutable
```

Lỗi được phát hiện lúc biên dịch thay vì âm thầm sai về sau.

## Nguồn

- [The Rust Book](https://doc.rust-lang.org/book/ch04-03-slices.html#the-slice-type)
- [The Rust Book](https://doc.rust-lang.org/book/ch04-03-slices.html#string-slices)
