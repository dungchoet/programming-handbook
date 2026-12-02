# Hash Maps

**Hash map** (bảng băm) (`HashMap<K, V>`) lưu ánh xạ từ **key** (khóa) kiểu `K` sang **value** (giá trị) kiểu `V`, dùng một **hash function** (hàm băm) để quyết định vị trí trong bộ nhớ. Cấu trúc này còn có tên gọi khác tùy ngôn ngữ, nhưng cách dùng thì tương tự nhau.

Hash map hữu ích khi muốn tra cứu dữ liệu bằng khóa thay vì chỉ số. Ví dụ, lưu điểm của từng đội bóng với khóa là tên đội.

## Tạo hash map

`HashMap` không nằm trong prelude, nên phải `use`:

```rust
use std::collections::HashMap;

fn main() {
  let mut scores = HashMap::new();

  scores.insert(String::from("Blue"), 10);
  scores.insert(String::from("Yellow"), 50);
}
```

Giống vector, hash map lưu dữ liệu trên heap và **homogeneous** (đồng nhất): mọi khóa cùng kiểu, mọi giá trị cùng kiểu. Không có macro tạo sẵn như `vec!`.

## Truy cập giá trị

Method `get` nhận tham chiếu tới khóa và trả `Option<&V>`:

```rust
let team_name = String::from("Blue");
let score = scores.get(&team_name).copied().unwrap_or(0);
```

Nếu khóa tồn tại, `get` trả `Some(&value)`; nếu không, trả `None`. `copied` chuyển `Option<&i32>` thành `Option<i32>`, còn `unwrap_or(0)` đặt giá trị mặc định `0`.

Duyệt các cặp khóa-giá trị bằng `for`:

```rust
for (key, value) in &scores {
  println!("{key}: {value}");
}
```

Thứ tự duyệt là tùy ý, không phải thứ tự chèn.

## Quyền sở hữu

- Kiểu `Copy` như `i32`: giá trị được sao chép vào hash map.
- Kiểu sở hữu như `String`: giá trị bị move, hash map trở thành chủ sở hữu.

```rust
let field_name = String::from("Favorite color");
let field_value = String::from("Blue");

let mut map = HashMap::new();
map.insert(field_name, field_value);
// field_name và field_value không còn dùng được
```

Nếu chèn tham chiếu, giá trị không bị move, nhưng dữ liệu được tham chiếu phải sống ít nhất bằng hash map.

## Hàm băm

Mặc định `HashMap` dùng `SipHash`, có khả năng chống tấn công **denial-of-service (DoS)** (từ chối dịch vụ) nhắm vào hash map. Thuật toán này không nhanh nhất, nhưng đánh đổi hiệu năng để lấy an toàn. Nếu cần nhanh hơn, có thể chỉ định **hasher** (bộ băm) khác — kiểu cài đặt trait `BuildHasher`. Các crate trên crates.io cung cấp nhiều hasher phổ biến.

## Nguồn

- [The Rust Book](https://doc.rust-lang.org/book/ch08-03-hash-maps.html#storing-keys-with-associated-values-in-hash-maps)
- [The Rust Book](https://doc.rust-lang.org/book/ch08-03-hash-maps.html#hashing-functions)
