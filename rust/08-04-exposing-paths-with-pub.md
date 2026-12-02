# Exposing Paths with the pub Keyword

Trong Rust, mọi item — hàm, method, struct, enum, module, hằng số — đều là private với module cha theo mặc định. Muốn giữ một item private, chỉ cần đặt nó trong module. Quy tắc chiều truy cập như sau:

- Item trong module **cha** không dùng được item private bên trong module **con**.
- Item trong module **con** dùng được item của các module **tổ tiên**.

Cách nói khác: module con che giấu chi tiết cài đặt với bên ngoài nhưng vẫn nhìn thấy ngữ cảnh đã định nghĩa ra nó.

Với ví dụ nhà hàng ở [Defining Modules to Control Scope and Privacy](08-02-defining-modules.md), đoạn code sau không biên dịch được vì `hosting` là private:

```console
error[E0603]: module `hosting` is private
 --> src/lib.rs:9:28
  |
9 |     crate::front_of_house::hosting::add_to_waitlist();
  |                            ^^^^^^^ private module
```

## Mở quyền truy cập bằng pub

Thêm `pub` trước `mod hosting`:

```rust
mod front_of_house {
    pub mod hosting {
        fn add_to_waitlist() {}
    }
}

// -- snip --
pub fn eat_at_restaurant() {
    // Đường dẫn tuyệt đối
    crate::front_of_house::hosting::add_to_waitlist();

    // Đường dẫn tương đối
    front_of_house::hosting::add_to_waitlist();
}
```

Vẫn còn lỗi, nhưng lần này là về hàm:

```console
error[E0603]: function `add_to_waitlist` is private
  --> src/lib.rs:10:37
   |
10 |     crate::front_of_house::hosting::add_to_waitlist();
   |                                     ^^^^^^^^^^^^^^^ private function
```

`pub mod hosting` chỉ làm **module** công khai, không làm công khai các item bên trong. Module giống như một thùng chứa: mở nắp thùng không có nghĩa là mọi thứ trong thùng đều được lấy ra. Phải thêm `pub` cho cả hàm:

```rust
mod front_of_house {
    pub mod hosting {
        pub fn add_to_waitlist() {}
    }
}

// -- snip --
pub fn eat_at_restaurant() {
    // Đường dẫn tuyệt đối
    crate::front_of_house::hosting::add_to_waitlist();

    // Đường dẫn tương đối
    front_of_house::hosting::add_to_waitlist();
}
```

Đoạn code này biên dịch được vì:

- Với đường dẫn tuyệt đối: bắt đầu từ `crate`. `front_of_house` nằm trong crate root và tuy không public, `eat_at_restaurant` nằm cùng module với nó nên được phép tham chiếu. Tiếp theo `hosting` là `pub` và module cha truy cập được; cuối cùng `add_to_waitlist` là `pub` và module cha của nó cũng truy cập được.
- Với đường dẫn tương đối: lập luận tương tự, chỉ khác là bắt đầu từ `front_of_house` thay vì crate root.

Nếu thư viện được chia sẻ cho dự án khác, các item public tạo thành **public API** — hợp đồng với người dùng thư viện. Thay đổi API công khai cần cân nhắc kỹ vì có thể làm hỏng code đang phụ thuộc vào nó.

## Package vừa có binary vừa có library

Một package có thể có cả `src/main.rs` (binary crate root) và `src/lib.rs` (library crate root), cả hai cùng mang tên package. Cách làm phổ biến:

- Giữ binary crate thật mỏng, chỉ đủ để khởi động chương trình và gọi code trong library crate.
- Đặt cây module trong `src/lib.rs`; các item public ở đó được binary crate dùng bằng path bắt đầu từ tên package.
- Binary crate dùng library crate giống như một crate bên ngoài: chỉ truy cập được API công khai. Điều này giúp thiết kế API tốt hơn vì bạn vừa là người viết vừa là người dùng.

## Bắt đầu đường dẫn tương đối bằng super

`super` bắt đầu một đường dẫn tương đối từ module cha, tương tự `..` trong hệ thống tệp:

```rust
fn deliver_order() {}

mod back_of_house {
    fn fix_incorrect_order() {
        cook_order();
        super::deliver_order();
    }

    fn cook_order() {}
}
```

`fix_incorrect_order` nằm trong `back_of_house`, nên `super` trỏ tới module cha, ở đây là `crate`, nơi có `deliver_order`. Hai hàm này gắn với nhau và có khả năng được di chuyển cùng nhau, nên dùng `super` giúp giảm số chỗ phải sửa nếu sau này tổ chức lại cây module.

## Struct và enum công khai

`pub` trước một struct làm struct công khai, nhưng **các field vẫn private**; từng field phải được đánh dấu `pub` riêng. Ví dụ:

```rust
mod back_of_house {
    pub struct Breakfast {
        pub toast: String,
        seasonal_fruit: String,
    }

    impl Breakfast {
        pub fn summer(toast: &str) -> Breakfast {
            Breakfast {
                toast: String::from(toast),
                seasonal_fruit: String::from("peaches"),
            }
        }
    }
}

pub fn eat_at_restaurant() {
    let mut meal = back_of_house::Breakfast::summer("Rye");
    meal.toast = String::from("Wheat");
    println!("I'd like {} toast please", meal.toast);

    // Dòng sau không biên dịch được vì `seasonal_fruit` là private:
    // meal.seasonal_fruit = String::from("blueberries");
}
```

Vì `toast` public, `eat_at_restaurant` đọc và ghi được field này bằng ký pháp dấu chấm. `seasonal_fruit` private nên không truy cập được từ ngoài module. Do `Breakfast` có field private, nó cần một associated function công khai như `summer` để tạo giá trị; nếu không, code bên ngoài không thể khởi tạo `Breakfast` vì không đặt được field private.

Enum khác struct: chỉ cần `pub` trước `enum` là **mọi variant** trở thành công khai:

```rust
mod back_of_house {
    pub enum Appetizer {
        Soup,
        Salad,
    }
}

pub fn eat_at_restaurant() {
    let order1 = back_of_house::Appetizer::Soup;
    let order2 = back_of_house::Appetizer::Salad;
}
```

Lý do: enum không hữu ích nếu variant bị ẩn, và việc phải đánh dấu `pub` cho từng variant sẽ rất phiền. Struct thì thường vẫn hữu ích khi field private, nên field theo quy tắc private mặc định.

## Nguồn

- [The Rust Book](https://doc.rust-lang.org/book/ch07-03-paths-for-referring-to-an-item-in-the-module-tree.html#exposing-paths-with-the-pub-keyword)
- [The Rust Book](https://doc.rust-lang.org/book/ch07-03-paths-for-referring-to-an-item-in-the-module-tree.html#best-practices-for-packages-with-a-binary-and-a-library)
- [The Rust Book](https://doc.rust-lang.org/book/ch07-03-paths-for-referring-to-an-item-in-the-module-tree.html#starting-relative-paths-with-super)
- [The Rust Book](https://doc.rust-lang.org/book/ch07-03-paths-for-referring-to-an-item-in-the-module-tree.html#making-structs-and-enums-public)
