# Phân tích lỗi: hàng chờ đặt xe tại sân bay

## 1. Chạy tay kịch bản với mã hiện tại

| Thao tác | Nội dung hàng sau thao tác | Kết quả trả về |
|---|---|---|
| `join YC01..YC04` | `['YC01', 'YC02', 'YC03', 'YC04']` | — |
| `serve()` (lượt 1) | `['YC01', 'YC02', 'YC03']` | `'YC04'` |
| `serve()` (lượt 2) | `['YC01', 'YC02']` | `'YC03'` |
| `position("YC04")` | `['YC01', 'YC02']` | Lỗi `ValueError: 'YC04' is not in list` (dừng chương trình) |

Thao tác làm sai thứ tự: `serve()` gọi `self._items.pop()` lấy phần tử cuối (LIFO) thay vì phần tử đầu (FIFO).

## 2. serve đúng; Big-O; hàng 300 và 200.000 người

```python
def serve(self):
    if not self._items:
        return None
    return self._items.pop(0)
```

- Big-O của `pop(0)` trên `list`: **`O(n)`** (xóa phần tử đầu và dồn `n - 1` tham chiếu còn lại sang trái).
- Hàng **300 người**: mỗi lượt dồn tối đa 299 tham chiếu, chạy tức thời trên máy hiện đại, đáp ứng tốt.
- Hàng **200.000 người**: mỗi lượt dồn ~199.999 tham chiếu; nếu phục vụ liên tục nhiều lượt sẽ chậm rõ rệt (`O(n^2)` cho cả hàng). Khi đó nên đổi sang `collections.deque` (`popleft()` đạt `O(1)`).

## 3. position: vì sao nhỏ hơn một; mã không có

- Chỉ số `list` đánh từ `0`, còn số thứ tự cho người dùng đếm từ `1`, nên `self._items.index(code)` luôn nhỏ hơn thực tế 1 đơn vị (cần cộng `1`).
- Khi mã không có trong hàng, `index(code)` ném ngoại lệ `ValueError`; cần bắt `ValueError` (hoặc kiểm tra `in`) để trả về `None`.

## 4. cancel

- `cancel` báo lỗi `ValueError` khi `code` không có trong hàng (chưa đặt, đã phục vụ hoặc đã hủy).
- Cách sửa: bọc `self._items.remove(code)` trong `try ... except ValueError:` — xóa được thì trả `True`, gặp `ValueError` thì trả `False`.

## 5. Số phần tử phải xét trong trường hợp xấu nhất

Với bản sửa dùng `try ... except ValueError` (chỉ duyệt 1 lần):
- `position(code)`: xét tối đa **`n`** phần tử (khi mã đứng cuối hoặc không có trong hàng) → `O(n)`.
- `cancel(code)`: xét tối đa **`n`** phần tử để tìm mã (khi ở cuối hoặc không có); nếu xóa phần tử đầu phải dồn thêm **`n - 1`** tham chiếu sang trái → `O(n)`.

## 6. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| Hàng rỗng: `q = RideQueue()`, gọi `q.serve()`, `q.size()` | `None`, `0` | `None`, `0` (Đạt) |
| Hủy mã không có: `['YC01', 'YC02']`, gọi `q.cancel('YC09')` | `False`, `size() == 2` | `False`, `size() == 2` (Đạt) |
| Mã đứng đầu: `['YC01', 'YC02', 'YC03']`, gọi `q.position('YC01')`, `q.serve()` | `1`, `'YC01'` | `1`, `'YC01'` (Đạt) |
| Mã đứng cuối: `['YC01', 'YC02', 'YC03']`, gọi `q.position('YC03')` | `3` | `3` (Đạt) |
