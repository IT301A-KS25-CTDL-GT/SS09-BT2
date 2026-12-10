# Phân tích lỗi: hàng chờ đóng gói cài bằng chuỗi nút

## 1. Chuỗi nút sau ba lần enqueue (mã hiện tại)

Sau ba lần gọi `enqueue("TK101")`, `enqueue("TK102")`, `enqueue("TK103")` với mã gốc:
- `head` trỏ tới nút `TK101`.
- `tail` **vẫn trỏ tới nút `TK101`** (vì nhánh `else` không cập nhật `self.tail = node`).
- Chuỗi nút thực tế: `head -> [TK101] -> [TK103] -> None`, và `tail -> [TK101]`.
- **Nút `TK102` bị mất / tách rời khỏi chuỗi:** Khi `enqueue("TK102")` chạy, `[TK101].next` được gán trỏ tới `[TK102]`. Nhưng khi `enqueue("TK103")` chạy, `self.tail` vẫn là `[TK101]`, nên câu lệnh `self.tail.next = node` **ghi đè** `[TK101].next` thành `[TK103]`. Không còn tham chiếu nào trỏ tới `[TK102]`, dẫn đến thiếu đơn khi `dequeue()` và gây `IndexError` ở lần lấy thứ 3 dù `_size` bằng 3.

## 2. Sửa enqueue; vì sao peek lộ lỗi; sửa peek

- **Sửa `enqueue`:** Trong nhánh `else`, sau khi gắn `self.tail.next = node`, cần cập nhật `self.tail = node`.
- **Vì sao sau khi sửa `enqueue`, `peek()` lại trả sai đơn:** `peek()` đang viết `return self.tail.value`, tức là trả về đơn ở **cuối hàng** (đơn vừa mới thêm vào) thay vì đơn ở **đầu hàng** (đơn vào trước, sẽ được đóng gói tiếp theo). Khi chuỗi nút đã nối đúng đủ các phần tử, sự khác biệt giữa đầu hàng (`head`) và cuối hàng (`tail`) lộ rõ.
- **Sửa `peek`:** Đổi `return self.tail.value` thành `return self.head.value` (sau khi đã kiểm tra `if self.head is None: raise IndexError("hàng đợi rỗng")`).

## 3. Hàng rỗng rồi thêm 2 đơn

Giả sử đã sửa `enqueue` và `peek`, nhưng **chưa sửa `dequeue`**. Bắt đầu từ hàng có `TK101 -> TK102 -> TK103` (`head` ở `TK101`, `tail` ở `TK103`, `_size = 3`):

| Bước | head | tail | Chuỗi nút |
|---|---|---|---|
| Sau `dequeue()` lấy `TK101` | `TK102` | `TK103` | `head -> [TK102] -> [TK103] -> None` (`tail` ở `TK103`) |
| Sau `dequeue()` lấy `TK102` | `TK103` | `TK103` | `head -> [TK103] -> None` (`tail` ở `TK103`) |
| Sau `dequeue()` lấy `TK103` | `None` | `TK103` | `head -> None`; nút `[TK103]` vẫn bị `tail` giữ (`[TK103] -> None`) |
| Sau `enqueue("TK104")` | `None` | `TK104` | `head -> None`; nhánh `tail` có `[TK103] -> [TK104] -> None` (mồ côi, không nối từ `head`) |
| Sau `enqueue("TK105")` | `None` | `TK105` | `head -> None`; nhánh `tail` có `[TK103] -> [TK104] -> [TK105] -> None` |

- Sau lần `dequeue()` lấy `TK103`: `head` trỏ tới `None`, còn `tail` vẫn trỏ tới nút `TK103`.
- Lần `enqueue("TK104")`: vì `self.tail is None` là `False`, mã gắn `TK104` vào sau `self.tail` (tức sau nút `TK103` đã rời khỏi hàng) và cập nhật `self.tail = TK104`, trong khi `self.head` vẫn là `None`. Do đó `TK104` (và `TK105`) nằm ở nhánh tách rời khỏi `head`, gọi `dequeue()` tiếp sẽ báo `IndexError("hàng đợi rỗng")`.

## 4. Sửa dequeue; tail is None

- **Sửa `dequeue`:** Sau khi dời `self.head = self.head.next`, kiểm tra nếu `self.head is None` (vừa lấy phần tử cuối cùng) thì gán `self.tail = None`:
  ```python
  self.head = self.head.next
  if self.head is None:
      self.tail = None