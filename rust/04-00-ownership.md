# Ownership

**Ownership** (quyền sở hữu) là bộ quy tắc quyết định cách chương trình Rust quản lý bộ nhớ. Đây là đặc điểm làm Rust khác phần lớn ngôn ngữ khác.

| Cách quản lý bộ nhớ          | Ai giải phóng                                        | Cái giá                                                    |
| ---------------------------- | ---------------------------------------------------- | ---------------------------------------------------------- |
| Garbage collector (Java, Go) | Bộ thu gom, lúc chạy                                 | Tốn thêm tài nguyên khi chạy                               |
| Thủ công (C)                 | Lập trình viên                                       | Dễ quên giải phóng, giải phóng sớm hoặc giải phóng hai lần |
| Ownership (Rust)             | Chương trình, tại vị trí do trình biên dịch xác định | Phải viết code theo đúng quy tắc                           |

Quy tắc ownership được kiểm tra lúc biên dịch: vi phạm thì không biên dịch được, và chương trình không chạy chậm đi. Nên đọc [Stack](00-02-stack.md) và [Heap](00-03-heap.md) trước.

## Ba quy tắc

1. Mỗi giá trị đều có một **owner** (chủ sở hữu).
2. Tại một thời điểm chỉ có một chủ sở hữu.
3. Khi chủ sở hữu ra khỏi phạm vi, giá trị bị drop (huỷ).

## Phạm vi của biến

**scope** (phạm vi) là đoạn chương trình mà biến còn hợp lệ: từ lúc khai báo đến hết khối `{}` chứa nó.

```rust
fn main() {
  {
    // greeting chưa tồn tại
    let greeting = "hello"; // hợp lệ từ đây
    println!("{greeting}");
  } // hết phạm vi, greeting không còn dùng được
}
```

## Kiểu `String`

Số nguyên, `bool` hay `char` có kích thước biết trước và nằm trên stack. Muốn thấy ownership quản lý dữ liệu trên heap, ta cần một kiểu như `String`.

Chuỗi ký tự cố định (`"hello"`) có nội dung biết lúc biên dịch, được gắn cố định vào chương trình và không sửa được. `String` lưu nội dung trên heap, nên chứa được văn bản chỉ biết lúc chạy (ví dụ người dùng nhập) và có thể thay đổi:

```rust
fn main() {
  let mut message = String::from("hello"); // tạo String từ literal
  message.push_str(", world!"); // nối thêm vào cuối
  println!("{message}"); // hello, world!
}
```

Dấu `::` cho biết `from` là hàm thuộc kiểu `String`.

## Cấp phát và giải phóng

Bộ nhớ trên heap phải được xin lúc chạy và trả lại đúng một lần:

- **Xin:** `String::from` làm việc này.
- **Trả:** Rust tự gọi `drop` khi chủ sở hữu ra khỏi phạm vi.

```rust
fn main() {
  let message = String::from("hello"); // xin bộ nhớ
  println!("{message}");
} // message bị drop, bộ nhớ được trả lại
```

C++ gọi cách gắn tài nguyên với vòng đời của biến như vậy là RAII.

Gán giá trị mới cho một biến cũng làm giá trị cũ bị drop ngay, vì không còn ai sở hữu nó:

```rust
fn main() {
  let mut greeting = String::from("hello");
  println!("{greeting}");

  greeting = String::from("ahoy"); // "hello" được giải phóng tại đây
  println!("{greeting}");
}
```

## Move, clone và copy

Ba khái niệm này trả lời câu hỏi: khi viết `let second = first;` thì cái gì được chép?

### Move

Một `String` gồm ba phần nằm trên stack: con trỏ tới dữ liệu trên heap, độ dài (số byte đang dùng) và sức chứa (số byte đã được cấp). Phép gán chỉ chép ba phần này, không chép dữ liệu trên heap.

```text
Stack                        Heap
first  (hết hiệu lực)
second [con trỏ, 5, 5] ----> | h | e | l | l | o |
```

Nếu cả hai biến còn hiệu lực, cùng một vùng nhớ sẽ bị giải phóng hai lần. Vì vậy Rust vô hiệu hoá biến cũ. Thao tác này gọi là **move** (chuyển quyền sở hữu).

```rust
fn main() {
  let first = String::from("hello");
  let second = first; // quyền sở hữu chuyển sang second

  println!("{first}"); // lỗi E0382: borrow of moved value
  println!("{second}");
}
```

### Clone

Khi cần một bản sao độc lập của cả dữ liệu trên heap, gọi `clone` (sao chép độc lập):

```rust
fn main() {
  let first = String::from("hello");
  let second = first.clone(); // xin vùng nhớ mới và chép nội dung

  println!("first = {first}, second = {second}");
}
```

Rust không bao giờ tự thực hiện deep copy (sao chép sâu). Thấy `clone` là biết chỗ đó có thể tốn kém.

### Copy

Giá trị nằm hoàn toàn trên stack thì chép rất rẻ. Kiểu của chúng cài đặt trait `Copy` (sao chép): gán xong, biến cũ vẫn dùng được.

```rust
fn main() {
  let x = 5;
  let y = x;

  println!("x = {x}, y = {y}");
}
```

Các kiểu `Copy` thường gặp:

- Mọi kiểu số nguyên và số thực.
- `bool` và `char`.
- Tuple mà mọi phần tử đều `Copy`: `(i32, i32)` được, `(i32, String)` không.

Một kiểu đã cài đặt `Drop`, hoặc có thành phần cài đặt `Drop`, không được gắn `Copy`.

## Ownership và hàm

### Truyền vào hàm

Truyền giá trị vào hàm cũng giống phép gán: move hoặc copy tuỳ kiểu.

```rust
fn main() {
  let name = String::from("hello");
  print_text(name); // name được move vào hàm, từ đây không dùng được nữa

  let number = 5;
  print_number(number); // i32 là Copy
  println!("{number}"); // vẫn dùng được
}

fn print_text(text: String) {
  println!("{text}");
} // text bị drop tại đây

fn print_number(value: i32) {
  println!("{value}");
}
```

### Trả về từ hàm

Giá trị trả về chuyển quyền sở hữu từ hàm ra nơi gọi:

```rust
fn main() {
  let first = create_text(); // nhận quyền sở hữu từ hàm
  let second = String::from("hello");
  let third = pass_through(second); // second move vào, kết quả move ra third

  println!("{first} {third}");
}

fn create_text() -> String {
  String::from("yours")
}

fn pass_through(text: String) -> String {
  text
}
```

### Dùng lại giá trị sau khi truyền đi

Nếu nơi gọi còn cần giá trị, hàm phải trả nó về, chẳng hạn trong một tuple cùng với kết quả:

```rust
fn main() {
  let original = String::from("hello");
  let (text, length) = measure(original);

  println!("Độ dài của '{text}' là {length}.");
}

fn measure(text: String) -> (String, usize) {
  let length = text.len(); // số byte
  (text, length)
}
```

Cách này rườm rà. **Tham chiếu** giải quyết việc đó: cho hàm dùng giá trị mà không lấy quyền sở hữu.

## Ghi nhớ

| Tình huống                        | Điều xảy ra                         |
| --------------------------------- | ----------------------------------- |
| Gán hoặc truyền kiểu không `Copy` | Move: biến cũ hết hiệu lực          |
| Gán hoặc truyền kiểu `Copy`       | Chép giá trị: biến cũ vẫn dùng được |
| Gọi `clone`                       | Tạo bản sao độc lập                 |
| Chủ sở hữu ra khỏi phạm vi        | Giá trị bị drop                     |

## Nguồn

- [The Rust Book, mục "What Is Ownership?"](https://doc.rust-lang.org/book/ch04-01-what-is-ownership.html)
