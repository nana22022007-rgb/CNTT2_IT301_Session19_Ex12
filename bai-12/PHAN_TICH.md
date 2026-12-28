# Phân tích và thiết kế: hàng chờ giao theo giờ hẹn

## 1. Input / Output

Hàng chờ `queue` có kiểu `list[tuple[str, str]]`, mỗi phần tử là `(time, code)` với `time` dạng `"HH:MM"` và luôn được duy trì tăng dần theo thứ tự từ điển của tuple (theo `time`, nếu cùng `time` thì theo `code`). Cả ba hàm đều sửa trực tiếp (`in-place`) lên `queue`.

| Hàm | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ (trường hợp thường) | Trả về & hành vi trong các bẫy |
|---|---|---|---|
| `add` | `queue: list[tuple[str, str]]`, `time: str`, `code: str` | `int`: chỉ số `i` nơi `(time, code)` vừa được chèn vào `queue`. `queue` tăng thêm 1 phần tử và giữ đúng thứ tự tăng dần. | - **Bẫy 1 (Cùng giờ hẹn):** Nhiều đơn cùng `time` được xếp tăng dần theo `code`, trả về đúng vị trí `i` đã chèn.<br>- **Bẫy 2 (Thêm trùng):** Nếu đúng bộ `(time, code)` đã tồn tại, **không chèn**, `queue` giữ nguyên và trả về `str`: `f"Đơn đã có trong hàng chờ: {code}"`.<br>- **Bẫy 5 (Dữ liệu lớn):** 50.000 thao tác thêm/hủy ngẫu nhiên hoàn tất dưới 2 giây, `queue` luôn xếp tăng dần. |
| `cancel` | `queue: list[tuple[str, str]]`, `time: str`, `code: str` | `bool`: trả về `True` và xóa đúng phần tử `(time, code)` khỏi `queue`. | - **Bẫy 3a (Hủy đơn không tồn tại / hủy lần 2):** Trả về `False`, `queue` giữ nguyên.<br>- **Bẫy 3b (Cùng mã khác giờ hẹn):** Ví dụ có `("10:15", "GH209")` nhưng gọi hủy `("10:00", "GH209")` → trả về `False`, **không xóa nhầm**.<br>- **Bẫy 3c (Hàng chờ rỗng / ngoài biên):** Gọi trên `queue = []` hoặc với phần tử nhỏ hơn/lớn hơn mọi phần tử trong `queue` → trả về `False`, không lỗi `IndexError`. |
| `pop_due` | `queue: list[tuple[str, str]]`, `now: str` | `list[str]`: danh sách mã đơn (`code`) của mọi đơn có giờ hẹn `< now` theo đúng thứ tự trong hàng chờ; đồng thời xóa các đơn này khỏi `queue`. | - **Bẫy 4a (`now` sớm hơn mọi đơn):** Trả về `[]`, `queue` giữ nguyên.<br>- **Bẫy 4b (Đơn có giờ hẹn đúng bằng `now`):** Đơn đúng giờ `now` **chưa đến lượt nên ở lại** `queue`, chỉ lấy các đơn `< now`.<br>- **Bẫy 4c (`now` muộn hơn mọi đơn):** Lấy toàn bộ mã đơn theo thứ tự, `queue` trở thành `[]`.<br>- **Hàng chờ rỗng:** Trả về `[]`, `queue` vẫn là `[]`. |

---

## 2. Vị trí chèn và vị trí tìm thấy trong `cancel`

### Vì sao bắt buộc kiểm tra `i < len(queue) and queue[i] == (time, code)`?

Hàm `bisect_left(queue, item)` **không** phải hàm kiểm tra tồn tại; nó luôn trả về **vị trí chèn** `i` (`0 <= i <= len(queue)`) sao cho mọi phần tử ở `queue[:i]` đều `< item` và mọi phần tử ở `queue[i:]` đều `>= item`. Nếu coi nhầm vị trí chèn `i` là vị trí tìm thấy `item` và gọi thẳng `del queue[i]`, chương trình sẽ mắc hai lỗi nghiêm trọng:

1. **Lỗi vượt biên (`IndexError`):** Khi `item` lớn hơn mọi phần tử trong `queue` hoặc khi `queue` rỗng, `bisect_left` trả về `i == len(queue)`. Truy cập `queue[i]` hoặc `del queue[i]` ngay lập tức gây `IndexError`. Vì vậy phải kiểm tra `i < len(queue)` trước.
2. **Lỗi xóa nhầm phần tử kế tiếp:** Khi `item` không có trong `queue` nhưng nhỏ hơn ít nhất một phần tử, `i` trỏ tới **phần tử nhỏ nhất lớn hơn `item`**. Nếu không kiểm tra `queue[i] == item`, `del queue[i]` sẽ xóa nhầm một đơn khác (đặc biệt nguy hiểm trong tình huống đơn cùng mã nhưng khác giờ hẹn).

### Chạy tay `cancel(queue, "10:00", "GH209")`

Xét hàng chờ sau khi đã hủy `GH205`:

```python
queue = [("08:30", "GH201"), ("09:00", "GH203"), ("10:15", "GH209")]
# chỉ số:        0                   1                   2
```

- Tạo `item = ("10:00", "GH209")`, độ dài `len(queue) = 3`.
- Tìm vị trí bằng `bisect_left(queue, ("10:00", "GH209"))` với `lo = 0, hi = 3`:
  - **Bước 1:** `mid = (0 + 3) // 2 = 1`. So sánh `queue[1] = ("09:00", "GH203") < ("10:00", "GH209")` → Đúng, cập nhật `lo = mid + 1 = 2`.
  - **Bước 2:** `mid = (2 + 3) // 2 = 2`. So sánh `queue[2] = ("10:15", "GH209") < ("10:00", "GH209")` → Sai (vì `"10:15" > "10:00"`), cập nhật `hi = mid = 2`.
  - **Kết thúc:** `lo == hi == 2`, nên `bisect_left` trả về `i = 2`.
- Kiểm tra điều kiện:
  - `i < len(queue)` là `2 < 3` → `True`.
  - `queue[2] == item` là `("10:15", "GH209") == ("10:00", "GH209")` → `False`.
- Kết quả: hàm trả về `False`, không xóa `queue[2]`, giữ nguyên đơn `("10:15", "GH209")`. Nếu bỏ qua kiểm tra bằng nhau, `del queue[2]` sẽ xóa nhầm đơn hẹn lúc `10:15`.

---

## 3. Mẹo `(now,)`

### Cơ chế so sánh tuple trong Python

Python so sánh hai tuple theo thứ tự từ điển từng phần tử từ trái sang phải. Nếu tất cả các phần tử tương ứng đều bằng nhau cho đến hết tuple ngắn hơn, thì **tuple ngắn hơn luôn nhỏ hơn tuple dài hơn**.

Do đó, với mọi đơn `(t, code)` trong hàng chờ:
- Nếu `t < now`: `(t, code) < (now,)` (vì phần tử đầu đã nhỏ hơn).
- Nếu `t == now`: `(now,) < (now, code)` (vì phần tử đầu bằng nhau, còn tuple 1 phần tử ngắn hơn tuple 2 phần tử).
- Nếu `t > now`: `(now,) < (t, code)`.

Vì vậy `k = bisect_left(queue, (now,))` trả về đúng chỉ số đầu tiên có giờ hẹn `>= now` — cũng chính là **số lượng đơn có giờ hẹn nghiêm ngặt `< now`**. Các đơn đúng giờ `now` nằm từ chỉ số `k` trở đi nên ở lại hàng chờ.

### Tính tay `bisect_left(queue, ("09:00",))` trên hàng chờ kịch bản

Xét `queue = [("08:30", "GH201"), ("09:00", "GH203"), ("10:15", "GH209")]` (`lo = 0, hi = 3`):
- **Bước 1:** `mid = (0 + 3) // 2 = 1`. So sánh `queue[1] = ("09:00", "GH203") < ("09:00",)` → Sai (phần tử đầu bằng `"09:00"`, nhưng tuple độ dài 2 lớn hơn tuple độ dài 1) → cập nhật `hi = 1`.
- **Bước 2:** `mid = (0 + 1) // 2 = 0`. So sánh `queue[0] = ("08:30", "GH201") < ("09:00",)` → Đúng (`"08:30" < "09:00"`) → cập nhật `lo = 1`.
- **Kết thúc:** `lo == hi == 1`, trả về `k = 1`.
- Lát cắt `queue[:1]` chứa `[("08:30", "GH201")]` → trả về `["GH201"]` và xóa khỏi `queue`; đơn `("09:00", "GH203")` ở lại đúng yêu cầu.

### So sánh `bisect_left(queue, ("09:00",))` với `bisect_left(queue, ("09:00", ""))`

| Tiêu chí | `bisect_left(queue, ("09:00",))` | `bisect_left(queue, ("09:00", ""))` |
|---|---|---|
| Kết quả trên hàng chờ kịch bản | `k = 1` (`("09:00",) < ("09:00", "GH203")`) | `k = 1` (`("09:00", "") < ("09:00", "GH203")`) |
| Nếu `code` là chuỗi rỗng `""` | `("09:00",) < ("09:00", "")` → vẫn đứng trước (`k = 1`) | `("09:00", "") == ("09:00", "")` → vẫn trả về vị trí đầu tiên (`k = 1`) nhờ `bisect_left`, nhưng nếu dùng `bisect_right` sẽ bị sai |
| Phụ thuộc kiểu dữ liệu của `code` | **Không phụ thuộc**: so sánh dừng ở độ dài tuple, hoạt động đúng cả khi `code` là `str`, `int` hay kiểu bất kỳ | **Phụ thuộc `code` phải là `str`**: nếu `code` là `int` sẽ văng `TypeError` khi so sánh `int` với `""` |
| Độ gọn và rõ nghĩa | Ngắn gọn, thể hiện trực tiếp mốc thời gian `now` không cần giá trị giả `""` | Phải tạo chuỗi rỗng giả làm phần tử thứ hai |

---

## 4. Thiết kế từng hàm và lưu đồ `add`

### 4.1. Thiết kế `add(queue, time, code)`
- **B1:** Tạo phần tử `item = (time, code)`.
- **B2:** Tìm vị trí chèn bằng `i = bisect_left(queue, item)`.
- **B3:** Kiểm tra `i < len(queue) and queue[i] == item`.
  - Nếu đúng (đơn đã tồn tại cùng giờ hẹn): không sửa `queue`, trả về `f"Đơn đã có trong hàng chờ: {code}"`.
- **B4:** Chèn `item` vào đúng vị trí bằng `queue.insert(i, item)`.
- **B5:** Trả về chỉ số `i`.

### 4.2. Thiết kế `cancel(queue, time, code)`
- **B1:** Tạo phần tử `item = (time, code)`.
- **B2:** Tìm vị trí chèn bằng `i = bisect_left(queue, item)`.
- **B3:** Kiểm tra `i < len(queue) and queue[i] == item`.
  - Nếu đúng: xóa phần tử bằng `del queue[i]` và trả về `True`.
  - Nếu sai: không sửa `queue` và trả về `False`.

### 4.3. Thiết kế `pop_due(queue, now)`
- **B1:** Tìm số lượng đơn có giờ hẹn trước `now` bằng `k = bisect_left(queue, (now,))`.
- **B2:** Trích xuất danh sách mã đơn đến hạn `codes = [code for _, code in queue[:k]]`.
- **B3:** Xóa trực tiếp `k` phần tử đầu khỏi `queue` bằng `del queue[:k]`.
- **B4:** Trả về `codes`.

### 4.4. Lưu đồ hàm `add(queue, time, code)`

```mermaid
flowchart TD
    A["Bắt đầu: nhận queue, time, code"] --> B["Tạo item = (time, code)"]
    B --> C["Tìm vị trí chèn: i = bisect_left(queue, item)"]
    C --> D{"i < len(queue) và queue[i] == item?"}
    D -- "Đúng (đã tồn tại)" --> E["Trả về 'Đơn đã có trong hàng chờ: {code}'"]
    D -- "Sai (chưa có)" --> F["Chèn in-place: queue.insert(i, item)"]
    F --> G["Trả về vị trí i"]
    E --> H["Kết thúc"]
    G --> H
```

---

## 5. Bộ dữ liệu thử

| STT | Bẫy kiểm tra | Đầu vào | Kết quả mong đợi | Kết quả chạy thật |
|---|---|---|---|---|
| 1 | Bẫy 1 — Cùng giờ hẹn | `q = []`; gọi `add(q, "09:00", c)` lần lượt với `"GH9"`, `"GH1"`, `"GH5"` | `q` sau cùng có thứ tự mã `["GH1", "GH5", "GH9"]` | Đạt (`test_cung_gio_xep_theo_ma` PASS) |
| 2 | Bẫy 2 — Thêm trùng | Kịch bản chuẩn: thêm `("09:00", "GH205")`, `("08:30", "GH201")`, `("09:00", "GH203")`, `("10:15", "GH209")`, rồi thêm lại `("09:00", "GH203")` | Trả lần lượt `[0, 0, 1, 3, "Đơn đã có trong hàng chờ: GH203"]`; `q == [('08:30', 'GH201'), ('09:00', 'GH203'), ('09:00', 'GH205'), ('10:15', 'GH209')]` | Khớp tuyệt đối (cả `python hang_cho_giao.py` và `test_kich_ban_cua_de` PASS) |
| 3 | Bẫy 3 — Hủy 2 lần & sai giờ hẹn | Trên `q` ở mục 2, gọi `cancel(q, "09:00", "GH205")`, `cancel(q, "09:00", "GH205")`, `cancel(q, "10:00", "GH209")` | Trả về `[True, False, False]`; `("10:15", "GH209")` vẫn còn trong `q` | Khớp tuyệt đối: `True`, `False`, `False`; `('10:15', 'GH209')` được giữ nguyên |
| 4 | Bẫy 3 — Hủy ngoài biên & hàng chờ rỗng | `q = [("08:00", "A"), ("09:00", "B")]`; `cancel(q, "07:00", "A")`, `cancel(q, "10:00", "Z")`, `cancel([], "08:00", "A")`, `cancel(q, "09:00", "B")` | Lần lượt `False`, `False`, `False`, `True`; `q` còn `[("08:00", "A")]` | Đạt (`test_huy_bien` PASS) |
| 5 | Bẫy 4 — Biên `pop_due` (đúng giờ ở lại) | Trên `q = [('08:30', 'GH201'), ('09:00', 'GH203'), ('10:15', 'GH209')]`, gọi `pop_due(q, "09:00")` rồi `pop_due(q, "09:01")` | Lần 1 trả `['GH201']`, lần 2 trả `['GH203']`, `q` còn `[('10:15', 'GH209')]` | Khớp tuyệt đối: `['GH201']`, `['GH203']`, còn lại `[('10:15', 'GH209')]` |
| 6 | Bẫy 4 — Biên `pop_due` (sớm hơn hết / muộn hơn hết / rỗng) | `q = [("08:00", "A"), ("09:00", "B")]`; gọi `pop_due(q, "07:00")`, `pop_due(q, "23:59")`, `pop_due(q, "09:00")` | Lần 1: `[]` (`len(q) == 2`); Lần 2: `["A", "B"]` (`q == []`); Lần 3: `[]` | Đạt (`test_pop_due_bien` PASS) |
| 7 | Bẫy 5 — Dữ liệu lớn | 50.000 thao tác `add` (70%) và `cancel` (30%) ngẫu nhiên (`seed = 19`), đối chiếu với `set` chuẩn | Xong trong `< 2` giây, mọi kết quả trùng khớp với `model` và `q == sorted(model)` | Đạt (`test_ngau_nhien_50000_thao_tac` PASS trong **0.30s**, tổng 5 test PASS trong **0.33s**) |

---

## 6. Độ phức tạp

Gọi $n$ là số đơn hiện có trong hàng chờ `queue`, và $k$ ($0 \le k \le n$) là số đơn đến hạn trong `pop_due`.

### Độ phức tạp từng thao tác (cách mới dùng `bisect_left`)

| Thao tác | Tìm vị trí | Cập nhật `list` (chèn / xóa) | Tổng thời gian | Bộ nhớ phụ |
|---|---|---|---|---|
| `add(queue, time, code)` | `bisect_left`: $O(\log n)$ | `queue.insert(i, item)`: $O(n)$ (dời tối đa $n - i$ phần tử phía sau; $O(1)$ nếu trùng) | $O(n)$ | $O(1)$ |
| `cancel(queue, time, code)` | `bisect_left`: $O(\log n)$ | `del queue[i]`: $O(n)$ (dời tối đa $n - i - 1$ phần tử phía sau; $O(1)$ nếu không có) | $O(n)$ | $O(1)$ |
| `pop_due(queue, now)` | `bisect_left`: $O(\log n)$ | Trích `codes`: $O(k)$ + `del queue[:k]`: $O(n)$ (dời $n - k$ phần tử còn lại về đầu) | $O(n)$ | $O(k)$ |

### So sánh trực tiếp với cách cũ

1. **Khi thêm đơn (`add`):**
   - **Cách cũ (`append` + `sort()`):** Chi phí tổng quát của `sort()` là $O(n \log n)$ cho mỗi lần thêm. Dù Timsort tối ưu trên mảng gần như đã xếp sẵn, nó vẫn phải thực hiện $O(n)$ phép so sánh tuple ở tầng Python mỗi lần gọi.
   - **Cách mới (`bisect_left` + `insert`):** Chỉ tốn $O(\log n)$ phép so sánh tuple ở tầng Python để tìm vị trí (ví dụ với $n = 1.000$ chỉ khoảng $10$ phép so sánh), sau đó `list.insert` dịch mảng con trỏ bằng `memmove` ở tầng C. Dù độ phức tạp tiệm cận vẫn là $O(n)$, hằng số thực thi nhỏ hơn rất nhiều nên 50.000 thao tác chỉ mất ~0.30 giây.
2. **Khi hủy đơn (`cancel`):**
   - **Cách cũ (duyệt tuyến tính):** Phải duyệt từ đầu đến cuối mất $O(n)$ phép so sánh Python ngay cả khi đơn không tồn tại, và dễ xóa nhầm nếu chỉ đối chiếu mã đơn.
   - **Cách mới (`bisect_left` + kiểm tra khớp + `del`):** Chỉ tốn $O(\log n)$ phép so sánh để kết luận ngay đơn có tồn tại hay không (nếu không tồn tại thì dừng luôn trong $O(\log n)$), và kiểm tra chính xác cả cặp `(time, code)` nên không bao giờ xóa nhầm đơn cùng mã khác giờ.
