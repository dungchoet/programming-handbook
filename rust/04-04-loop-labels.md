# Loop labels (nhãn vòng lặp)

Khi vòng lặp lồng nhau, `break` và `continue` mặc định tác động lên vòng trong cùng. **Label** (nhãn) bắt đầu bằng dấu `'` cho phép chỉ định vòng lặp mà chúng tác động:

```rust
fn main() {
  let mut count = 0;
  'counting_up: loop {
    println!("count = {count}");
    let mut remaining = 10;

    loop {
      println!("remaining = {remaining}");
      if remaining == 9 {
        break;
      }
      if count == 2 {
        break 'counting_up;
      }
      remaining -= 1;
    }

    count += 1;
  }
  println!("End count = {count}");
}
```

Vòng ngoài có nhãn `'counting_up`, đếm từ `0` đến `2`. Vòng trong không nhãn đếm ngược từ `10` đến `9`. `break` không nhãn chỉ thoát vòng trong; `break 'counting_up;` thoát vòng ngoài, nên chương trình kết thúc với `End count = 2`.

Nhãn dùng được với cả `loop`, `while` và `for`. Chỉ vòng `loop` mới nhận giá trị sau `break`.

## Nguồn

- [The Rust Book, mục "Disambiguating with Loop Labels"](https://doc.rust-lang.org/book/ch03-05-control-flow.html#disambiguating-with-loop-labels)
