# Câu lệnh và biểu thức

Thân hàm gồm một loạt **statement** (câu lệnh) và có thể kết thúc bằng một **expression** (biểu thức). Rust là ngôn ngữ dựa trên biểu thức, nên phân biệt hai khái niệm này rất quan trọng:

- **Câu lệnh** thực hiện một hành động và **không trả về giá trị**.
- **Biểu thức** cho ra một giá trị.

## Câu lệnh

`let y = 6;` là câu lệnh. Khai báo hàm cũng là câu lệnh. Vì câu lệnh không trả về giá trị, không thể gán nó cho biến khác:

```rust
fn main() {
  let x = (let y = 6); // error: expected expression, found `let` statement
}
```

`let y = 6` không cho ra giá trị nào nên `x` không có gì để gắn vào. Khác với C hay Ruby, nơi phép gán trả về chính giá trị được gán và `x = y = 6` là hợp lệ.

## Biểu thức

`5 + 6` là biểu thức, cho ra `11`. Trong `let y = 6;`, phần `6` là biểu thức. Gọi hàm và gọi macro cũng là biểu thức. Một khối `{}` cũng là biểu thức:

```rust
fn main() {
  let y = {
    let x = 3;
    x + 1
  };

  println!("The value of y is: {y}"); // 4
}
```

Khối này cho ra `4`, và giá trị đó được gắn vào `y`. Chú ý dòng `x + 1` **không có dấu chấm phẩy**: biểu thức không kết thúc bằng `;`. Thêm `;` vào cuối một biểu thức sẽ biến nó thành câu lệnh, và khi đó nó không còn trả về giá trị.

## Nguồn

- [The Rust Book](https://doc.rust-lang.org/book/ch03-03-how-functions-work.html#statements-and-expressions)
