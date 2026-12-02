# Defining Modules to Control Scope and Privacy

**Module** (mô-đun) nhóm code liên quan trong một crate để dễ đọc và dễ tái sử dụng. Module đồng thời kiểm soát **privacy** (tính riêng tư): theo mặc định, code trong module là private (riêng tư) với bên ngoài. Item có thể được đánh dấu `pub` để trở thành public (công khai) và cho code bên ngoài dùng.

## Khai báo module

Module được khai báo bằng từ khóa `mod`, sau đó là tên và thân module trong ngoặc nhọn. Module lồng nhau được, và có thể chứa hàm, struct, enum, hằng số, trait.

Ví dụ nhà hàng, đặt trong `src/lib.rs`:

```rust
mod front_of_house {
    mod hosting {
        fn add_to_waitlist() {}

        fn seat_at_table() {}
    }

    mod serving {
        fn take_order() {}

        fn serve_order() {}

        fn take_payment() {}
    }
}
```

Module `front_of_house` mô phỏng khu vực phía trước nhà hàng; bên trong có module `hosting` (đón khách, xếp bàn) và `serving` (nhận món, phục vụ, thanh toán). Việc gom các hàm liên quan vào một module cho người đọc biết chúng thuộc cùng một nhóm chức năng, và cho người viết biết code mới nên đặt ở đâu.

## Cây module

Tệp `src/main.rs` và `src/lib.rs` được gọi là crate root vì nội dung của chúng tạo thành một module tên `crate` ở gốc cấu trúc module của crate. Cấu trúc đó là **module tree** (cây module):

```text
crate
└── front_of_house
    ├── hosting
    │   ├── add_to_waitlist
    │   └── seat_at_table
    └── serving
        ├── take_order
        ├── serve_order
        └── take_payment
```

Trong cây này:

- `hosting` nằm trong `front_of_house`, nên `hosting` là module con (child module) và `front_of_house` là module cha (parent module).
- `hosting` và `serving` cùng nằm trong một module cha, nên chúng là các sibling module (module anh em).
- Toàn bộ cây nằm dưới module ngầm định `crate`.

Cây module giống cây thư mục trong hệ thống tệp: module tổ chức code như thư mục tổ chức tệp, và cần có cách để chỉ ra vị trí của một item.

## Quy tắc nhanh

Sáu quy tắc tóm tắt cách compiler tìm và dùng module:

1. **Bắt đầu từ crate root.** Khi biên dịch, compiler tìm trong tệp crate root, thường là `src/lib.rs` với library crate và `src/main.rs` với binary crate.
2. **Khai báo module.** Trong crate root, viết `mod garden;` để khai báo module mới. Compiler tìm code của module theo thứ tự: ngay sau `mod garden` trong ngoặc nhọn, trong `src/garden.rs`, hoặc trong `src/garden/mod.rs`.
3. **Khai báo module con.** Trong tệp khác crate root, ví dụ `src/garden.rs`, viết `mod vegetables;`. Compiler tìm trong thư mục mang tên module cha: ngay sau khai báo trong ngoặc nhọn, trong `src/garden/vegetables.rs`, hoặc trong `src/garden/vegetables/mod.rs`.
4. **Đường dẫn tới code trong module.** Khi module đã thuộc crate, code ở bất kỳ đâu trong crate đều có thể tham chiếu tới item bằng path, miễn là privacy cho phép. Ví dụ kiểu `Asparagus` trong module `vegetables` có path `crate::garden::vegetables::Asparagus`.
5. **Private và public.** Code trong module là private với module cha theo mặc định. Dùng `pub mod` thay cho `mod` để module công khai; item bên trong module công khai cũng phải có `pub` trước khai báo của nó.
6. **Từ khóa `use`.** Trong một phạm vi, `use` tạo lối tắt tới item để khỏi viết lặp lại path dài. Sau `use crate::garden::vegetables::Asparagus;`, có thể viết ngắn gọn `Asparagus`.

Ví dụ đầy đủ với crate `backyard`:

```text
backyard
├── Cargo.lock
├── Cargo.toml
└── src
    ├── garden
    │   └── vegetables.rs
    ├── garden.rs
    └── main.rs
```

`src/main.rs`:

```rust
use crate::garden::vegetables::Asparagus;

pub mod garden;

fn main() {
    let plant = Asparagus {};
    println!("I'm growing {plant:?}!");
}
```

`src/garden.rs`:

```rust
pub mod vegetables;
```

`src/garden/vegetables.rs`:

```rust
#[derive(Debug)]
pub struct Asparagus {}
```

Dòng `pub mod garden;` kéo code trong `src/garden.rs` vào crate; dòng `pub mod vegetables;` trong tệp đó tiếp tục kéo code trong `src/garden/vegetables.rs`.

## Nguồn

- [The Rust Book](https://doc.rust-lang.org/book/ch07-02-defining-modules-to-control-scope-and-privacy.html#modules-cheat-sheet)
- [The Rust Book](https://doc.rust-lang.org/book/ch07-02-defining-modules-to-control-scope-and-privacy.html#grouping-related-code-in-modules)
