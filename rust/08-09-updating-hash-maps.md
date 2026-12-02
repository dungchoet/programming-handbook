# Updating Hash Maps

Mỗi khóa duy nhất chỉ có một giá trị tại một thời điểm, nhưng nhiều khóa có thể cùng giá trị. Khi chèn khóa đã tồn tại, có ba cách xử lý: ghi đè, giữ giá trị cũ, hoặc cập nhật dựa trên giá trị cũ.

## Ghi đè giá trị

`insert` cùng khóa lần thứ hai sẽ thay giá trị cũ:

```rust
let mut scores = HashMap::new();

scores.insert(String::from("Blue"), 10);
scores.insert(String::from("Blue"), 25);

println!("{scores:?}"); // {"Blue": 25}
```

## Chỉ chèn khi khóa chưa tồn tại

**Entry API** (API mục nhập) kiểm tra một khóa và trả về enum `Entry`, biểu diễn việc khóa có hoặc chưa có giá trị:

```rust
scores.entry(String::from("Yellow")).or_insert(50);
scores.entry(String::from("Blue")).or_insert(50);
```

`or_insert` trả về tham chiếu khả biến tới giá trị của khóa. Nếu khóa chưa có, nó chèn giá trị tham số rồi trả tham chiếu tới giá trị mới; nếu đã có, nó giữ nguyên giá trị cũ. Kết quả ở đây: `Yellow` được thêm với `50`, còn `Blue` vẫn là `10`.

## Cập nhật dựa trên giá trị cũ

Ví dụ đếm số lần xuất hiện của từng từ:

```rust
let text = "hello world wonderful world";
let mut map = HashMap::new();

for word in text.split_whitespace() {
  let count = map.entry(word).or_insert(0);
  *count += 1;
}
```

`or_insert(0)` trả về `&mut i32`; nếu từ chưa có, nó chèn `0` trước. Sau đó `*count += 1` tăng giá trị lên 1. Kết quả: `{"world": 2, "hello": 1, "wonderful": 1}` (thứ tự in có thể khác).

## Nguồn

- [The Rust Book](https://doc.rust-lang.org/book/ch08-03-hash-maps.html#updating-a-hash-map)
