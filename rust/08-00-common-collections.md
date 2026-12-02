# Common Collections

**Collection** (tập hợp) là cấu trúc dữ liệu chứa nhiều giá trị. Khác array và tuple, dữ liệu của collection nằm trên heap và kích thước có thể tăng lúc chạy. Chương này trình bày ba collection hay dùng nhất:

- [Vectors](08-01-vectors.md): danh sách các giá trị cùng kiểu, nằm liền nhau trong bộ nhớ.
- [Strings](08-05-strings.md): văn bản mã hóa UTF-8, thực chất là một vector byte có thêm ràng buộc.
- [Hash Maps](08-08-hash-maps.md): **hash map** (bảng băm) ánh xạ khóa sang giá trị.

Mỗi collection có chi phí và điểm mạnh riêng; chọn loại phù hợp với thao tác chính của chương trình.

## Ghi nhớ

| Collection      | Lưu trữ                         | Truy cập                            |
| --------------- | ------------------------------- | ----------------------------------- |
| `Vec<T>`        | Nhiều giá trị cùng kiểu         | Theo chỉ số hoặc method `get`       |
| `String`        | Văn bản UTF-8                   | Không theo chỉ số; slice hoặc duyệt |
| `HashMap<K, V>` | Các cặp khóa-giá trị            | Theo khóa                           |

## Nguồn

- [The Rust Book](https://doc.rust-lang.org/book/ch08-00-common-collections.html)
