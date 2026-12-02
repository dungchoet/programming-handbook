# Số thực

Rust có hai kiểu floating-point (số thực dấu phẩy động): `f32` (32 bit) và `f64` (64 bit). Cả hai đều **có dấu**. Kiểu mặc định là `f64` vì trên CPU hiện đại tốc độ gần như tương đương `f32` nhưng có độ chính xác cao hơn.

```rust
fn main() {
  let x = 2.0;      // f64
  let y: f32 = 3.0; // f32
}
```

Số thực lưu theo chuẩn IEEE-754 nên có sai số làm tròn: `0.1 + 0.2` không bằng đúng `0.3`. Khi cần tính chính xác tuyệt đối (ví dụ tiền tệ), dùng số nguyên hoặc thư viện chuyên dụng thay vì số thực.

## Phép toán

Các toán tử `+`, `-`, `*`, `/`, `%` dùng được với số thực và trả về số thực:

```rust
fn main() {
  let sum = 5.0 + 10.0;
  let difference = 95.5 - 4.3;
  let product = 4.0 * 30.0;
  let quotient = 56.7 / 32.2;
  let remainder = 43.5 % 5.0; // 3.5
}
```

- Chia số thực cho `0.0` cho ra `inf` hoặc `NaN`, không panic.
- `%` trả về số dư và giữ dấu của số bị chia.
- Kết quả vẫn có thể có sai số làm tròn như trên, kể cả sau vài phép tính.

Với số nguyên, phép chia và chia lấy dư có quy tắc riêng; xem [Số nguyên](02-01-integer-types.md).

Danh sách đầy đủ toán tử và ký hiệu xem [Phụ lục B: Toán tử và ký hiệu](appendix-b-operators.md).

## Nguồn

- [The Rust Book](https://doc.rust-lang.org/book/ch03-02-data-types.html#floating-point-types)
