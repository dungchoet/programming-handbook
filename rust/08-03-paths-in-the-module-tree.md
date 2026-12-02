# Paths for Referring to an Item in the Module Tree

Để gọi một item trong cây module, Rust dùng **path** (đường dẫn), tương tự cách hệ thống tệp dùng đường dẫn để chỉ tới một tệp. Có hai loại path:

| Loại                                    | Bắt đầu bằng                                                    | Ví dụ                                             |
| --------------------------------------- | --------------------------------------------------------------- | ------------------------------------------------- |
| **Absolute path** (đường dẫn tuyệt đối) | `crate` với code trong crate hiện tại, hoặc tên crate bên ngoài | `crate::front_of_house::hosting::add_to_waitlist` |
| **Relative path** (đường dẫn tương đối) | `self`, `super`, hoặc một tên trong module hiện tại             | `front_of_house::hosting::add_to_waitlist`        |

Sau phần bắt đầu, path gồm một hoặc nhiều tên cách nhau bằng `::`.

Ví dụ trong `src/lib.rs`:

```rust
mod front_of_house {
    mod hosting {
        fn add_to_waitlist() {}
    }
}

pub fn eat_at_restaurant() {
    // Đường dẫn tuyệt đối
    crate::front_of_house::hosting::add_to_waitlist();

    // Đường dẫn tương đối
    front_of_house::hosting::add_to_waitlist();
}
```

Hàm `eat_at_restaurant` là một phần API công khai của thư viện nên được đánh dấu `pub`. Hai câu lệnh trên có path đúng, nhưng đoạn code **chưa biên dịch được**: module `hosting` đang là private. Việc mở quyền truy cập bằng `pub` được trình bày ở [Exposing Paths with the pub Keyword](08-04-exposing-paths-with-pub.md).

## Chọn đường dẫn tuyệt đối hay tương đối

Cả hai loại đều hợp lệ; lựa chọn phụ thuộc vào việc code định nghĩa và code gọi có khả năng được di chuyển cùng nhau hay không:

- Nếu module chứa item và code gọi thường được di chuyển **cùng nhau**, đường dẫn tương đối ít phải sửa hơn.
- Nếu code định nghĩa và code gọi thường được di chuyển **độc lập**, đường dẫn tuyệt đối ổn định hơn.

Ví dụ, nếu `front_of_house` và `eat_at_restaurant` cùng được chuyển vào một module mới tên `customer_experience`, đường dẫn tuyệt đối phải sửa còn đường dẫn tương đối vẫn đúng. Ngược lại, nếu chỉ `eat_at_restaurant` được chuyển vào module `dining`, đường dẫn tương đối phải sửa còn đường dẫn tuyệt đối vẫn đúng.

The Rust Book thường ưu tiên đường dẫn tuyệt đối, vì code định nghĩa và code gọi có nhiều khả năng được di chuyển độc lập hơn là cùng nhau.

## Nguồn

- [The Rust Book](https://doc.rust-lang.org/book/ch07-03-paths-for-referring-to-an-item-in-the-module-tree.html#paths-for-referring-to-an-item-in-the-module-tree)
