# String Indexing and UTF-8

Nhiều ngôn ngữ cho phép truy cập ký tự trong chuỗi bằng chỉ số. Rust thì không:

```rust
let s1 = String::from("hi");
let h = s1[0];
```

```text
error[E0277]: the type `str` cannot be indexed by `{integer}`
  |
3 |     let h = s1[0];
  |                ^ string indices are ranges of `usize`
```

Lý do nằm ở cách Rust lưu chuỗi.

## Biểu diễn bên trong

`String` là wrapper quanh `Vec<u8>`. Chuỗi `"Hola"` dài 4 byte, mỗi chữ cái Latin chiếm 1 byte. Nhưng `"Здравствуйте"` dài **24 byte** dù chỉ có 12 ký tự, vì mỗi ký tự Cyrillic chiếm 2 byte.

Byte đầu của `"З"` là `208`, byte thứ hai là `151`. Trả về `208` cho `hello[0]` không có nghĩa: `208` không phải một ký tự hợp lệ. Rust không biên dịch code như vậy để tránh trả về giá trị bất ngờ.

## Ba cách nhìn chuỗi

Với UTF-8, có ba cách hiểu dữ liệu chuỗi:

- **Bytes** (byte): cách máy tính lưu trữ, là các `u8`.
- **Unicode scalar values** (giá trị vô hướng Unicode): tương ứng kiểu `char` của Rust.
- **Grapheme clusters** (cụm ký tự hiển thị): gần nhất với "chữ cái" mà người đọc nhận biết.

Ví dụ từ tiếng Hindi "नमस्ते":

- 18 byte.
- 6 giá trị `char`, trong đó hai giá trị là dấu phụ không đứng riêng được.
- 4 grapheme cluster — bốn "chữ cái" người đọc thấy.

Ngoài ra, thao tác theo chỉ số thường được kỳ vọng có độ phức tạp O(1). Với `String`, Rust sẽ phải duyệt từ đầu để đếm ký tự hợp lệ, nên không bảo đảm được điều đó.

## Cắt chuỗi bằng range

Nếu thật sự cần dùng chỉ số, phải chỉ rõ muốn cắt theo byte bằng range:

```rust
let hello = "Здравствуйте";
let s = &hello[0..4]; // "Зд"
```

`&hello[0..4]` là `&str` gồm 4 byte đầu. Vì mỗi ký tự chiếm 2 byte, kết quả là hai ký tự `Зд`.

Cắt vào giữa một ký tự sẽ panic lúc chạy:

```text
thread 'main' panicked at src/main.rs:4:19:
end byte index 1 is not a char boundary; it is inside 'З' (bytes 0..2 of string)
```

**Char boundary** (ranh giới ký tự) là vị trí byte nằm giữa hai ký tự hợp lệ. Cắt tại vị trí không phải char boundary sẽ tạo ra chuỗi không hợp lệ, nên Rust panic thay vì trả kết quả sai. Vì vậy cần cẩn thận khi cắt chuỗi bằng range; thao tác này có thể làm sập chương trình.

Muốn xử lý từng phần của chuỗi một cách tường minh, nên duyệt bằng `chars` hoặc `bytes`: xem [Iterating Over Strings](08-07-iterating-over-strings.md).

## Nguồn

- [The Rust Book](https://doc.rust-lang.org/book/ch08-02-strings.html#indexing-into-strings)
- [The Rust Book](https://doc.rust-lang.org/book/ch08-02-strings.html#slicing-strings)
