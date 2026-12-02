# Defining and Instantiating Structs

Struct tương tự [tuple](02-04-tuple.md): cả hai gom nhiều giá trị liên quan, và các phần có thể khác kiểu. Khác tuple ở chỗ mỗi phần dữ liệu có tên, gọi là **field** (trường). Có tên nghĩa là không phải nhớ thứ tự khai báo hay truy cập.

## Định nghĩa struct

Dùng từ khóa `struct`, đặt tên cho kiểu, rồi khai báo tên và kiểu của từng field trong ngoặc nhọn:

```rust
struct User {
  active: bool,
  username: String,
  email: String,
  sign_in_count: u64,
}
```

Tên struct nên mô tả ý nghĩa của nhóm dữ liệu được gom lại. Bản thân định nghĩa chỉ là **template** (bản mẫu) cho kiểu, chưa chứa dữ liệu cụ thể.

## Tạo instance

**Instance** (thể hiện) là một giá trị cụ thể của struct. Tạo instance bằng cách ghi tên struct rồi các cặp `field: value`:

```rust
fn main() {
  let user1 = User {
    active: true,
    username: String::from("someusername123"),
    email: String::from("someone@example.com"),
    sign_in_count: 1,
  };
}
```

Các field không cần liệt kê theo đúng thứ tự đã khai báo. Định nghĩa struct giống bản mẫu chung; instance điền dữ liệu cụ thể vào bản mẫu đó.

## Truy cập và sửa field

Dùng **dot notation** (ký pháp dấu chấm) để lấy giá trị: `user1.email`.

Muốn sửa field, instance phải khai báo bằng `mut`:

```rust
fn main() {
  let mut user1 = User {
    active: true,
    username: String::from("someusername123"),
    email: String::from("someone@example.com"),
    sign_in_count: 1,
  };

  user1.email = String::from("anotheremail@example.com");
}
```

Cả instance phải khả biến; Rust không cho đánh dấu khả biến riêng một vài field.

## Trả instance từ hàm

Biểu thức tạo instance có thể đứng cuối thân hàm để ngầm trả về instance mới:

```rust
fn build_user(email: String, username: String) -> User {
  User {
    active: true,
    username: username,
    email: email,
    sign_in_count: 1,
  }
}
```

Cách viết `username: username` lặp lại tên field và tên biến; mục [Field init shorthand](06-02-field-init-shorthand.md) trình bày cách viết gọn hơn.

## Nguồn

- [The Rust Book](https://doc.rust-lang.org/book/ch05-01-defining-structs.html#defining-and-instantiating-structs)
