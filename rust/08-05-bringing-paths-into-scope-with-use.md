# Bringing Paths into Scope with the use Keyword

Viết path đầy đủ mỗi lần gọi hàm rất dài dòng. Từ khóa `use` tạo lối tắt cho một path trong phạm vi hiện tại, giống như tạo một liên kết tượng trưng trong hệ thống tệp:

```rust
mod front_of_house {
    pub mod hosting {
        pub fn add_to_waitlist() {}
    }
}

use crate::front_of_house::hosting;

pub fn eat_at_restaurant() {
    hosting::add_to_waitlist();
}
```

Sau dòng `use crate::front_of_house::hosting;`, tên `hosting` dùng được trong phạm vi của crate root như thể module này được định nghĩa ngay tại đó. Path đưa vào bằng `use` vẫn phải thỏa quy tắc privacy như mọi path khác.

## use chỉ có hiệu lực trong phạm vi của nó

`use` không lan sang module con. Nếu chuyển `eat_at_restaurant` vào module `customer`, đoạn code sau lỗi vì `hosting` không nằm trong phạm vi của `customer`:

```rust
mod front_of_house {
    pub mod hosting {
        pub fn add_to_waitlist() {}
    }
}

use crate::front_of_house::hosting;

mod customer {
    pub fn eat_at_restaurant() {
        hosting::add_to_waitlist();
    }
}
```

```console
error[E0433]: cannot find module or crate `hosting` in this scope
  --> src/lib.rs:11:9
   |
11 |         hosting::add_to_waitlist();
   |         ^^^^^^^ use of unresolved module or unlinked crate `hosting`
```

Cách sửa: đặt `use` bên trong module `customer`, hoặc dùng `super::hosting` để tham chiếu lối tắt ở module cha.

## Viết use theo quy ước

Với hàm, cách viết quen thuộc là đưa **module cha** vào phạm vi rồi gọi `module_cha::ham()`. Cách này vừa ngắn gọn vừa cho người đọc biết hàm không được định nghĩa ngay trong tệp hiện tại:

```rust
use crate::front_of_house::hosting;

pub fn eat_at_restaurant() {
    hosting::add_to_waitlist();
}
```

Đưa thẳng hàm vào phạm vi (`use crate::front_of_house::hosting::add_to_waitlist;`) cũng chạy được nhưng ít phổ biến hơn vì che mất nguồn gốc của hàm.

Với struct, enum và các item khác, cách viết quy ước là dùng path đầy đủ:

```rust
use std::collections::HashMap;

fn main() {
    let mut map = HashMap::new();
    map.insert(1, 2);
}
```

Ngoại lệ: nếu hai item cùng tên được đưa vào một phạm vi, Rust không phân biệt được. Khi đó phải dùng module cha để phân biệt:

```rust
use std::fmt;
use std::io;

fn function1() -> fmt::Result {
    Ok(())
}

fn function2() -> io::Result<()> {
    Ok(())
}
```

## Đổi tên bằng as

Từ khóa `as` gán một tên mới cho item được đưa vào phạm vi:

```rust
use std::fmt::Result;
use std::io::Result as IoResult;

fn function1() -> Result {
    Ok(())
}

fn function2() -> IoResult<()> {
    Ok(())
}
```

`IoResult` không xung đột với `Result` đã đưa vào từ `std::fmt`.

## Tái xuất bằng pub use

Tên đưa vào bằng `use` là private với phạm vi đó. Kết hợp `pub` với `use` cho code bên ngoài dùng tên đó như thể nó được định nghĩa tại đây. Cách này gọi là **re-export** (tái xuất):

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

Trước khi tái xuất, code bên ngoài phải gọi `restaurant::front_of_house::hosting::add_to_waitlist()` và `front_of_house` phải public. Sau khi tái xuất `hosting` từ crate root, code bên ngoài chỉ cần `restaurant::hosting::add_to_waitlist()`.

Tái xuất hữu ích khi cấu trúc nội bộ khác với cách người dùng nghĩ về thư viện. Nhà hàng có "khu trước" và "khu sau", nhưng thực khách không quan tâm cách tổ chức đó. `pub use` cho phép giữ một cấu trúc trong code và công bố một giao diện khác cho người dùng.

## Dùng crate bên ngoài

Các crate trên crates.io được khai báo trong `Cargo.toml`, ví dụ:

```toml
rand = "0.10.1"
```

Cargo tải package và các **dependency** (thư viện phụ thuộc) của nó về, sau đó `use` với path bắt đầu bằng tên crate:

```rust
use rand::prelude::*;

fn main() {
    let secret_number = rand::rng().random_range(1..=100);
    println!("The secret number is: {secret_number}");
}
```

Thư viện chuẩn `std` cũng là một crate bên ngoài package, nhưng đi kèm Rust nên không cần khai báo trong `Cargo.toml`. Vẫn phải `use` để đưa item vào phạm vi:

```rust
use std::collections::HashMap;
```

## Đường dẫn lồng nhau

Nhiều dòng `use` có chung phần đầu có thể gộp bằng **nested path** (đường dẫn lồng nhau): viết phần chung, thêm `::`, rồi ngoặc nhọn chứa các phần khác nhau:

```rust
use std::{cmp::Ordering, io};
```

Cách này thay cho hai dòng `use std::cmp::Ordering;` và `use std::io;`, và càng có lợi trong chương trình lớn.

Nếu một path là tiền tố của path kia, dùng `self` để chỉ chính module chung:

```rust
use std::io;
use std::io::Write;
```

gộp thành:

```rust
use std::io::{self, Write};
```

## Nhập bằng glob

Toán tử `*` (**glob operator**) đưa mọi item công khai tại một path vào phạm vi:

```rust
use std::collections::*;
```

Cần thận trọng: glob làm khó biết tên nào đang có trong phạm vi và chúng được định nghĩa ở đâu. Khi dependency thêm định nghĩa mới, tập tên được nhập cũng đổi theo và có thể gây lỗi biên dịch khi nâng cấp.

Glob thường được dùng trong test để đưa mọi thứ cần kiểm tra vào module `tests`. Nó cũng xuất hiện trong pattern **prelude** — nhóm item được nhập sẵn ở mọi chương trình Rust.

## Nguồn

- [The Rust Book](https://doc.rust-lang.org/book/ch07-04-bringing-paths-into-scope-with-the-use-keyword.html#bringing-paths-into-scope-with-the-use-keyword)
- [The Rust Book](https://doc.rust-lang.org/book/ch07-04-bringing-paths-into-scope-with-the-use-keyword.html#creating-idiomatic-use-paths)
- [The Rust Book](https://doc.rust-lang.org/book/ch07-04-bringing-paths-into-scope-with-the-use-keyword.html#providing-new-names-with-the-as-keyword)
- [The Rust Book](https://doc.rust-lang.org/book/ch07-04-bringing-paths-into-scope-with-the-use-keyword.html#re-exporting-names-with-pub-use)
- [The Rust Book](https://doc.rust-lang.org/book/ch07-04-bringing-paths-into-scope-with-the-use-keyword.html#using-external-packages)
- [The Rust Book](https://doc.rust-lang.org/book/ch07-04-bringing-paths-into-scope-with-the-use-keyword.html#using-nested-paths-to-clean-up-use-lists)
- [The Rust Book](https://doc.rust-lang.org/book/ch07-04-bringing-paths-into-scope-with-the-use-keyword.html#importing-items-with-the-glob-operator)
