# Số thực và phép toán

## Số thực

Rust có hai kiểu số thực (floating-point): `f32` (32 bit) và `f64` (64 bit). Cả hai đều **có dấu**. Kiểu mặc định là `f64` vì trên CPU hiện đại tốc độ gần như tương đương `f32` nhưng có độ chính xác cao hơn.

```rust
fn main() {
  let x = 2.0;      // f64
  let y: f32 = 3.0; // f32
}
```

Số thực lưu theo chuẩn IEEE-754 nên có sai số làm tròn: `0.1 + 0.2` không bằng đúng `0.3`. Khi cần tính chính xác tuyệt đối (ví dụ tiền tệ), dùng số nguyên hoặc thư viện chuyên dụng thay vì số thực.

## Phép toán số học

Rust hỗ trợ cộng, trừ, nhân, chia và chia lấy dư cho mọi kiểu số:

```rust
fn main() {
  let sum = 5 + 10;
  let difference = 95.5 - 4.3;
  let product = 4 * 30;
  let quotient = 56.7 / 32.2;
  let truncated = -5 / 3;   // -1
  let remainder = 43 % 5;   // 3
}
```

Lưu ý:

- Chia hai số nguyên **cắt phần thập phân** về phía 0, không làm tròn.
- `%` trả về số dư và giữ dấu của số bị chia: `-5 % 3` bằng `-2`.
- Chia số nguyên cho `0` sẽ panic; chia số thực cho `0.0` cho ra `inf` hoặc `NaN`.

## Bảng toán tử

Phần này và phần [Ký hiệu khác](#ký-hiệu-khác) tóm tắt [Appendix B của The Rust Book](https://doc.rust-lang.org/book/appendix-02-operators.html), dùng để tra cứu cho cả những kiểu không phải số. Cột **Trait** là trait cần cài đặt để nạp chồng (overload) toán tử cho kiểu của bạn; dấu `—` nghĩa là không nạp chồng được.

### Số học

| Toán tử | Ví dụ         | Ý nghĩa        | Trait       |
| ------- | ------------- | -------------- | ----------- |
| `+`     | `expr + expr` | Cộng           | `Add`       |
| `-`     | `expr - expr` | Trừ            | `Sub`       |
| `-`     | `-expr`       | Đổi dấu        | `Neg`       |
| `*`     | `expr * expr` | Nhân           | `Mul`       |
| `/`     | `expr / expr` | Chia           | `Div`       |
| `%`     | `expr % expr` | Chia lấy dư    | `Rem`       |
| `+=`    | `var += expr` | Cộng rồi gán   | `AddAssign` |
| `-=`    | `var -= expr` | Trừ rồi gán    | `SubAssign` |
| `*=`    | `var *= expr` | Nhân rồi gán   | `MulAssign` |
| `/=`    | `var /= expr` | Chia rồi gán   | `DivAssign` |
| `%=`    | `var %= expr` | Lấy dư rồi gán | `RemAssign` |

### So sánh và logic

| Toán tử | Ví dụ            | Ý nghĩa                              | Trait        |
| ------- | ---------------- | ------------------------------------ | ------------ |
| `==`    | `expr == expr`   | Bằng                                 | `PartialEq`  |
| `!=`    | `expr != expr`   | Khác                                 | `PartialEq`  |
| `<`     | `expr < expr`    | Nhỏ hơn                              | `PartialOrd` |
| `<=`    | `expr <= expr`   | Nhỏ hơn hoặc bằng                    | `PartialOrd` |
| `>`     | `expr > expr`    | Lớn hơn                              | `PartialOrd` |
| `>=`    | `expr >= expr`   | Lớn hơn hoặc bằng                    | `PartialOrd` |
| `&&`    | `expr && expr`   | AND logic, đoản mạch (short-circuit) | —            |
| `\|\|`  | `expr \|\| expr` | OR logic, đoản mạch                  | —            |
| `!`     | `!expr`          | Phủ định logic hoặc đảo bit          | `Not`        |

### Thao tác bit

| Toán tử | Ví dụ          | Ý nghĩa           | Trait          |
| ------- | -------------- | ----------------- | -------------- |
| `&`     | `expr & expr`  | AND bit           | `BitAnd`       |
| `\|`    | `expr \| expr` | OR bit            | `BitOr`        |
| `^`     | `expr ^ expr`  | XOR bit           | `BitXor`       |
| `<<`    | `expr << expr` | Dịch trái         | `Shl`          |
| `>>`    | `expr >> expr` | Dịch phải         | `Shr`          |
| `&=`    | `var &= expr`  | AND bit rồi gán   | `BitAndAssign` |
| `\|=`   | `var \|= expr` | OR bit rồi gán    | `BitOrAssign`  |
| `^=`    | `var ^= expr`  | XOR bit rồi gán   | `BitXorAssign` |
| `<<=`   | `var <<= expr` | Dịch trái rồi gán | `ShlAssign`    |
| `>>=`   | `var >>= expr` | Dịch phải rồi gán | `ShrAssign`    |

### Toán tử khác

| Toán tử | Ví dụ                                            | Ý nghĩa                                              | Trait        |
| ------- | ------------------------------------------------ | ---------------------------------------------------- | ------------ |
| `=`     | `var = expr`, `ident = type`                     | Gán / tương đương                                    | —            |
| `&`     | `&expr`, `&mut expr`                             | Mượn (borrow)                                        | —            |
| `&`     | `&type`, `&mut type`, `&'a type`, `&'a mut type` | Kiểu tham chiếu                                      | —            |
| `*`     | `*expr`                                          | Giải tham chiếu (dereference)                        | `Deref`      |
| `*`     | `*const type`, `*mut type`                       | Con trỏ thô (raw pointer)                            | —            |
| `!`     | `ident!(...)`, `ident!{...}`, `ident![...]`      | Gọi macro                                            | —            |
| `?`     | `expr?`                                          | Lan truyền lỗi                                       | —            |
| `.`     | `expr.ident`                                     | Truy cập trường                                      | —            |
| `.`     | `expr.ident(expr, ...)`                          | Gọi phương thức                                      | —            |
| `.`     | `expr.0`, `expr.1`                               | Truy cập phần tử tuple                               | —            |
| `..`    | `..`, `expr..`, `..expr`, `expr..expr`           | Khoảng (range) không gồm đầu phải                    | `PartialOrd` |
| `..=`   | `..=expr`, `expr..=expr`                         | Khoảng gồm cả đầu phải                               | `PartialOrd` |
| `..`    | `..expr`                                         | Cú pháp cập nhật struct                              | —            |
| `..`    | `variant(x, ..)`, `struct_type { x, .. }`        | Pattern "bỏ qua phần còn lại"                        | —            |
| `...`   | `expr...expr`                                    | Pattern khoảng gồm hai đầu, đã lỗi thời (dùng `..=`) | —            |
| `->`    | `fn(...) -> type`, `\|...\| -> type`             | Kiểu trả về của hàm và closure                       | —            |
| `=>`    | `pat => expr`                                    | Một phần của nhánh `match`                           | —            |
| `@`     | `ident @ pat`                                    | Gắn tên cho giá trị khớp pattern                     | —            |
| `\|`    | `pat \| pat`                                     | Các pattern thay thế nhau                            | —            |
| `+`     | `trait + trait`, `'a + trait`                    | Ràng buộc kiểu kết hợp                               | —            |
| `,`     | `expr, expr`                                     | Phân cách đối số và phần tử                          | —            |
| `:`     | `pat: type`, `ident: type`                       | Khai báo kiểu, ràng buộc                             | —            |
| `:`     | `ident: expr`                                    | Khởi tạo trường của struct                           | —            |
| `:`     | `'a: loop {...}`                                 | Nhãn vòng lặp                                        | —            |
| `;`     | `expr;`                                          | Kết thúc câu lệnh hoặc item                          | —            |
| `;`     | `[...; len]`                                     | Cú pháp mảng kích thước cố định                      | —            |

## Ký hiệu khác

Đây là các ký hiệu không hoạt động như toán tử, tức là không giống một lời gọi hàm hay phương thức.

### Đứng độc lập

| Ký hiệu                           | Ý nghĩa                                                         |
| --------------------------------- | --------------------------------------------------------------- |
| `'ident`                          | Tên lifetime hoặc nhãn vòng lặp                                 |
| `1u8`, `2i32`, `3.0f64`, `4usize` | Số có hậu tố chỉ định kiểu                                      |
| `"..."`                           | Chuỗi                                                           |
| `r"..."`, `r#"..."#`              | Chuỗi thô, không xử lý ký tự escape                             |
| `b"..."`                          | Chuỗi byte, tạo mảng byte thay vì chuỗi                         |
| `br"..."`, `br#"..."#`            | Chuỗi byte thô                                                  |
| `'...'`                           | Ký tự (`char`)                                                  |
| `b'...'`                          | Byte ASCII                                                      |
| `\|...\| expr`                    | Closure                                                         |
| `!`                               | Kiểu rỗng (never type) của hàm không bao giờ trả về             |
| `_`                               | Pattern bỏ qua giá trị; cũng dùng để số nguyên dễ đọc (`1_000`) |

### Đường dẫn

| Ký hiệu                                 | Ý nghĩa                                                                              |
| --------------------------------------- | ------------------------------------------------------------------------------------ |
| `ident::ident`                          | Đường dẫn namespace                                                                  |
| `::path`                                | Đường dẫn tuyệt đối tính từ gốc crate                                                |
| `self::path`                            | Đường dẫn tương đối từ module hiện tại                                               |
| `super::path`                           | Đường dẫn tương đối từ module cha                                                    |
| `type::ident`, `<type as trait>::ident` | Hằng, hàm, kiểu liên kết (associated)                                                |
| `<type>::...`                           | Item liên kết của kiểu không đặt tên trực tiếp được, ví dụ `<&T>::...`, `<[T]>::...` |
| `trait::method(...)`                    | Chỉ rõ trait định nghĩa phương thức                                                  |
| `type::method(...)`                     | Chỉ rõ kiểu định nghĩa phương thức                                                   |
| `<type as trait>::method(...)`          | Chỉ rõ cả kiểu và trait                                                              |

### Generic

| Ký hiệu                        | Ý nghĩa                                                                           |
| ------------------------------ | --------------------------------------------------------------------------------- |
| `path<...>`                    | Truyền tham số cho kiểu generic ở vị trí kiểu, ví dụ `Vec<u8>`                    |
| `path::<...>`, `method::<...>` | Truyền tham số generic trong biểu thức (_turbofish_), ví dụ `"42".parse::<i32>()` |
| `fn ident<...> ...`            | Định nghĩa hàm generic                                                            |
| `struct ident<...> ...`        | Định nghĩa struct generic                                                         |
| `enum ident<...> ...`          | Định nghĩa enum generic                                                           |
| `impl<...> ...`                | Định nghĩa khối `impl` generic                                                    |
| `for<...> type`                | Ràng buộc lifetime bậc cao (higher-ranked)                                        |
| `type<ident=type>`             | Gán kiểu liên kết cụ thể, ví dụ `Iterator<Item=T>`                                |

### Ràng buộc trait và lifetime

| Ký hiệu                       | Ý nghĩa                                                                         |
| ----------------------------- | ------------------------------------------------------------------------------- |
| `T: U`                        | `T` phải cài đặt `U`                                                            |
| `T: 'a`                       | `T` phải sống lâu hơn `'a`: không chứa tham chiếu nào có lifetime ngắn hơn `'a` |
| `T: 'static`                  | `T` không chứa tham chiếu mượn nào ngoài tham chiếu `'static`                   |
| `'b: 'a`                      | `'b` phải sống lâu hơn `'a`                                                     |
| `T: ?Sized`                   | Cho phép `T` là kiểu có kích thước động                                         |
| `'a + trait`, `trait + trait` | Ràng buộc kiểu kết hợp                                                          |

### Macro và attribute

| Ký hiệu                                     | Ý nghĩa                 |
| ------------------------------------------- | ----------------------- |
| `#[meta]`                                   | Attribute ngoài (outer) |
| `#![meta]`                                  | Attribute trong (inner) |
| `$ident`                                    | Thế biến trong macro    |
| `$ident:kind`                               | Metavariable của macro  |
| `$(...)...`                                 | Lặp trong macro         |
| `ident!(...)`, `ident!{...}`, `ident![...]` | Gọi macro               |

### Chú thích

| Ký hiệu    | Ý nghĩa                         |
| ---------- | ------------------------------- |
| `//`       | Chú thích một dòng              |
| `//!`      | Doc comment một dòng, bên trong |
| `///`      | Doc comment một dòng, bên ngoài |
| `/*...*/`  | Chú thích khối                  |
| `/*!...*/` | Doc comment khối, bên trong     |
| `/**...*/` | Doc comment khối, bên ngoài     |

### Ngoặc tròn

| Ký hiệu           | Ý nghĩa                                                                 |
| ----------------- | ----------------------------------------------------------------------- |
| `()`              | Tuple rỗng (unit), cả giá trị lẫn kiểu                                  |
| `(expr)`          | Biểu thức trong ngoặc                                                   |
| `(expr,)`         | Biểu thức tuple một phần tử                                             |
| `(type,)`         | Kiểu tuple một phần tử                                                  |
| `(expr, ...)`     | Biểu thức tuple                                                         |
| `(type, ...)`     | Kiểu tuple                                                              |
| `expr(expr, ...)` | Gọi hàm; cũng dùng để khởi tạo tuple struct và biến thể enum dạng tuple |

### Ngoặc nhọn

| Ký hiệu      | Ý nghĩa        |
| ------------ | -------------- |
| `{...}`      | Biểu thức khối |
| `Type {...}` | Giá trị struct |

### Ngoặc vuông

| Ký hiệu                                            | Ý nghĩa                                                                                       |
| -------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| `[...]`                                            | Giá trị mảng                                                                                  |
| `[expr; len]`                                      | Mảng gồm `len` bản sao của `expr`                                                             |
| `[type; len]`                                      | Kiểu mảng gồm `len` phần tử kiểu `type`                                                       |
| `expr[expr]`                                       | Truy cập theo chỉ số; nạp chồng được bằng `Index`, `IndexMut`                                 |
| `expr[..]`, `expr[a..]`, `expr[..b]`, `expr[a..b]` | Cắt slice, thực chất là truy cập theo chỉ số với `RangeFull`, `RangeFrom`, `RangeTo`, `Range` |
