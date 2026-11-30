# Stack

Stack (ngăn xếp) là vùng nhớ gắn với lời gọi hàm: dữ liệu được đặt vào khi hàm chạy và được dọn khi hàm kết thúc.

## Khái niệm

Hãy tưởng tượng stack giống như một chồng đĩa. Bạn chỉ có thể:

- Đặt đĩa mới lên trên cùng.
- Lấy đĩa trên cùng xuống.

Bạn không thể rút một chiếc đĩa ở giữa ra. Muốn lấy chiếc đĩa ở dưới, bạn phải dỡ hết những chiếc đĩa đang đè lên nó trước.
Đây là quy tắc "vào sau, ra trước" (tiếng Anh: LIFO — Last In, First Out).

![00-02-stack-lifo](img/00-02-stack-lifo.png)

Kích thước của stack không phải là một con số cố định cho mọi trường hợp, mà phụ thuộc vào hệ điều hành và loại luồng đang chạy. Đây là một đặc điểm quan trọng, vì nó giải thích tại sao một chương trình có thể chạy tốt trên máy này nhưng lại bị lỗi stack overflow (tràn stack) trên máy khác.

Dưới đây là kích thước stack phổ biến ở các hệ điều hành:

- Linux : 8 MB
- macOS : 8 MB
- Windows : 1 MB

## Cách hoạt động

Mỗi lần chương trình gọi một hàm, nó đặt lên đỉnh chồng một "khay" mới. Khay này chứa:

- Đầu vào của hàm.
- Đồ dùng riêng của hàm (biến cục bộ — chỉ hàm đó dùng).
- Địa chỉ quay về — tức "làm xong việc này thì quay lại chỗ nào tiếp tục".

Khi hàm làm xong, cái khay đó bị dỡ xuống và vứt đi. Chương trình quay về làm tiếp ở hàm gọi nó.

Ví dụ:

```
function square(number):
  result = number * number
  return result

function main():
  side = 4
  area = square(side)
  print(area)
```

Khi main gọi square(4):

1. main đặt khay của mình lên chồng: side = 4, area chưa có giá trị.
2. main gọi square(4) → chương trình đặt khay mới lên trên: number = 4, result chưa có.
3. square tính 4 × 4 = 16, ghi vào result. Lúc này chồng có 2 khay:

```
| square: number = 4, result = 16 |  ← khay trên cùng (đang chạy)
| main:   side = 4, area = ?      |  ← khay bên dưới (đang chờ)
```

4. square trả về 16 → khay của square bị dỡ xuống, vứt đi. Chương trình quay về main, gán area = 16.
5. main in ra 16, rồi kết thúc → khay của main cũng bị dỡ nốt.

## Vì sao stack đơn giản và nhanh?

Vì khay nào đặt sau thì luôn được dỡ trước — chương trình chỉ cần nhớ khay trên cùng đang ở đâu, không cần quản lý phức tạp. Giống như bạn chỉ cần biết "đĩa trên cùng đang ở đâu" để biết chồng đĩa cao bao nhiêu.

## Giới hạn của stack

- Kích thước khay phải biết trước. Khi đặt khay lên, bạn phải biết nó to cỡ nào — không thể "đợi xem cần bao nhiêu rồi tính sau". Đây là lý do biến cục bộ phải có kiểu cố định (ví dụ int, float).

- Đồ trong khay biến mất khi dỡ khay. Sau khi hàm kết thúc, các biến cục bộ của nó không còn dùng được nữa — vì khay đã bị vứt. Muốn giữ lại, phải chép ra nơi khác trước khi hàm kết thúc.

- Chồng quá cao sẽ đổ — "stack overflow". Nếu bạn gọi hàm lồng nhau quá nhiều tầng (ví dụ hàm đệ quy gọi chính nó hàng triệu lần), hoặc mỗi khay chứa quá nhiều đồ (biến cục bộ quá lớn), chồng sẽ cao quá mức cho phép và đổ sập — chương trình báo lỗi stack overflow và dừng lại.

Bài tiếp theo, [Heap](00-03-heap.md), nói về vùng nhớ dành cho dữ liệu không vừa với quy tắc của stack.

## Ví dụ khai báo biến trên Stack với C

```cpp
#include <stdio.h>
#include <stdbool.h>

int main() {
  int so_nguyen = 42; // 4 byte trên stack
  printf("so_nguyen = %d\n", so_nguyen);

  double so_thuc = 3.14; // 8 byte trên stack
  printf("so_thuc   = %.2f\n", so_thuc);

  char ky_tu = 'A'; // 1 byte trên stack
  printf("ky_tu     = %c\n", ky_tu);

  bool sai = false; // 1 byte trên stack (dùng thư viện <stdbool.h>)
  printf("sai       = %d\n", sai); // In ra 0 vì false tương đương 0

  return 0;
}
```

Output

```
so_nguyen = 42
so_thuc   = 3.14
ky_tu     = A
sai       = 0
```

> Các biến khai báo trên stack được thu hồi một cách tự động khi kết thúc hàm, đây là sự kết hợp giữa cơ chế của stack và thiết kế của ngôn ngữ lập trình cùng kiến trúc phần cứng. Với người mới học, sự tiện lợi này vô tình khiến việc quản lý bộ nhớ không được nghĩ đến ngay từ đầu. Tuy nhiên, tư duy về cách quản lý bộ nhớ mới chính là nền tảng để thiết kế một chương trình tốt: nó quyết định cách dữ liệu được tổ chức, chia sẻ và thu hồi an toàn. Chương tiếp theo nói về heap sẽ cho một cái nhìn sâu hơn về quản lý bộ nhớ.
