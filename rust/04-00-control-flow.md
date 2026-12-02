# Control Flow (luồng điều khiển)

**Control flow** (luồng điều khiển) quyết định đoạn mã nào chạy tiếp: rẽ nhánh theo **condition** (điều kiện) hoặc lặp lại một khối mã. Chương này đi qua từng cấu trúc riêng, mỗi mục tập trung vào một cú pháp.

## Rẽ nhánh

[If](04-01-if.md) là công cụ rẽ nhánh duy nhất trong chương. Mục này trình bày `if`, `else if`, `else`, yêu cầu điều kiện phải là `bool`, và cách dùng `if` như một biểu thức để gán giá trị.

## Vòng lặp

Rust có ba loại vòng lặp, mỗi loại có một mục riêng. Hai cơ chế điều khiển vòng lặp là `break`/`continue` và nhãn vòng lặp cũng được tách thành mục riêng vì dùng được với cả ba loại:

- [Loop](04-02-loop.md): lặp vô hạn có chủ đích, thoát bằng `break`.
- [Break và Continue](04-03-break-and-continue.md): thoát vòng lặp hoặc bỏ qua phần còn lại của lần lặp.
- [Loop labels](04-04-loop-labels.md): chỉ định vòng lặp bị tác động khi lồng nhiều vòng.
- [While](04-05-while.md): lặp khi điều kiện còn đúng.
- [For](04-06-for.md): duyệt từng phần tử của **collection** (tập hợp); dùng nhiều nhất trong Rust.

## Ghi nhớ

| Cấu trúc                  | Công dụng                                       |
| ------------------------- | ----------------------------------------------- |
| `if` / `else if` / `else` | Rẽ nhánh; điều kiện phải là `bool`              |
| `if` trong `let`          | Gán kết quả; mọi nhánh phải cùng kiểu           |
| `loop`                    | Lặp vô hạn; `break` có thể trả giá trị, có nhãn |
| `while`                   | Lặp khi điều kiện còn đúng                      |
| `for`                     | Duyệt collection; ưu tiên khi duyệt mảng        |

## Nguồn

- [The Rust Book, mục "Control Flow"](https://doc.rust-lang.org/book/ch03-05-control-flow.html)
