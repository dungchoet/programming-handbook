# Separating Modules into Different Files

Khi module phình to, để tất cả trong `src/lib.rs` hoặc `src/main.rs` sẽ khó đọc. Rust cho phép tách module ra tệp riêng; tên tệp và thư mục phản ánh vị trí của module trong cây module.

Giả sử `src/lib.rs` đang chứa các module của nhà hàng, gồm cả tái xuất:

```rust
mod front_of_house {
    pub mod hosting {
        pub fn add_to_waitlist() {}
    }
}

pub use crate::front_of_house::hosting;

pub fn eat_at_restaurant() {
    hosting::add_to_waitlist();
}
```

## Tách module cấp một

Xóa thân module `front_of_house`, chỉ giữ lại khai báo:

```rust
mod front_of_house;

pub use crate::front_of_house::hosting;

pub fn eat_at_restaurant() {
    hosting::add_to_waitlist();
}
```

Rồi đặt nội dung cũ vào tệp `src/front_of_house.rs`:

```rust
pub mod hosting {
    pub fn add_to_waitlist() {}
}
```

Compiler biết tìm tệp này nhờ khai báo `mod front_of_house;` trong crate root.

## Tách module con

Module `hosting` là con của `front_of_house`, không phải con của crate root. Vì vậy tệp của nó nằm trong thư mục mang tên module cha, `src/front_of_house/`.

Đổi `src/front_of_house.rs` thành chỉ còn khai báo:

```rust
pub mod hosting;
```

Rồi tạo `src/front_of_house/hosting.rs` với nội dung:

```rust
pub fn add_to_waitlist() {}
```

Nếu đặt `hosting.rs` ngay trong `src/`, compiler sẽ hiểu đó là module `hosting` khai báo từ crate root, không phải module con của `front_of_house`. Quy tắc tìm tệp của compiler làm cho cấu trúc thư mục phản chiếu đúng cây module.

## mod không phải lệnh include

Một tệp chỉ được nạp vào cây module **một lần**, tại chỗ có khai báo `mod`. Sau khi compiler biết tệp thuộc dự án và biết vị trí của nó trong cây, các tệp khác tham chiếu tới code trong đó bằng path. `mod` không phải thao tác "include" nội dung tệp như ở một số ngôn ngữ khác.

## Đường dẫn tệp thay thế

Rust còn hỗ trợ kiểu cũ dùng tệp `mod.rs`:

- Module `front_of_house` khai báo trong crate root có thể nằm ở `src/front_of_house.rs` (kiểu mới) hoặc `src/front_of_house/mod.rs` (kiểu cũ).
- Module con `hosting` của `front_of_house` có thể nằm ở `src/front_of_house/hosting.rs` (kiểu mới) hoặc `src/front_of_house/hosting/mod.rs` (kiểu cũ).

Dùng cả hai kiểu cho **cùng một** module sẽ gây lỗi biên dịch. Dùng hai kiểu cho các module khác nhau trong cùng dự án thì hợp lệ, nhưng dễ làm người đọc khó theo dõi; nên chọn một kiểu thống nhất.

## Tổng kết

- Package chứa nhiều crate, tối đa một library crate.
- Crate là cây module tạo ra thư viện hoặc chương trình chạy được.
- Module nhóm code liên quan và kiểm soát privacy; mặc định item là private, `pub` để công khai.
- Path tuyệt đối bắt đầu từ `crate` hoặc tên crate bên ngoài; path tương đối bắt đầu từ `self`, `super` hoặc tên trong module hiện tại.
- `use` tạo lối tắt trong phạm vi; `pub use` tái xuất cho code bên ngoài.
- Module có thể tách ra tệp riêng, với cấu trúc thư mục phản chiếu cây module.

## Nguồn

- [The Rust Book](https://doc.rust-lang.org/book/ch07-05-separating-modules-into-different-files.html#separating-modules-into-different-files)
- [The Rust Book](https://doc.rust-lang.org/book/ch07-05-separating-modules-into-different-files.html#alternate-file-paths)
