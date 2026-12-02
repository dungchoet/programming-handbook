# Match

**Match** (so khớp) so sánh một giá trị với một loạt **pattern** (mẫu) rồi chạy đoạn code của pattern khớp đầu tiên. Có thể hình dung như máy phân loại xu: giá trị đi qua từng pattern, gặp pattern đầu tiên "vừa" thì rơi vào khối code tương ứng.

```rust
enum Coin {
  Penny,
  Nickel,
  Dime,
  Quarter,
}

fn value_in_cents(coin: Coin) -> u8 {
  match coin {
    Coin::Penny => 1,
    Coin::Nickel => 5,
    Coin::Dime => 10,
    Coin::Quarter => 25,
  }
}
```

## Cấu trúc một arm

Mỗi **arm** (nhánh) gồm hai phần: pattern và đoạn code, phân cách bằng `=>`. Các arm phân cách bằng dấu phẩy.

- `match` theo sau là biểu thức cần so khớp, ở đây là `coin`.
- Khác `if`, điều kiện của `match` không bắt buộc là `bool`; có thể là bất kỳ kiểu nào.
- Giá trị của cả biểu thức `match` là giá trị của arm khớp.

Nếu arm chỉ trả về một giá trị ngắn, không cần ngoặc nhọn. Muốn chạy nhiều dòng trong một arm thì dùng ngoặc nhọn; dấu phẩy sau arm khi đó là tùy chọn. Giá trị của khối là biểu thức cuối:

```rust
fn value_in_cents(coin: Coin) -> u8 {
  match coin {
    Coin::Penny => {
      println!("Lucky penny!");
      1
    }
    Coin::Nickel => 5,
    Coin::Dime => 10,
    Coin::Quarter => 25,
  }
}
```

Giá trị được so với từng pattern theo thứ tự. Pattern không khớp thì xét arm tiếp theo; khớp thì chạy code của arm đó và bỏ qua các arm còn lại.

## Nguồn

- [The Rust Book](https://doc.rust-lang.org/book/ch06-02-match.html#the-match-control-flow-construct)
