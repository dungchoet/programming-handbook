# To panic! or Not to panic!

Khi code panic, không có cách phục hồi. Khi trả `Result`, bên gọi có quyền chọn: thử phục hồi theo cách phù hợp, hoặc coi lỗi đó là không thể phục hồi và tự gọi `panic!`. Vì vậy, trả `Result` là lựa chọn mặc định tốt cho hàm có khả năng thất bại.

## Ví dụ, prototype và test

Trong ví dụ minh họa, prototype hoặc test, dùng `unwrap` và `expect` lại hợp lý:

- Ví dụ minh họa khái niệm không nên bị làm rối bởi code xử lý lỗi đầy đủ.
- Prototype chưa cần quyết định cách xử lý lỗi; `unwrap` đánh dấu chỗ cần sửa sau.
- Nếu một bước trong test thất bại, ta muốn cả test thất bại; panic chính là cách test báo thất bại.

## Khi có nhiều thông tin hơn compiler

Đôi khi logic của ta bảo đảm một `Result` luôn là `Ok`, nhưng compiler không hiểu được điều đó. Ví dụ, một địa chỉ IP viết cứng luôn hợp lệ:

```rust
use std::net::IpAddr;

fn main() {
  let home: IpAddr = "127.0.0.1"
    .parse()
    .expect("Hardcoded IP address should be valid");
}
```

`parse` vẫn trả `Result` vì về lý thuyết chuỗi đầu vào có thể sai. Ta kiểm tra bằng mắt rằng chuỗi luôn đúng nên dùng `expect` kèm lý do. Nếu sau này địa chỉ đến từ người dùng, phải xử lý `Result` cẩn thận hơn.

## Hướng dẫn xử lý lỗi

Nên panic khi code có thể rơi vào **bad state** (trạng thái xấu) — một giả định, bảo đảm, **contract** (hợp đồng) hoặc **invariant** (bất biến) bị phá vỡ — và ít nhất một trong các điều sau đúng:

- Trạng thái đó là bất ngờ, không phải chuyện thỉnh thoảng vẫn xảy ra như người dùng nhập sai định dạng.
- Code phía sau phải dựa vào việc trạng thái xấu không tồn tại, thay vì kiểm tra lại ở mọi bước.
- Không có cách tốt để mã hóa thông tin đó vào kiểu dữ liệu.

Ngược lại, khi thất bại là điều dự kiến (parser nhận dữ liệu sai, HTTP request bị giới hạn tốc độ), nên trả `Result` để bên gọi quyết định.

Nếu tiếp tục chạy với dữ liệu không hợp lệ có thể gây mất an toàn, nên kiểm tra và panic. Đây là lý do thư viện chuẩn panic khi truy cập bộ nhớ ngoài phạm vi: truy cập vùng nhớ không thuộc cấu trúc dữ liệu là một **vulnerability** (lỗ hổng bảo mật) phổ biến.

Việc kiểm tra ở mọi hàm sẽ rất dài dòng. Hệ thống kiểu giúp giảm bớt: tham số kiểu `u32` thì không thể âm; tham số không phải `Option<T>` thì chắc chắn có giá trị, nên không cần xử lý trường hợp `None`.

## Kiểu tùy chỉnh để xác thực

Có thể đẩy **validation** (xác thực) vào hàm khởi tạo của một kiểu mới. Ví dụ, kiểu `Guess` chỉ chấp nhận giá trị từ 1 đến 100:

```rust
pub struct Guess {
  value: i32,
}

impl Guess {
  pub fn new(value: i32) -> Guess {
    if value < 1 || value > 100 {
      panic!("Guess value must be between 1 and 100, got {value}.");
    }

    Guess { value }
  }

  pub fn value(&self) -> i32 {
    self.value
  }
}
```

Trường `value` để private, nên code bên ngoài buộc phải đi qua `Guess::new`. Hàm nào nhận `Guess` có thể tin rằng giá trị đã được kiểm tra mà không cần kiểm tra lại. Method `value` là một getter để đọc dữ liệu.

## Nguồn

- [The Rust Book](https://doc.rust-lang.org/book/ch09-03-to-panic-or-not-to-panic.html#to-panic-or-not-to-panic)
- [The Rust Book](https://doc.rust-lang.org/book/ch09-03-to-panic-or-not-to-panic.html#examples-prototype-code-and-tests)
- [The Rust Book](https://doc.rust-lang.org/book/ch09-03-to-panic-or-not-to-panic.html#when-you-have-more-information-than-the-compiler)
- [The Rust Book](https://doc.rust-lang.org/book/ch09-03-to-panic-or-not-to-panic.html#guidelines-for-error-handling)
- [The Rust Book](https://doc.rust-lang.org/book/ch09-03-to-panic-or-not-to-panic.html#custom-types-for-validation)
