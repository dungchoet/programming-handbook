# Packages, Crates, and Modules

Khi chương trình lớn dần, để mọi thứ trong một tệp sẽ khó đọc, khó tìm chỗ sửa và khó tái sử dụng. Rust tổ chức code bằng **module system** (hệ thống module): chia code thành các đơn vị nhỏ, đặt tên cho chúng, và quy định phần nào được dùng từ bên ngoài.

Module cũng cho phép **encapsulation** (đóng gói): code bên ngoài gọi chức năng qua giao diện công khai mà không cần biết chi tiết cài đặt bên trong. Nhờ vậy, phần cài đặt có thể thay đổi mà không phá vỡ code đang dùng nó.

Hệ thống này gồm bốn khái niệm:

| Khái niệm                    | Vai trò                                                     |
| ---------------------------- | ----------------------------------------------------------- |
| **Package** (gói)            | Tính năng của Cargo để biên dịch, kiểm thử và chia sẻ crate |
| **Crate** (gói thư viện)     | Cây module tạo ra một thư viện hoặc chương trình chạy được  |
| **Module** (mô-đun) và `use` | Kiểm soát cách tổ chức, phạm vi và tính riêng tư của path   |
| **Path** (đường dẫn)         | Cách gọi tên một **item** (mục) như struct, hàm hay module  |

Chương này gồm:

- [Packages and Crates](08-01-packages-and-crates.md): phân biệt binary crate, library crate, crate root và cách Cargo sắp xếp thư mục.
- [Defining Modules to Control Scope and Privacy](08-02-defining-modules.md): khai báo module, cây module và quy tắc kiểm soát phạm vi, tính riêng tư.
- [Paths for Referring to an Item in the Module Tree](08-03-paths-in-the-module-tree.md): đường dẫn tuyệt đối và tương đối để gọi tới một item.
- [Exposing Paths with the pub Keyword](08-04-exposing-paths-with-pub.md): mở quyền truy cập bằng `pub`, dùng `super`, và cách `pub` áp dụng cho struct, enum.
- [Bringing Paths into Scope with the use Keyword](08-05-bringing-paths-into-scope-with-use.md): rút ngắn đường dẫn bằng `use`, đổi tên bằng `as`, tái xuất bằng `pub use`, đường dẫn lồng nhau và glob.
- [Separating Modules into Different Files](08-06-separating-modules-into-files.md): tách module ra tệp riêng khi module phình to.

## Ghi nhớ

| Cú pháp                   | Công dụng                                                   |
| ------------------------- | ----------------------------------------------------------- |
| `cargo new ten`           | Tạo package mới                                             |
| `mod ten { ... }`         | Khai báo module với thân nằm ngay trong tệp hiện tại        |
| `mod ten;`                | Khai báo module, nội dung nằm ở tệp khác                    |
| `pub mod ten`             | Module công khai cho module cha và bên ngoài                |
| `crate::...`              | Đường dẫn tuyệt đối tính từ gốc crate                       |
| `self::...`, `super::...` | Đường dẫn tương đối tính từ module hiện tại hoặc module cha |
| `use path;`               | Đưa tên vào phạm vi hiện tại                                |
| `pub use path;`           | Tái xuất tên cho code bên ngoài dùng                        |
| `use path::*;`            | Đưa mọi item công khai của path vào phạm vi                 |

## Nguồn

- [The Rust Book](https://doc.rust-lang.org/book/ch07-00-managing-growing-projects-with-packages-crates-and-modules.html)
