# Giới thiệu

Chương này giới thiệu kiến thức nền tảng trước khi học Rust: dữ liệu và bộ nhớ. Hiểu phần này giúp bạn hình dung nguyên lý hoạt động của Rust.

Chương bắt đầu với [pointer (con trỏ)](00-01-pointers.md), thứ ghi lại địa chỉ của dữ liệu thay vì chính dữ liệu. Bạn sẽ thấy vì sao cần đến nó, dùng nó ra sao, và vì sao một địa chỉ sai có thể làm hỏng cả chương trình.

Mỗi giá trị trong chương trình đều phải nằm ở đâu đó trong bộ nhớ, trong một khoảng thời gian nhất định. 2 chương này tìm hiểu hai cách tổ chức bộ nhớ: [Stack](00-02-stack.md) và [Heap](00-03-heap.md). Đây là khái niệm chung của mọi ngôn ngữ — chúng chỉ khác nhau ở chỗ ai quyết định đặt dữ liệu vào đâu và ai dọn dẹp.

Cuối cùng, chương giới thiệu sơ lược [cách Rust quản lý bộ nhớ](00-04-memory-in-rust.md).

Ví dụ trong chương viết bằng C để thấy vấn đề gốc, rồi so sánh với cách Rust xử lý. Sau chương này, bạn sẽ hiểu vì sao chương [Ownership](04-00-ownership.md) tồn tại.
