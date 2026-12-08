# Phân tích lỗi: tính năng "Phát ngay"

Ký hiệu: danh sách ban đầu `ZM001 -> ZM002 -> ZM003 -> ZM004`, `head` trỏ ZM001, `tail` trỏ ZM004, `size = 4`.

## 1. Vì sao số bài thành 5 sau lần gọi đầu? Thiếu dòng lệnh nào?

Ở lần gọi đầu (ZM003), vòng `while` tìm thấy ZM003 và gỡ nó bằng `prev.next = prev.next.next`. Lệnh này chỉ nối lại con trỏ, **không giảm `size`**. Sau đó `playlist.add_first(code)` luôn chạy và có dòng `self.size += 1`. Kết quả: gỡ 1 bài mà size không giảm, thêm 1 bài mà size tăng, nên 4 → 5 dù danh sách thực chỉ có 4 bài.

Thiếu dòng `playlist.size -= 1` sau khi gỡ node. (Trong bản sửa, mình không tạo node mới mà gắn lại chính node vừa gỡ, nên `size` không đổi và không cần cộng hay trừ.)

## 2. Lần gọi thứ hai: tail trỏ tới node nào sau khi gỡ? Lệnh cần thêm

Danh sách lúc này: `ZM003 -> ZM001 -> ZM002 -> ZM004`, `tail` trỏ node ZM004. Gỡ ZM004 làm `ZM002.next = None`, nhưng `tail` **vẫn trỏ tới node ZM004 đã bị gỡ** (node "mồ côi", không còn nằm trong danh sách). `add_first` chỉ sửa `tail` khi `tail is None`, nên không sửa được.

Cần thêm ngay sau khi gỡ: nếu node bị gỡ là `tail` thì `playlist.tail = prev` (node đứng trước, ở đây là ZM002):

```python
if node is playlist.tail:
    playlist.tail = prev
```

## 3. Lần gọi thứ ba: vì sao có hai bài ZM004?

Lúc này ZM004 đang ở đầu. Vòng lặp `while prev.next is not None` chạy với `prev = head` và chỉ so `prev.next.value`, tức luôn bắt đầu từ node **thứ hai** trở đi. **Node `head` không bao giờ được xét.** Vì vậy hàm không thấy ZM004 (nó ở head), không gỡ gì, rồi vẫn `add_first("ZM004")`, tạo thêm một node ZM004 mới ở đầu: danh sách có hai ZM004.

## 4. Lần gọi với ZM999: vòng while kết thúc thế nào? Vì sao vẫn thêm và trả True?

ZM999 không có trong danh sách, nên điều kiện `prev.value == code` không bao giờ đúng, `break` không chạy, và vòng `while` kết thúc **tự nhiên** khi `prev.next is None` (tới node cuối). Đoạn mã sau vòng lặp không phân biệt "đã gỡ được" với "chưa tìm thấy": `add_first(code)` và `return True` nằm ngoài vòng lặp, **luôn chạy**. Do đó ZM999 bị thêm vào đầu dù không có trong kho nhạc, và hàm trả True thay vì False.

## 5. Vì sao ZM005 không xuất hiện?

Từ lần gọi thứ hai, `tail` trỏ tới node ZM004 cũ đã bị gỡ khỏi danh sách (xem mục 2). `add_last("ZM005")` chạy `self.tail.next = node` và nối ZM005 vào **node mồ côi đó**, không phải vào node cuối thật của danh sách (ZM002). Khi duyệt từ `head`, ta không bao giờ tới node mồ côi, nên không thấy ZM005, dù `size += 1` vẫn chạy (size tăng nhưng bài không hiện).

## 6. Vì sao danh sách rỗng báo AttributeError?

Danh sách rỗng có `head = None`. Dòng `prev = playlist.head` gán `prev = None`, rồi `while prev.next is not None` đọc thuộc tính `.next` của `None`, gây `AttributeError: 'NoneType' object has no attribute 'next'`. Phải kiểm tra `head is None` **trước khi** dùng `head.next` hay `prev.next`.

## 7. Các trường hợp play_now phải kiểm tra và giá trị trả về

Kiểm tra theo thứ tự sau (thứ tự quan trọng: phải loại rỗng trước khi đọc `head.value`):

| Trường hợp | Việc cần làm | Trả về |
|---|---|---|
| Danh sách rỗng (`head is None`) | Không làm gì | `False` |
| Bài đã ở đầu (`head.value == code`) | Không làm gì | `True` |
| Bài ở giữa | `prev.next = node.next`; gắn `node` làm head; `size` không đổi | `True` |
| Bài ở cuối | Như trên, thêm `tail = prev`; `tail.next` đã là `None` | `True` |
| Không có bài (duyệt hết) | Giữ nguyên danh sách | `False` |

## 8. Big-O thời gian của play_now và lý do

**O(n)** với n là số bài. Phần quyết định chi phí là **vòng `while` tìm node đứng trước bài cần chuyển**: danh sách liên kết đơn không truy cập ngẫu nhiên được, phải đi từ `head` qua từng node. Tệ nhất là bài ở cuối hoặc không có (duyệt hết n node). Các bước gỡ node, cập nhật `tail`, gắn lại làm `head` chỉ là vài phép gán con trỏ, O(1). Bộ nhớ phụ O(1) vì không tạo node mới và không dùng list.
