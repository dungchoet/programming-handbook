# Stack và heap

Mỗi giá trị trong chương trình đều phải nằm ở đâu đó trong bộ nhớ, trong một khoảng thời gian nào đó. Stack và heap là hai cách tổ chức bộ nhớ trả lời câu hỏi đó. Khái niệm này không thuộc riêng ngôn ngữ nào: các ngôn ngữ chỉ khác nhau ở chỗ ai quyết định đặt giá trị vào đâu và ai dọn dẹp.

|                       | Stack                       | Heap                                          |
| --------------------- | --------------------------- | --------------------------------------------- |
| Vùng nhớ sống đến khi | Hàm chứa nó kết thúc        | Được giải phóng (thủ công hoặc tự động)       |
| Kích thước            | Thường cố định, biết trước  | Quyết định lúc chạy, có thể thay đổi          |
| Chi phí cấp phát      | Rất thấp                    | Cao hơn, phải qua bộ cấp phát                 |
| Phạm vi               | Mỗi thread một stack riêng  | Các thread trong tiến trình thường dùng chung |
| Dung lượng            | Nhỏ, thường giới hạn vài MB | Lớn hơn nhiều, tăng theo nhu cầu              |

## Stack

### Khái niệm
Hãy tưởng tượng stack giống như một chồng đĩa. Bạn chỉ có thể:

- Đặt đĩa mới lên trên cùng.
- Lấy đĩa trên cùng xuống.

Bạn không thể rút một chiếc đĩa ở giữa ra. Muốn lấy chiếc đĩa ở dưới, bạn phải dỡ hết những chiếc đĩa đang đè lên nó trước.
Đây là quy tắc "vào sau, ra trước" (tiếng Anh: LIFO — Last In, First Out).

![00-02-stack-lifo](img/00-02-stack-lifo.png)

### Cách hoạt động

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

### Vì sao stack đơn giản và nhanh?
Vì khay nào đặt sau thì luôn được dỡ trước — chương trình chỉ cần nhớ khay trên cùng đang ở đâu, không cần quản lý phức tạp. Giống như bạn chỉ cần biết "đĩa trên cùng đang ở đâu" để biết chồng đĩa cao bao nhiêu.

### Giới hạn của stack
- Kích thước khay phải biết trước. Khi đặt khay lên, bạn phải biết nó to cỡ nào — không thể "đợi xem cần bao nhiêu rồi tính sau". Đây là lý do biến cục bộ phải có kiểu cố định (ví dụ int, float).

- Đồ trong khay biến mất khi dỡ khay. Sau khi hàm kết thúc, các biến cục bộ của nó không còn dùng được nữa — vì khay đã bị vứt. Muốn giữ lại, phải chép ra nơi khác trước khi hàm kết thúc.

- Chồng quá cao sẽ đổ — "stack overflow". Nếu bạn gọi hàm lồng nhau quá nhiều tầng (ví dụ hàm đệ quy gọi chính nó hàng triệu lần), hoặc mỗi khay chứa quá nhiều đồ (biến cục bộ quá lớn), chồng sẽ cao quá mức cho phép và đổ sập — chương trình báo lỗi stack overflow và dừng lại.

## Heap

## Khái niệm

Heap dành cho dữ liệu không vừa với quy tắc của stack:

- Kích thước chỉ biết lúc chạy, ví dụ nội dung người dùng nhập.
- Kích thước thay đổi, ví dụ danh sách được thêm phần tử dần.
- Cần sống lâu hơn hàm đã tạo ra nó.

Chương trình xin một khối đủ lớn và nhận lại địa chỉ của khối đó, gọi là **con trỏ** hoặc **tham chiếu**. Muốn đọc dữ liệu thì phải đi theo địa chỉ này.

Heap không có thứ tự cấp phát và giải phóng cố định, nên dùng lâu có thể bị **phân mảnh**: tổng chỗ trống còn nhiều nhưng bị chia thành các mảnh nhỏ.

### Các cơ chế giải phóng heap thường gặp

Stack tự dọn khi hàm kết thúc. Heap thì không, nên mỗi ngôn ngữ cần một cơ chế để trả lời: **khi nào một khối nhớ được trả lại, và ai làm việc đó?**

#### Giải phóng thủ công

Lập trình viên tự xin và tự trả bộ nhớ, như `malloc` và `free` trong C.

```text
data = allocate(100)
use(data)
free(data)
```

- **Ưu điểm:** kiểm soát chính xác thời điểm giải phóng, gần như không có chi phí ẩn.
- **Nhược điểm:** dễ quên giải phóng (rò rỉ), giải phóng hai lần, hoặc dùng sau khi đã giải phóng.

#### Đếm tham chiếu

Mỗi khối nhớ kèm một bộ đếm số tham chiếu đang trỏ tới nó. Thêm tham chiếu thì bộ đếm tăng, bỏ tham chiếu thì giảm. Bộ đếm về 0 là khối nhớ được giải phóng.

```text
a = new list      # bộ đếm = 1
b = a             # bộ đếm = 2
remove a          # bộ đếm = 1
remove b          # bộ đếm = 0, giải phóng
```

- **Ưu điểm:** tự động, và thường giải phóng ngay khi không còn ai dùng.
- **Nhược điểm:** tốn công cập nhật bộ đếm. Hai đối tượng tham chiếu lẫn nhau (**vòng tham chiếu**) làm bộ đếm không bao giờ về 0.
- **Ví dụ:** Swift, Python (CPython), C++, Rust.

#### Theo phạm vi và quyền sở hữu

Mỗi khối nhớ có một chủ sở hữu. Khi chủ sở hữu ra khỏi phạm vi, khối nhớ được giải phóng. Quyền sở hữu có thể được chuyển từ nơi này sang nơi khác.

```text
function process():
    data = allocate(100)   # data là chủ sở hữu
    use(data)
                           # kết thúc phạm vi: tự giải phóng
```

- **Ưu điểm:** tự động, vị trí giải phóng xác định được từ code, không cần bộ thu gom.
- **Nhược điểm:** phải suy nghĩ về việc ai sở hữu dữ liệu và dữ liệu sống bao lâu.
- **Ví dụ:** C++ (RAII), Rust.

#### Garbage collector

Một bộ thu gom chạy cùng chương trình, định kỳ tìm những khối nhớ không còn đường nào truy cập tới rồi giải phóng chúng.

- **Ưu điểm:** lập trình viên hầu như không phải lo việc giải phóng; xử lý được vòng tham chiếu.
- **Nhược điểm:** tốn thêm CPU và bộ nhớ, thời điểm giải phóng khó đoán, chương trình có thể bị tạm dừng trong lúc thu gom.
- **Ví dụ:** Java, Go, JavaScript.

Garbage collector không chống được mọi rò rỉ: dữ liệu không còn cần nhưng vẫn còn tham chiếu thì không được thu hồi.

#### So sánh

| Cơ chế                       | Ai quyết định thời điểm giải phóng | Rủi ro chính                            |
| ---------------------------- | ---------------------------------- | --------------------------------------- |
| Thủ công                     | Lập trình viên                     | Rò rỉ, giải phóng hai lần, con trỏ treo |
| Đếm tham chiếu               | Bộ đếm                             | Vòng tham chiếu                         |
| Theo phạm vi và quyền sở hữu | Phạm vi của chủ sở hữu             | Phải thiết kế quyền sở hữu rõ ràng      |
| Garbage collector            | Bộ thu gom                         | Tạm dừng, tốn tài nguyên                |

Nhiều ngôn ngữ kết hợp các cách này, ví dụ CPython có thêm garbage collector để dọn vòng tham chiếu.

Việc đặt giá trị vào đâu cũng khác nhau. Có ngôn ngữ để lập trình viên chọn, có ngôn ngữ để trình biên dịch hoặc runtime quyết định. Trình tối ưu còn có thể giữ giá trị trong thanh ghi CPU, nên mô hình stack và heap là công cụ suy luận chứ không phải bản chụp chính xác bộ nhớ.

## Ghi nhớ

- Stack gắn với lời gọi hàm: nhanh, tự dọn, nhưng bị giới hạn về kích thước và thời gian sống.
- Heap linh hoạt về cả hai, đổi lại tốn công cấp phát và cần cơ chế giải phóng.

## Ví dụ cấp phát bộ nhớ trong C

### C quản lý một chuỗi như thế nào

C không có kiểu chuỗi riêng. Một chuỗi là **mảng các `char` nằm liền nhau, kết thúc bằng byte `'\0'`**, và được truy cập qua con trỏ tới ký tự đầu tiên.

```text
greeting --> | 'h' | 'e' | 'l' | 'l' | 'o' | '\0' |
```

- Độ dài không được lưu ở đâu cả. Hàm `strlen` của thư viện `string.h` phải đếm từng byte cho đến khi gặp `'\0'`.
- Thiếu `'\0'` thì các hàm như `printf` hay `strlen` đọc lố sang vùng nhớ phía sau.
- Con trỏ cũng không cho biết vùng nhớ rộng bao nhiêu: `sizeof greeting` là **kích thước của con trỏ**, không phải của chuỗi. Lập trình viên phải tự nhớ.

Chuỗi có thể nằm ở nhiều nơi:

```c
const char *a = "hello";
// - `a` là POINTER tới literal đó: không sở hữu, không sao chép.
// - "hello" là string literal, thường nằm trong vùng nhớ chỉ đọc.
// - Không sửa được: a[0] = 'H';  ->  lỗi biên dịch.
// - Trỏ sang chuỗi khác được: a = "bye";
// - Không được free.

char b[] = "hello";
// - b là 1 ARRAY (mảng)
// - Mảng 6 byte (5 ký tự + '\0'), là bản sao của literal.
// - Sửa được: b[0] = 'H';
// - Kích thước cố định, không gán lại được: b = "bye";  ->  lỗi biên dịch.
// - Khai báo trong hàm: thường nằm trên stack, tự thu hồi khi ra khỏi khối.
// - Khai báo ngoài hàm: nằm ở data segment, sống suốt chương trình.
// - Không được free.

char *c = malloc(6);
// - c là POINTER trỏ tới vùng heap đó — phải tự chép nội dung vào.
// - malloc(6) xin 6 byte trống trên HEAP, chưa chứa "hello".
if (c == NULL) {
  return 1; // cấp phát thất bại
}
strcpy(c, "hello");     // bây giờ c mới thực sự chứa "hello"
// - Sửa được: c[0] = 'H';
// - Phải free khi dùng xong, đúng một lần.
free(c);
// - Sau free, c là con trỏ không được dùng nữa.
```

### Cấp phát chuỗi trên heap

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

int main(void) {
  char *greeting = malloc(6);
  // Hàm malloc (memory allocation) của thư viện <stdlib.h> xin 6 byte liên tiếp trên heap
  // Tại sao 6? Tác giả muốn lưu chuỗi "hello" có 5 ký tự (h,e,l,l,o) + 1 byte '\0'
  // byte '\0' gọi là "null terminator" dùng để đánh dấu kết thúc chuỗi.

  // greeting — giá trị con trỏ chỉ tới 'h'
  // *greeting — nội dung tại địa chỉ đó

  // Trường hợp cấp phát thiếu byte: lỗi tràn bộ đệm (Buffer overflow)
  // ví dụ: sử dụng bộ nhớ 6 byte để lưu chuỗi ký tự dài hơn 5.
  // Trường hợp cấp phát thừa byte: chương trình vẫn chạy đúng
  // nhưng phần byte thừa sẽ bị chiếm dụng vô ích trên heap cho đến khi giải phóng

  if (greeting == NULL) {
    return 1; // malloc thất bại → exit code 1 báo lỗi cho OS
  }

  strcpy(greeting, "hello");
  // Hàm strcpy (string copy) của thư viện <string.h>
  // sao chép chuỗi "hello" (kể cả '\0') vào vùng nhớ mà greeting trỏ tới
  // Nếu greeting được cấp phát thiếu byte, buffer overflow xảy ra.

  printf("%s\n", greeting); // In ra greeting

  free(greeting);
  // Trả vùng nhớ về heap manager. Bắt buộc với mọi lần malloc.
  // Code này free ĐÚNG: một lần, sau lần dùng cuối cùng, không dùng lại sau đó.

  return 0; // Kết thúc chương trình
}
```

Lỗi phổ biến khi quản lý thủ công vùng nhớ:

1. Không gọi free: lỗi memory leak.
2. free trước khi biến được dùng : phần chương trình còn lại trỏ vào vùng nhớ không xác định
3. Gọi free 2 lần : hành vi không xác định gây vỡ chương trình.
4. Dùng con trỏ sau khi đã free (Dangling pointer)

C trao cho lập trình viên quyền kiểm soát bộ nhớ tuyệt đối - nhưng cũng đặt toàn bộ trách nhiệm lên vai họ. Không có cơ chế kiểm tra runtime, không có rào chắn nào ngăn việc ghi vượt quá vùng nhớ đã cấp, và mọi sai sót đều dẫn đến hành vi không xác định. Chính sự tự do này biến C thành ngôn ngữ nguy hiểm bậc nhất khi xét về an toàn bộ nhớ.

Kẻ tấn công khai thác điểm yếu này bằng cách gửi dữ liệu có chủ đích vượt quá kích thước bộ đệm. Dữ liệu tràn ra ngoài không chỉ gây crash, mà còn ghi đè lên những vùng nhớ điều khiển luồng thực thi của chương trình. Khi làm được điều đó, kẻ tấn công có thể khiến chương trình chạy mã của họ thay vì mã gốc, sau đó chiếm quyền điều khiển máy nạn nhân, đánh cắp dữ liệu, hoặc leo thang đặc quyền. Phần lớn lỗ hổng bảo mật nghiêm trọng trong nhiều thập kỷ qua đều bắt nguồn từ những lỗi bộ nhớ tưởng chừng nhỏ như vậy. Ví dụ: Morris Worm (1988) — buffer overflow đầu tiên.

## Rust giải quyết thế nào

Cùng công việc như ví dụ C ở trên, viết bằng Rust:

```rust
fn main() {
  let greeting = String::from("hello");
  // Rust tự tính kích thước, cấp phát trên heap và chép "hello" vào đó.
  // `String` lưu sẵn độ dài nên không cần byte '\0' ở cuối.
  // Không có giá trị NULL phải kiểm tra:
  // nếu cấp phát thất bại, mặc định chương trình dừng ngay (abort).

  println!("{greeting}");
} // greeting ra khỏi phạm vi, vùng nhớ được giải phóng tự động
```
