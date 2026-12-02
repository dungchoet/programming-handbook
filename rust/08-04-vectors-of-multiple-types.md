# Vectors of Multiple Types

Vector chỉ chứa một kiểu. Tuy nhiên, các variant của một enum cùng thuộc kiểu enum đó, nên có thể dùng enum để đưa nhiều kiểu dữ liệu khác nhau vào một vector.

Ví dụ, một hàng trong bảng tính có ô chứa số nguyên, số thực hoặc văn bản:

```rust
fn main() {
  enum SpreadsheetCell {
    Int(i32),
    Float(f64),
    Text(String),
  }

  let row = vec![
    SpreadsheetCell::Int(3),
    SpreadsheetCell::Text(String::from("blue")),
    SpreadsheetCell::Float(10.12),
  ];
}
```

Mỗi phần tử của `row` có kiểu `SpreadsheetCell`, bất kể variant chứa dữ liệu gì.

Rust cần biết chính xác các kiểu có thể có trong vector lúc biên dịch để tính bộ nhớ cần cấp trên heap cho mỗi phần tử. Enum liệt kê rõ tập kiểu được phép, và `match` bảo đảm mọi trường hợp được xử lý.

Nếu không biết trước tập kiểu lúc biên dịch, không dùng được cách enum. Khi đó dùng **trait object** (đối tượng trait), trình bày ở chương 18.

## Nguồn

- [The Rust Book](https://doc.rust-lang.org/book/ch08-01-vectors.html#using-an-enum-to-store-multiple-types)
