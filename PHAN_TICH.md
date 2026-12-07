# Phân tích lỗi đếm và tìm bài hát

| Vòng | current trước | total sau | current sau |
|---|---|---:|---|
| 1 | ZM001 | 1 | ZM002 |
| 2 | ZM002 | 2 | ZM003 |
| 3 | ZM003 | 3 | ZM004 |

Vòng lặp cũ dừng ở ZM004 vì nút này không có nút kế tiếp. ZM004 chưa được đếm.

2. Dùng `while current is not None` để xử lý cả nút cuối.
3. Với danh sách rỗng, `current` là `None`. Điều kiện cũ đọc `None.next` nên gây `AttributeError`. Điều kiện mới bỏ qua vòng lặp và trả về 0.
4. Hàm cũ dời `self.head`. Khi tìm thấy ZM003, `head` đã trỏ đến ZM003.
5. Không thể đi từ `head` hoặc `tail` về ZM001 và ZM002 vì các liên kết chỉ hướng về sau. Nếu không còn tham chiếu bên ngoài, Python có thể thu hồi hai nút này.
6. Sau lần tìm đầu, chỉ còn hai nút truy cập được. Tìm ZM999 duyệt qua cả hai rồi trả nhầm bộ đếm 2. Kết quả đúng là `None`.
7. Vòng lặp tìm vị trí đầu tiên tính từ 0:

```python
current = self.head
position = 0
while current is not None:
    if current.value == code:
        return position
    current = current.next
    position += 1
return None
```

8. `count` thăm đủ n nút nên mất O(n). `find` mất O(1) nếu gặp ngay ở đầu và O(n) nếu mã ở cuối hoặc không tồn tại. Cả hai dùng O(1) bộ nhớ phụ.
