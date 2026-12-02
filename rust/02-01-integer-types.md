# Số nguyên

Kiểu integer (số nguyên) là số không có phần thập phân. Rust có nhiều kiểu số nguyên, khác nhau ở **độ lớn** (số bit dùng để lưu) và **có dấu hay không**.

## Các kiểu số nguyên

| Độ lớn              | Có dấu  | Không dấu |
| ------------------- | ------- | --------- |
| 8-bit               | `i8`    | `u8`      |
| 16-bit              | `i16`   | `u16`     |
| 32-bit              | `i32`   | `u32`     |
| 64-bit              | `i64`   | `u64`     |
| 128-bit             | `i128`  | `u128`    |
| Phụ thuộc kiến trúc | `isize` | `usize`   |

- **signed** (`i`, có dấu): lưu được số âm, số dương và 0.
- **unsigned** (`u`, không dấu): chỉ lưu số không âm.

Số có dấu được lưu theo dạng [two's complement](https://en.wikipedia.org/wiki/Two%27s_complement) (bù hai).

Với `n` là số bit, khoảng giá trị của mỗi kiểu là:

- Có dấu: `−(2^(n−1))` đến `2^(n−1) − 1`.
- Không dấu: `0` đến `2^n − 1`.

Ví dụ:

| Kiểu  | Khoảng giá trị                   |
| ----- | -------------------------------- |
| `i8`  | −128 đến 127                     |
| `u8`  | 0 đến 255                        |
| `i32` | −2 147 483 648 đến 2 147 483 647 |
| `u32` | 0 đến 4 294 967 295              |

`isize` và `usize` phụ thuộc kiến trúc máy chạy chương trình: 64 bit trên máy 64 bit, 32 bit trên máy 32 bit.

## Cách viết số nguyên

| Cách viết       | Ví dụ         |
| --------------- | ------------- |
| Thập phân       | `98_222`      |
| Thập lục phân   | `0xff`        |
| Bát phân        | `0o77`        |
| Nhị phân        | `0b1111_0000` |
| Byte (chỉ `u8`) | `b'A'`        |

- Dấu `_` chỉ để dễ đọc: `1_000` bằng `1000`.
- Có thể thêm hậu tố kiểu: `57u8`, `1_000i64`.
- Kiểu mặc định là `i32`. Dùng `usize`/`isize` khi đánh chỉ số collection.

## Phép toán số nguyên

Các toán tử `+`, `-`, `*`, `/`, `%` dùng được với số nguyên. Riêng phép chia và chia lấy dư có quy tắc khác số thực:

- Chia hai số nguyên **cắt phần thập phân** về phía 0, không làm tròn: `-5 / 3` bằng `-1`.
- `%` trả về số dư và giữ dấu của số bị chia: `-5 % 3` bằng `-2`.
- Chia số nguyên cho `0` sẽ panic.

```rust
fn main() {
  let quotient = -5 / 3;   // -1
  let remainder = -5 % 3;  // -2
}
```

Danh sách đầy đủ toán tử và ký hiệu xem [Phụ lục B: Toán tử và ký hiệu](appendix-b-operators.md).

## Tràn số nguyên

Mỗi kiểu chỉ lưu được giá trị trong khoảng giới hạn của nó. Gán giá trị ngoài khoảng, ví dụ cho `u8` nhận `256`, sẽ gây **integer overflow** (tràn số nguyên). Rust xử lý khác nhau tùy chế độ biên dịch:

- **Debug** (`cargo build`): có kiểm tra, chương trình **panic** (dừng chương trình khẩn cấp) ngay khi tràn.
- **Release** (`cargo build --release`): không kiểm tra, Rust thực hiện **two's complement wrapping** (quấn vòng bù hai). Với `u8`, `256` thành `0`, `257` thành `1`…

Dựa vào hành vi quấn vòng là lỗi logic, nên tránh.

Muốn xử lý tường minh, dùng các nhóm method có sẵn của standard library:

| Nhóm            | Hành vi                                         |
| --------------- | ----------------------------------------------- |
| `wrapping_*`    | Quấn vòng ở mọi chế độ, ví dụ `wrapping_add`    |
| `checked_*`     | Trả về `None` nếu tràn                          |
| `overflowing_*` | Trả về giá trị kèm `bool` báo có tràn hay không |
| `saturating_*`  | Kẹp ở giá trị nhỏ nhất hoặc lớn nhất            |

```rust
fn main() {
  let x: u8 = 255;

  println!("{}", x.wrapping_add(1));      // 0
  println!("{:?}", x.checked_add(1));     // None
  println!("{:?}", x.overflowing_add(1)); // (0, true)
  println!("{}", x.saturating_add(1));    // 255
}
```

## Nguồn

- [The Rust Book](https://doc.rust-lang.org/book/ch03-02-data-types.html#integer-types)
