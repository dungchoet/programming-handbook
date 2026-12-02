# Functional Language Features: Iterators and Closures

Rust chịu ảnh hưởng từ nhiều phong cách lập trình, trong đó có **functional programming** (lập trình hàm). Phong cách này thường dùng hàm như giá trị: truyền hàm làm đối số, trả hàm từ hàm khác, gán hàm vào biến để gọi sau.

Chương này không tranh luận thế nào là lập trình hàm, mà giới thiệu hai tính năng của Rust mang tinh thần đó:

- **Closure**: một cấu trúc giống hàm, có thể lưu trong biến và ghi nhớ môi trường nơi nó được tạo.
- **Iterator**: cách xử lý một chuỗi phần tử lần lượt, không cần tự viết vòng lặp chỉ số.

Ta cũng sẽ xem cách dùng closure và iterator để viết code gọn hơn, và kiểm tra xem chúng có làm chương trình chậm đi không.

Các tính năng khác của Rust như pattern matching và enum cũng chịu ảnh hưởng của lập trình hàm; closure và iterator là phần quan trọng để viết code Rust nhanh và đúng idiomatic.

## Nội dung chương

- [Closures](13-01-closures.md)
- [Closure Capture and Fn Traits](13-02-closure-capture-and-fn-traits.md)
- [Iterators](13-03-iterators.md)
- [Iterator Adapters](13-04-iterator-adapters.md)
- [Iterators in Practice](13-05-iterators-in-practice.md)
- [Performance of Iterators](13-06-performance-of-iterators.md)

## Nguồn

- [The Rust Book](https://doc.rust-lang.org/book/ch13-00-functional-features.html#functional-language-features-iterators-and-closures)
