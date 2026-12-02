# Defining an Enum

Struct gom các field liên quan; enum liệt kê các khả năng của một giá trị. Ví dụ, một địa chỉ IP chỉ có thể thuộc hai chuẩn: version four hoặc version six. Vì đó là tất cả khả năng, có thể liệt kê chúng:

```rust
enum IpAddrKind {
  V4,
  V6,
}
```

`IpAddrKind` giờ là kiểu dữ liệu tùy chỉnh dùng được ở nơi khác. `V4` và `V6` là các **variant** (biến thể).

## Tạo giá trị

Tạo giá trị bằng tên enum, hai dấu hai chấm và tên variant:

```rust
fn main() {
  let four = IpAddrKind::V4;
  let six = IpAddrKind::V6;

  route(IpAddrKind::V4);
  route(IpAddrKind::V6);
}

fn route(ip_kind: IpAddrKind) {}
```

Variant được đặt trong namespace của enum, phân cách bằng `::`. Nhờ vậy `IpAddrKind::V4` và `IpAddrKind::V6` cùng kiểu `IpAddrKind`, nên hàm `route` nhận được cả hai.

## Gắn dữ liệu vào variant

Ở trên mới biết loại địa chỉ, chưa có địa chỉ thật. Có thể ghép enum với struct:

```rust
struct IpAddr {
  kind: IpAddrKind,
  address: String,
}

let home = IpAddr {
  kind: IpAddrKind::V4,
  address: String::from("127.0.0.1"),
};
```

Cách gọn hơn là gắn dữ liệu trực tiếp vào từng variant:

```rust
enum IpAddr {
  V4(String),
  V6(String),
}

let home = IpAddr::V4(String::from("127.0.0.1"));
let loopback = IpAddr::V6(String::from("::1"));
```

Tên variant đồng thời là **constructor** (hàm khởi tạo) tự sinh: `IpAddr::V4(...)` là lời gọi hàm nhận `String` và trả về `IpAddr`.

## Mỗi variant một kiểu dữ liệu

Các variant có thể mang kiểu và lượng dữ liệu khác nhau:

```rust
enum IpAddr {
  V4(u8, u8, u8, u8),
  V6(String),
}

let home = IpAddr::V4(127, 0, 0, 1);
let loopback = IpAddr::V6(String::from("::1"));
```

Điều này không làm được nếu chỉ dùng struct. Thư viện chuẩn cũng định nghĩa `IpAddr` theo cách tương tự, với `Ipv4Addr` và `Ipv6Addr` là struct bên trong variant.

Một ví dụ khác, mỗi variant chứa dạng dữ liệu khác nhau:

```rust
enum Message {
  Quit,
  Move { x: i32, y: i32 },
  Write(String),
  ChangeColor(i32, i32, i32),
}
```

- `Quit`: không có dữ liệu.
- `Move`: có field có tên, giống struct.
- `Write`: chứa một `String`.
- `ChangeColor`: chứa ba `i32`.

Nếu tách thành bốn struct riêng, mỗi struct là một kiểu khác nhau và không thể viết một hàm nhận chung. Bốn variant của `Message` thì cùng một kiểu.

## Method trên enum

Giống struct, enum cũng dùng được khối `impl`:

```rust
impl Message {
  fn call(&self) {
    // thân method
  }
}

let m = Message::Write(String::from("hello"));
m.call();
```

Khi `m.call()` chạy, `self` trong thân method là `m`.

## Nguồn

- [The Rust Book](https://doc.rust-lang.org/book/ch06-01-defining-an-enum.html#defining-an-enum)
