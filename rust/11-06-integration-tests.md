# Integration Tests

Integration test nằm hoàn toàn bên ngoài thư viện. Nó dùng thư viện giống như code bên ngoài: chỉ gọi được API công khai, và có thể kiểm tra nhiều module phối hợp với nhau.

## Thư mục `tests`

Tạo thư mục `tests` ngang hàng với `src`:

```text
adder
├── Cargo.toml
├── src
│   └── lib.rs
└── tests
    └── integration_test.rs
```

Mỗi tệp trong `tests` là một crate riêng, nên phải `use` thư viện vào:

```rust
use adder::add_two;

#[test]
fn it_adds_two() {
  let result = add_two(2);
  assert_eq!(result, 4);
}
```

Không cần `#[cfg(test)]` trong thư mục này: Cargo chỉ biên dịch `tests` khi chạy `cargo test`.

Khi chạy, output có ba phần: unit test, integration test và doc test. Nếu một phần thất bại, các phần sau không chạy.

Chạy riêng một tệp integration test:

```bash
cargo test --test integration_test
```

## Module phụ trợ

Muốn chia sẻ hàm phụ trợ giữa nhiều tệp test, đừng đặt tệp trực tiếp trong `tests` vì Cargo sẽ coi đó là một integration test riêng (xuất hiện mục "running 0 tests"). Thay vào đó, đặt trong thư mục con:

```text
tests
├── common
│   └── mod.rs
└── integration_test.rs
```

Rồi khai báo module trong tệp test:

```rust
use adder::add_two;

mod common;

#[test]
fn it_adds_two() {
  common::setup();

  let result = add_two(2);
  assert_eq!(result, 4);
}
```

Tệp trong thư mục con của `tests` không bị biên dịch thành crate riêng và không xuất hiện trong output test.

## Binary crate

Nếu dự án chỉ có `src/main.rs` mà không có `src/lib.rs`, không thể viết integration test dùng các hàm trong `main.rs`: chỉ library crate mới công khai hàm cho crate khác.

Cách làm phổ biến là để `src/main.rs` mỏng, gọi logic nằm trong `src/lib.rs`. Khi đó integration test kiểm tra library; nếu phần logic đúng thì phần `main.rs` nhỏ cũng đúng.

## Nguồn

- [The Rust Book](https://doc.rust-lang.org/book/ch11-03-test-organization.html#integration-tests)
- [The Rust Book](https://doc.rust-lang.org/book/ch11-03-test-organization.html#the-tests-directory)
- [The Rust Book](https://doc.rust-lang.org/book/ch11-03-test-organization.html#submodules-in-integration-tests)
- [The Rust Book](https://doc.rust-lang.org/book/ch11-03-test-organization.html#integration-tests-for-binary-crates)
