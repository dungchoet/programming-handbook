# What Is Ownership

Ownership là tập quy tắc quản lý bộ nhớ, được compiler kiểm tra lúc biên dịch. Vi phạm quy tắc thì chương trình không biên dịch được; đổi lại, không có phần kiểm tra nào chạy thêm lúc runtime.

## Ba quy tắc

1. Mỗi giá trị trong Rust đều có một **owner** (chủ sở hữu).
2. Tại một thời điểm chỉ có một chủ sở hữu.
3. Khi chủ sở hữu ra khỏi phạm vi, giá trị bị drop (huỷ).

## Phạm vi của biến

**Scope** (phạm vi) là đoạn chương trình mà biến còn hợp lệ: từ lúc khai báo đến hết khối `{}` chứa nó.

```rust
fn main() {
  {
    // greeting chưa tồn tại
    let greeting = "hello"; // hợp lệ từ đây
    println!("{greeting}");
  } // hết phạm vi, greeting không còn dùng được
}
```

Có hai mốc thời gian quan trọng: biến bắt đầu hợp lệ khi vào phạm vi, và hết hợp lệ khi ra khỏi phạm vi. Ở ví dụ trên, `greeting` là string literal (chuỗi ký tự cố định), nội dung được gắn thẳng vào chương trình.

## Kiểu `String`

Số nguyên, `bool` hay `char` có kích thước biết trước, nằm trên stack và chép rất rẻ. Muốn thấy ownership quản lý dữ liệu trên heap, ta cần một kiểu phức tạp hơn: `String`.

Chuỗi ký tự cố định không phù hợp mọi trường hợp: nó bất biến, và không phải nội dung nào cũng biết lúc viết code (ví dụ văn bản người dùng nhập). `String` quản lý bộ nhớ trên heap nên chứa được lượng văn bản chưa biết lúc biên dịch:

```rust
fn main() {
  let mut message = String::from("hello");
  message.push_str(", world!"); // nối thêm vào cuối
  println!("{message}"); // hello, world!
}
```

Dấu `::` cho phép đặt hàm `from` vào **namespace** (không gian tên) của kiểu `String`, thay vì phải đặt một tên riêng như `string_from`.

## Cấp phát và giải phóng bộ nhớ

Với chuỗi ký tự cố định, nội dung đã biết lúc biên dịch nên được gắn thẳng vào tệp thực thi: nhanh và gọn. Với `String`, muốn văn bản thay đổi và lớn lên được, phải cấp phát bộ nhớ trên heap, kéo theo hai việc:

- Xin bộ nhớ từ allocator lúc runtime.
- Trả bộ nhớ lại khi không dùng nữa.

Việc thứ nhất do `String::from` thực hiện. Việc thứ hai là chỗ các ngôn ngữ khác nhau. Có garbage collector thì bộ thu gom tự dọn. Không có thì lập trình viên phải tự gọi giải phóng, và rất dễ sai: quên thì lãng phí bộ nhớ, giải phóng quá sớm thì biến không còn hợp lệ, giải phóng hai lần thì thành lỗi. Mỗi lần cấp phát phải khớp đúng một lần giải phóng.

Rust chọn cách khác: bộ nhớ được trả lại tự động khi biến sở hữu nó ra khỏi phạm vi. Lúc đó Rust gọi hàm `drop`, nơi tác giả kiểu `String` đặt code trả bộ nhớ. Rust gọi `drop` tự động tại dấu ngoặc nhọn đóng khối:

```rust
fn main() {
  {
    let message = String::from("hello"); // hợp lệ từ đây
  } // hết phạm vi, message bị drop, bộ nhớ được trả lại
}
```

C++ gọi cách gắn tài nguyên với vòng đời của biến như vậy là RAII (Resource Acquisition Is Initialization).

## Gán giá trị mới

Quan hệ giữa phạm vi và việc giải phóng bộ nhớ cũng đúng theo chiều ngược lại: gán giá trị hoàn toàn mới cho biến đã có thì Rust gọi `drop` và giải phóng giá trị cũ ngay lập tức.

```rust
fn main() {
  let mut greeting = String::from("hello");
  greeting = String::from("ahoy"); // "hello" được giải phóng tại đây

  println!("{greeting}, world!"); // ahoy, world!
}
```

Sau khi gán, không còn gì tham chiếu tới giá trị ban đầu trên heap, nên nó ra khỏi phạm vi và bị dọn ngay.

## Nguồn

- [The Rust Book](https://doc.rust-lang.org/book/ch04-01-what-is-ownership.html#ownership-rules)
- [The Rust Book](https://doc.rust-lang.org/book/ch04-01-what-is-ownership.html#the-string-type)
- [The Rust Book](https://doc.rust-lang.org/book/ch04-01-what-is-ownership.html#memory-and-allocation)
- [The Rust Book](https://doc.rust-lang.org/book/ch04-01-what-is-ownership.html#scope-and-assignment)
