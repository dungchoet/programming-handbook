# Reading a File

Cần một tệp mẫu để thử. Tạo `poem.txt` ở thư mục gốc của dự án với bài thơ nhiều dòng, có vài từ lặp lại:

```text
I'm nobody! Who are you?
Are you nobody, too?
Then there's a pair of us - don't tell!
They'd banish us, you know.

How dreary to be somebody!
How public, like a frog
To tell your name the livelong day
To an admiring bog!
```

Sửa `src/main.rs` để đọc tệp:

```rust
use std::env;
use std::fs;

fn main() {
  // --snip--
  let args: Vec<String> = env::args().collect();

  let query = &args[1];
  let file_path = &args[2];

  println!("Searching for {query}");
  println!("In file {file_path}");

  let contents = fs::read_to_string(file_path)
    .expect("Should have been able to read the file");

  println!("With text:\n{contents}");
}
```

`std::fs` xử lý tệp. `fs::read_to_string` mở tệp tại `file_path` và trả về `std::io::Result<String>` chứa nội dung. `expect` lấy giá trị bên trong `Ok`; nếu là `Err`, chương trình panic kèm thông báo đã cho.

```console
$ cargo run -- the poem.txt
Searching for the
In file poem.txt
With text:
I'm nobody! Who are you?
Are you nobody, too?
Then there's a pair of us - don't tell!
They'd banish us, you know.

How dreary to be somebody!
How public, like a frog
To tell your name the livelong day
To an admiring bog!
```

Chương trình chạy được, nhưng code còn hai vấn đề:

- Hàm `main` đảm nhiệm nhiều việc: phân tích đối số, đọc tệp, in kết quả. Mỗi hàm nên phụ trách một ý tưởng để dễ đọc, dễ sửa, dễ kiểm thử.
- Xử lý lỗi chưa tốt: mọi lỗi đọc tệp đều in cùng một thông báo chung, không cho người dùng biết lý do; thiếu đối số sẽ gây lỗi chỉ số ngoài phạm vi khó hiểu.

Chương trình còn nhỏ nên chưa nghiêm trọng, nhưng càng lớn càng khó sửa. **Refactor** (tái cấu trúc) sớm khi code còn ít sẽ dễ hơn nhiều.

## Nguồn

- [The Rust Book](https://doc.rust-lang.org/book/ch12-02-reading-a-file.html#reading-a-file)
