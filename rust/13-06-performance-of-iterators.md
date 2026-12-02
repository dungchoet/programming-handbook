# Performance of Iterators

Câu hỏi tự nhiên là nên dùng vòng lặp `for` hay iterator. Về mặt tốc độ, hai cách gần như tương đương.

Một phép đo trên toàn bộ nội dung truyện Sherlock Holmes, tìm từ "the", cho kết quả:

```text
test bench_search_for  ... bench:  19,620,300 ns/iter (+/- 915,700)
test bench_search_iter ... bench:  19,234,900 ns/iter (+/- 657,200)
```

Chênh lệch không đáng kể. Đây chỉ là một phép đo minh họa, không phải bằng chứng cho mọi trường hợp; muốn kết luận chắc chắn phải thử nhiều văn bản, nhiều từ khóa và nhiều kích thước dữ liệu.

## Zero-cost abstraction

Iterator là một **zero-cost abstraction** (trừu tượng hóa không tốn chi phí): dùng abstraction cấp cao nhưng không phát sinh chi phí runtime so với code cấp thấp viết tay.

Compiler thường biến code dùng iterator thành assembly tương đương code viết tay. Các tối ưu như **loop unrolling** (mở rộng vòng lặp) và loại bỏ **bounds checking** (kiểm tra biên) trên truy cập mảng được áp dụng, khiến code chạy rất hiệu quả.

Điều này có được một phần nhờ monomorphization: mỗi kiểu cụ thể tạo ra một phiên bản code riêng, cho phép compiler tối ưu sâu.

## Kết luận

Closure và iterator chịu ảnh hưởng từ lập trình hàm, giúp diễn đạt ý tưởng cấp cao mà vẫn giữ hiệu năng cấp thấp. Có thể dùng chúng mà không lo chương trình chậm đi; đây là một phần trong mục tiêu zero-cost abstraction của Rust.

## Nguồn

- [The Rust Book](https://doc.rust-lang.org/book/ch13-04-performance.html#performance-in-loops-vs-iterators)
