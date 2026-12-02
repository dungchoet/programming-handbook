# Structs

**Struct** (cấu trúc) là kiểu dữ liệu tùy chỉnh gom nhiều giá trị liên quan thành một nhóm có ý nghĩa và đặt tên cho từng phần. Nếu đã quen lập trình hướng đối tượng, có thể xem struct giống phần thuộc tính dữ liệu của một **object** (đối tượng).

So với [tuple](02-04-tuple.md), struct cũng gom nhiều giá trị có thể khác kiểu, nhưng mỗi phần có tên riêng. Nhờ vậy không phải dựa vào thứ tự để truy cập, và code dễ đọc hơn.

Chương này gồm:

- [Định nghĩa và khởi tạo struct](06-01-defining-and-instantiating-structs.md): khai báo `struct`, tạo instance, truy cập và sửa field.
- [Field init shorthand](06-02-field-init-shorthand.md): viết gọn khi tên tham số trùng tên field.
- [Struct update syntax](06-03-struct-update-syntax.md): tạo instance mới từ phần lớn dữ liệu của instance cũ.
- [Tuple structs](06-04-tuple-structs.md): struct có tên kiểu nhưng field không tên.
- [Unit-like structs](06-05-unit-like-structs.md): struct không có field nào.
- [Ownership của dữ liệu trong struct](06-06-struct-ownership.md): vì sao struct thường dùng kiểu sở hữu như `String`.
- [Ví dụ: hình chữ nhật](06-07-example-rectangle.md): refactor từ biến rời sang tuple rồi sang struct.
- [Derived traits và Debug](06-08-derived-traits-and-debug.md): in giá trị struct bằng `#[derive(Debug)]`, `{:?}` và `dbg!`.
- [Methods](06-09-methods.md): hàm gắn với instance, nhận `self` làm tham số đầu.
- [Associated functions](06-10-associated-functions.md): hàm gắn với kiểu nhưng không cần instance.

## Ghi nhớ

| Cú pháp                              | Công dụng                                     |
| ------------------------------------ | --------------------------------------------- |
| `struct Ten { field: Kieu }`         | Định nghĩa struct có tên cho từng field       |
| `Ten { field: value }`               | Tạo một instance                              |
| `Ten { field, ..other }`             | Struct update syntax: lấy phần còn lại từ `other` |
| `struct Ten(Kieu1, Kieu2);`          | Tuple struct: field không tên, chỉ có kiểu    |
| `struct Ten;`                        | Unit-like struct: không có field              |
| `impl Ten { fn f(&self) {} }`        | Khối `impl` chứa method và associated function |
| `#[derive(Debug)]`                   | Tự sinh cài đặt trait `Debug` để in giá trị   |

## Nguồn

- [The Rust Book](https://doc.rust-lang.org/book/ch05-00-structs.html)
