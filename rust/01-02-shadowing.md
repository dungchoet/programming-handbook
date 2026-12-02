# Shadowing

## Khái niệm

Có thể khai báo biến mới **trùng tên** với biến cũ bằng cách dùng lại `let`. Biến cũ bị **shadowed** (che khuất): từ đó trở đi, tên đó trỏ tới biến mới cho đến khi biến mới bị che tiếp hoặc hết phạm vi.

Xem ví dụ sau:

```rust
fn main() {
  let x = 5;
  let x = x + 1; // x = 6

  println!("The value of x is: {x}"); // x = 6
}
```

Cụ thể:

1. `let x = 5` tạo ô nhớ A. `let x = x + 1` đọc A, tính toán, rồi tạo ô nhớ B. Chúng là hai thực thể riêng biệt, chỉ tình cờ trùng tên.
2. Trình biên dịch luôn chọn biến gần nhất trong phạm vi hiện tại. Ô nhớ B "che khuất" ô nhớ A. Từ dòng khai báo thứ hai trở đi, mọi lệnh dùng `x` đều trỏ vào B.
3. Bạn không thể gọi lại biến `x` đầu tiên bằng cái tên `x` được nữa
4. Biến `x` của ô nhớ A vẫn giữ nguyên giá trị 5. Bạn chỉ tạo biến mới đè lên tên cũ.

> **Lưu ý:** Trong cùng một phạm vi, sau khi biến `x` thứ hai shadow biến `x` thứ nhất, bạn không thể gọi lại biến `x` thứ nhất bằng tên `x` nữa. Rust không có cú pháp nào để trỏ ngược về biến đã bị che khuất trong cùng phạm vi.

## Shadowing và mutability

Hai điểm khác biệt giữa kỹ thuật shadowing và mutable:

- Dùng `mut` ghi đè giá trị của ô nhớ, Shadowing **tạo ô nhớ mới**
- Shadowing cho phép thay đổi cả kiểu dữ liệu vì khởi tạo ô nhớ mới, ví dụ:

```rust
// Minh họa cách dùng biến đúng với shadowing
// Hai biến `spaces` khác nhau về kiểu dữ liệu và giá trị mặc dù trùng tên
let spaces = "   ";        // chuỗi ký tự
let spaces = spaces.len(); // kiểu số

// Minh họa cách dùng biến sai
// `mut` giữ nguyên kiểu dữ liệu ban đầu của ô nhớ.
let mut spaces = "   ";   // chuỗi ký tự
spaces = spaces.len();    // kiểu số
```

## Phạm vi của shadowing

Shadowing không xóa biến cũ - nó chỉ tạm thời che khuất biến đó. Khi thoát khỏi khối `{}` nơi biến mới được khai báo, biến bị che khuất hiện hình trở lại, mang đúng giá trị cũ của nó.

Cơ chế này cho phép tái sử dụng một cái tên qua nhiều bước biến đổi dữ liệu, mà vẫn kiểm soát được chính xác biến nào đang "sống" tại mỗi thời điểm, không cần lo lắng về việc vô tình ghi đè hay rò rỉ giá trị ra ngoài phạm vi mong muốn.

Xem ví dụ sau:

```rust
fn main() {
  let x = 5;              // x #1 = 5
  let x = x + 1;          // x #2 = 6, che khuất x #1, đọc giá trị từ x #1 (= 5)

  {
    let x = x * 2;      // x #3 = 12, che khuất x #2, đọc giá trị từ x #2 (= 6)
    println!("The value of x in the inner scope is: {x}"); // in ra 12
  }                       // thoát block x #3 bị hủy

  println!("The value of x is: {x}"); // in ra 6 của x #2
}
```

## Nguồn

- [The Rust Book](https://doc.rust-lang.org/book/ch03-01-variables-and-mutability.html#shadowing)
