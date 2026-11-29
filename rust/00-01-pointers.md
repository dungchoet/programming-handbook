# Pointers

## Khái niệm

Hãy tưởng tượng bạn có một dãy tủ đựng đồ được đánh số thứ tự. Mỗi tủ có một địa chỉ riêng. Thay vì đưa cho bạn một món đồ cồng kềnh, người ta đưa cho bạn một tờ giấy ghi địa chỉ của tủ đó. **Pointer (con trỏ) chính là tờ giấy ghi địa chỉ đó**.

Trong máy tính, dữ liệu được lưu trong các ô nhớ, và mỗi ô nhớ đều có một "địa chỉ". Bình thường, khi lập trình, bạn làm việc trực tiếp với giá trị (ví dụ: lấy số 5 trong tủ ra tính). Nhưng pointer cho phép bạn làm việc với **vị trí** của dữ liệu thay vì dữ liệu đó.

Cụ thể, mỗi ô nhớ chứa được 1 **byte** (8 bit), và **địa chỉ** là số thứ tự của ô đó. Giá trị lớn hơn chiếm nhiều ô liền nhau, ví dụ `int` thường chiếm 4 byte; địa chỉ của giá trị là địa chỉ của ô đầu tiên.

> Con trỏ chỉ ghi địa chỉ — nó không chứa dữ liệu. Dữ liệu thực sự nằm ở hai vùng nhớ chính: stack và heap, chương tiếp theo sẽ nói về vấn đề này.

## Tại sao cần dùng pointer?

Có 3 lý do chính, giải thích bằng ví dụ đời thường:

1.  **Tiết kiệm sức lực:** Nếu bạn muốn đến thăm nhà ai đó, thay vì di dời cả căn nhà đến chỗ của bạn, bạn chỉ cần đi theo địa chỉ căn nhà. Máy tính cũng vậy: thay vì copy toàn bộ dữ liệu lớn (như ảnh, video), nó chỉ truyền địa chỉ của lưu dữ liệu đó. Việc này cực kỳ nhanh và tiết kiệm bộ nhớ.

2.  **Thay đổi dữ liệu gốc**: Bạn chụp ảnh bảng tin của trường rồi gửi cho mọi người. Họ viết thêm ghi chú vào bức ảnh — bảng thông báo gốc vẫn không hề thay đổi. Nhưng nếu bạn chỉ đúng vị trí bảng thông báo thật, họ có thể viết thẳng lên bảng. Nhờ vậy, nhiều người cùng xem và sửa một dữ liệu duy nhất.

3.  **Xây dựng cấu trúc linh hoạt:** Tưởng tượng một đoàn tàu, mỗi toa tàu có một móc nối chỉ đến toa phía sau. Đây chính là cách pointer tạo ra các cấu trúc dữ liệu động như danh sách liên kết (linked list) hay cây (tree) – những thứ không thể tạo ra nếu chỉ dùng các biến thông thường.

## Các thao tác cơ bản với con trỏ

- Khai báo con trỏ: Lấy một tờ giấy trắng — chưa ghi gì, sẵn sàng để ghi địa chỉ.
- Lấy địa chỉ: Xác định tủ nào cần trỏ tới, ghi nhớ "số nhà" của tủ đó.
- Gán địa chỉ: Chép địa chỉ ấy lên tờ giấy. Từ giờ, tờ giấy "trỏ" đến tủ đó.
- Truy cập dữ liệu: Đi theo địa chỉ trên tờ giấy đến đúng tủ và mở ra lấy đồ.

> **Lưu ý an toàn:** pointer rất mạnh nhưng cũng nguy hiểm. Tờ giấy không ghi địa chỉ nào là **con trỏ null**. Tờ giấy ghi địa chỉ của một tủ đã bị dỡ bỏ là **con trỏ treo** (dangling pointer). Đi theo một trong hai đều là lỗi. Nếu ghi địa chỉ sai, bạn có thể mở nhầm tủ và phá hỏng dữ liệu mà không hề có cảnh báo. Còn khi chương trình truy cập vùng nhớ không được phép, hệ điều hành sẽ chặn và dừng nó (lỗi "segmentation fault"). Vì vậy, khi dùng pointer, bạn phải chắc chắn rằng địa chỉ đó là hợp lệ và trỏ đến đúng vùng nhớ mà mình được phép truy cập.

## Ví dụ con trỏ trong ngôn ngữ C

```c
#include <stdio.h>

int main(void) {
  int age = 25;
  // Khai báo biến `age` kiểu dữ liệu int giá trị 25

  printf("Giá trị age:        %d\n", age);
  // In ra giá trị của `age` = 25

  int *p = &age;
  // Khai báo một biến p kiểu `int *` (con trỏ tới int), khởi tạo bằng địa chỉ của `age`.
  // p là con trỏ, giá trị của nó là biểu thức `&age`
  // Cần phân biệt dấu `*` trong khai báo với phép "dereference" (giải tham chiếu):
  //   int *p = &age;  -> khai báo: địa chỉ của `age` được đưa vào p
  //   *p              -> dereference: truy cập vùng nhớ của `age` để đọc hoặc ghi

  printf("Giá trị của *p:     %d\n", *p);
  // In ra giá trị của vùng nhớ mà p trỏ đến, chính là giá trị của `age` = 25
  // `*p` là phép dereference con trỏ p: truy cập đối tượng mà p đang trỏ tới.

  printf("Giá trị của p:      %p\n", p);
  // In ra giá trị của p, tức địa chỉ của `age`, ví dụ 0xffffe698c924
  // Địa chỉ thường khác nhau giữa các lần chạy do ASLR:
  // hệ điều hành đặt stack ở vị trí ngẫu nhiên để chống khai thác lỗi

  printf("Địa chỉ của age:    %p\n", &age);
  // Tiếp tục in ra địa chỉ của biến `age`, giống dòng lệnh trên

  *p = 30;
  // Dereference rồi gán `age` thành 30, còn p không đổi

  printf("age sau khi sửa:    %d\n", age);
  // Giá trị của age sau khi sửa = 30

  return 0;
}
```

Sử dụng https://onecompiler.com/c, chạy đoạn mã C ở trên. Chú ý giá trị của p sẽ khác nhau giữa các lần chạy.

Output:

```text
Giá trị age:        25
Giá trị của *p:     25
Giá trị của p:      0xffffe698c924
Địa chỉ của age:    0xffffe698c924
age sau khi sửa:    30

```

Output lần chạy tiếp theo:

```text
Giá trị age:        25
Giá trị của *p:     25
Giá trị của p:      0xffffc8da7474
Địa chỉ của age:    0xffffc8da7474
age sau khi sửa:    30
```
