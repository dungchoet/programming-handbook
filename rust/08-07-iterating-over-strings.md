# Iterating Over Strings

Cách tốt nhất để xử lý các phần của chuỗi là nói rõ muốn duyệt theo ký tự hay theo byte.

## Theo ký tự

Method `chars` trả về từng **Unicode scalar value** (kiểu `char`):

```rust
for c in "Зд".chars() {
  println!("{c}");
}
```

```text
З
д
```

## Theo byte

Method `bytes` trả về từng byte thô:

```rust
for b in "Зд".bytes() {
  println!("{b}");
}
```

```text
208
151
208
180
```

Mỗi ký tự `З` và `д` chiếm 2 byte. Cần nhớ rằng một giá trị Unicode hợp lệ có thể gồm nhiều hơn 1 byte.

## Theo grapheme cluster

Lấy **grapheme cluster** (cụm ký tự hiển thị) phức tạp hơn, ví dụ với chữ Devanagari, nên thư viện chuẩn không cung cấp. Cần thì dùng **crate** (gói thư viện) từ crates.io.

## Tóm lại

Chuỗi phức tạp, và các ngôn ngữ chọn cách đối mặt khác nhau. Rust đặt việc xử lý đúng dữ liệu UTF-8 làm mặc định, nên lập trình viên phải nghĩ kỹ hơn ngay từ đầu, nhưng tránh được lỗi liên quan ký tự ngoài ASCII về sau. Thư viện chuẩn có nhiều method hỗ trợ như `contains` để tìm và `replace` để thay thế.

## Nguồn

- [The Rust Book](https://doc.rust-lang.org/book/ch08-02-strings.html#iterating-over-strings)
