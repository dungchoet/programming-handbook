# Traits as Parameters

Trait cho phép viết hàm nhận nhiều kiểu khác nhau, miễn các kiểu đó cùng cài một trait. Ví dụ, hàm `notify` gọi `summarize` trên tham số:

```rust
pub fn notify(item: &impl Summary) {
  println!("Breaking news! {}", item.summarize());
}
```

Cú pháp `impl Trait` nghĩa là tham số chấp nhận bất kỳ kiểu nào cài `Summary`. Truyền `NewsArticle`, `SocialPost` đều được; truyền `String` hay `i32` thì không biên dịch, vì chúng không cài `Summary`.

## Trait bound

`impl Trait` là cú pháp rút gọn của **trait bound**:

```rust
pub fn notify<T: Summary>(item: &T) {
  println!("Breaking news! {}", item.summarize());
}
```

Trait bound đặt sau dấu `:` trong khai báo tham số kiểu. Dạng đầy đủ dài hơn nhưng diễn đạt được nhiều tình huống phức tạp hơn.

Với hai tham số, hai cách có ý nghĩa khác nhau:

```rust
// item1 và item2 có thể khác kiểu, miễn cùng cài Summary
pub fn notify(item1: &impl Summary, item2: &impl Summary) {}

// item1 và item2 bắt buộc cùng một kiểu T
pub fn notify<T: Summary>(item1: &T, item2: &T) {}
```

## Nhiều ràng buộc

Muốn tham số vừa tóm tắt được vừa in được, yêu cầu cả `Summary` lẫn `Display`, nối bằng dấu `+`:

```rust
pub fn notify(item: &(impl Summary + Display)) {}

pub fn notify<T: Summary + Display>(item: &T) {}
```

## Where clause

Nhiều tham số kiểu, mỗi tham số có nhiều ràng buộc, sẽ khiến chữ ký hàm rất khó đọc. **Where clause** (mệnh đề where) chuyển các ràng buộc xuống sau chữ ký:

```rust
fn some_function<T, U>(t: &T, u: &U) -> i32
where
  T: Display + Clone,
  U: Clone + Debug,
{
  unimplemented!()
}
```

Tên hàm, danh sách tham số và kiểu trả về nằm gần nhau hơn, dễ đọc hơn dạng viết trực tiếp.

## Nguồn

- [The Rust Book](https://doc.rust-lang.org/book/ch10-02-traits.html#using-traits-as-parameters)
- [The Rust Book](https://doc.rust-lang.org/book/ch10-02-traits.html#trait-bound-syntax)
- [The Rust Book](https://doc.rust-lang.org/book/ch10-02-traits.html#multiple-trait-bounds-with-the--syntax)
- [The Rust Book](https://doc.rust-lang.org/book/ch10-02-traits.html#clearer-trait-bounds-with-where-clauses)
