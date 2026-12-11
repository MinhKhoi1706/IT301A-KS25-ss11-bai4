# Phân tích và thiết kế: Quay lại, Tiến tới VnExpress

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem bài đang đọc | Chọn `1` (`str`) | `Đang đọc: <mã bài>` | Mặc định ban đầu: `Đang đọc: A100` |
| 2. Mở bài | Chọn `2`, mã bài (`str`) | `Đang đọc: <mã bài>` (đẩy `current` cũ vào `back`, xóa sạch `forward`) | Sai dạng: `Lỗi: Mã bài phải có dạng A và 3 chữ số`; mở lại bài đang đọc: `Lỗi: Bạn đang đọc bài <mã>` |
| 3. Quay lại | Chọn `3` (`str`) | `Đang đọc: <mã bài>` (đẩy `current` vào `forward`, lấy cuối `back`) | `back` rỗng: `Lỗi: Không có bài để quay lại` |
| 4. Tiến tới | Chọn `4` (`str`) | `Đang đọc: <mã bài>` (đẩy `current` vào `back`, lấy đỉnh `forward`) | `forward` rỗng: `Lỗi: Không có bài để tiến tới` |
| 5. Xem lịch sử | Chọn `5`, chọn loại (`1`: quay lại, `2`: tiến tới) | Danh sách mã phân tách bởi `, ` (bài tới trước đứng trước) | Lịch sử rỗng: `(trống)`; menu phụ sai: `Lựa chọn không hợp lệ.` |
| 6. Thoát | Chọn `6` (`str`) | `Cảm ơn bạn đã đọc VnExpress!` và dừng | Nhập lựa chọn ngoài `1..6`: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 6.` |

## 2. Luồng chương trình

1. Khởi tạo `reader = Reader()` (`current = "A100"`, `back = deque(maxlen=5)`, `forward = []`).
2. Lặp vô hạn:
   - In menu `show_menu()`, đọc `choice = input("Chọn chức năng (1-6): ").strip()`.
   - `choice == "1"`: in `Đang đọc: {reader.current}`.
   - `choice == "2"`: đọc mã bài, gọi `visit(reader, text)`:
     - `check_code(text)` chuẩn hóa `.strip().upper()` và kiểm tra dạng `A` + 3 chữ số.
     - Nếu trùng `reader.current` báo `ValueError(f"Bạn đang đọc bài {code}")`.
     - `reader.back.append(reader.current)` -> `reader.current = code` -> `reader.forward.clear()`.
     - In `Đang đọc: {code}`.
   - `choice == "3"`: gọi `go_back(reader)` (nếu `back` rỗng báo `ValueError`; ngược lại đẩy `current` vào `forward`, `current = back.pop()`), in `Đang đọc: {code}`.
   - `choice == "4"`: gọi `go_forward(reader)` (nếu `forward` rỗng báo `ValueError`; ngược lại đẩy `current` vào `back`, `current = forward.pop()`), in `Đang đọc: {code}`.
   - `choice == "5"`: in menu phụ; nếu `"1"` gọi `history(reader, "back")`, nếu `"2"` gọi `history(reader, "forward")` (trả về `list(reversed(...))` không làm đổi `back`/`forward`), in kết quả hoặc `(trống)`; lựa chọn khác báo `Lựa chọn không hợp lệ.`.
   - `choice == "6"`: in `Cảm ơn bạn đã đọc VnExpress!` và `break`.
   - Lựa chọn khác: in `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 6.`.
   - Mọi `ValueError` đều được bắt để in `Lỗi: <thông báo>`, chương trình không bị dừng.

## 3. Trạng thái sau từng thao tác

| Thao tác | `current` | `back` (cũ -> mới) | `forward` (đáy -> đỉnh) |
|---|---|---|---|
| Khởi tạo | `A100` | `[]` | `[]` |
| Chọn `3` (Quay lại - lỗi) | `A100` | `[]` | `[]` |
| Chọn `2`, nhập `a201` | `A201` | `[A100]` | `[]` |
| Chọn `2`, nhập `A202` | `A202` | `[A100, A201]` | `[]` |
| Chọn `2`, nhập `A202` (lỗi) | `A202` | `[A100, A201]` | `[]` |

## 4. `deque(maxlen)` và Big-O

- **Vì sao xóa phần tử đầu list (`pop(0)`) mỗi lần đầy là chậm và dễ sai:**
  - **Chậm:** `list.pop(0)` phải dồn toàn bộ các phần tử phía sau sang trái 1 ô, tốn $O(k)$ với $k$ là giới hạn lịch sử (nếu giới hạn lớn sẽ tốn nhiều chi phí dịch chuyển).
  - **Dễ sai:** Nếu lập trình viên kiểm tra nhầm điều kiện hoặc xóa sai đầu (`pop()` ở cuối thay vì `pop(0)` ở đầu), bài **vừa mới đọc** sẽ bị xóa thay vì bài cũ nhất.
- **`deque(maxlen=5)` làm gì khi `append` lúc đã đủ:** Khi `back` đã có đủ 5 phần tử và gọi `back.append(x)`, `deque` tự động **đẩy phần tử cũ nhất ở đầu trái ra** rồi thêm `x` vào cuối phải trong **$O(1)$**, luôn giữ đúng 5 bài gần nhất mà không cần tự viết lệnh xóa đầu.
- **Big-O các thao tác** (với $k = \text{MAX\_BACK} = 5$, $f = \text{len}(\text{forward})$):
  - `visit(reader, text)`: **$O(1)$** (trường hợp `forward.clear()` dọn $f$ tham chiếu thì tối đa $O(f)$).
  - `go_back(reader)`: **$O(1)$** (`append` vào `forward` và `pop()` ở cuối `deque`).
  - `go_forward(reader)`: **$O(1)$** (`append` vào `deque` và `pop()` ở cuối `list`).
  - `history(reader, which)`: **$O(k)$** hoặc **$O(f)$** (duyệt ngược để tạo list hiển thị mà không làm đổi cấu trúc gốc).
