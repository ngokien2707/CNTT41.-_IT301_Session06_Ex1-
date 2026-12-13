# Phân tích lỗi: bảng giá cước theo km

## 1. last() với bảng 4 mức

Bảng có 4 mức giá nên các chỉ số hợp lệ là `0, 1, 2, 3`.

`size()` trả về `4`.

Trong code cũ, `last()` gọi:

```python
return self.get(self.size())
```

Tức là gọi `self.get(4)`, nhưng chỉ số 4 không tồn tại nên gây lỗi.

Cách sửa:

```python
return self.get(self.size() - 1)
```

Vì `size() - 1` chính là chỉ số của phần tử cuối cùng.

## 2. Điều kiện trong _check; vì sao lỗi là list index out of range

Code cũ:

```python
if i < 0 or i > self.size():
```

Điều kiện này sai vì khi `i == self.size()`, chương trình vẫn cho phép truy cập.

| Chỉ số | Đặc tả                              | _check của mã hiện tại |
| -------- | -------------------------------------- | -------------------------- |
| -1       | Không hợp lệ, phải báo IndexError | Bị chặn                  |
| 3        | Hợp lệ, được phép truy cập      | Được phép              |
| 4        | Không hợp lệ, phải báo IndexError | Không bị chặn           |

Khi `i = 4`, `_check` không báo lỗi nên chương trình tiếp tục truy cập `self._data[4]`.

Do danh sách chỉ có 4 phần tử, Python báo lỗi `list index out of range`.

Cách sửa:

```python
if i < 0 or i >= self.size():
    raise IndexError("Chỉ số ngoài phạm vi bảng giá")
```

## 3. _data và size() sau set(1, 11000)

Code cũ sử dụng:

```python
self._data.insert(i, value)
```

`insert()` có tác dụng chèn phần tử mới vào danh sách, không phải thay thế phần tử cũ.

Ban đầu:

```python
[12000, 10000, 9000, 8000]
```

Sau khi gọi `set(1, 11000)`:

```python
[12000, 11000, 10000, 9000, 8000]
```

Kết quả:

- `_data` có 5 phần tử.
- `size()` trả về 5.
- Các phần tử phía sau bị dịch sang phải.

Cách sửa:

```python
self._data[i] = value
```

Sau khi sửa, danh sách sẽ là:

```python
[12000, 11000, 9000, 8000]
```

`size()` vẫn bằng 4.

## 4. Big-O sau khi sửa

| Thao tác | Big-O |
| --------- | ----- |
| get       | O(1)  |
| set       | O(1)  |
| size      | O(1)  |
| last      | O(1)  |

Giải thích:

- `get`: Truy cập trực tiếp phần tử bằng chỉ số.
- `set`: Thay thế trực tiếp phần tử bằng chỉ số.
- `size`: Sử dụng `len()` để lấy số lượng phần tử.
- `last`: Tính chỉ số cuối và truy cập trực tiếp phần tử.

## 5. Vì sao không đọc thẳng _data

`_data` là thuộc tính nội bộ của class `FareTable`.

Không nên truy cập trực tiếp từ bên ngoài vì:

- Làm mất tính đóng gói dữ liệu.
- Phụ thuộc vào cách triển khai bên trong class.
- Có thể vô tình sửa dữ liệu không đúng quy tắc.

Nên sử dụng các phương thức được cung cấp như `get()`, `set()`, `size()` và `last()` để thao tác với bảng giá.

## 6. Bộ dữ liệu thử

| Dữ liệu                               | Kết quả mong đợi                                      | Sau khi sửa |
| --------------------------------------- | --------------------------------------------------------- | ------------ |
| `FareTable([12000]).last()`           | Trả về `12000`                                        | Đạt        |
| `get(4)` với bảng 4 phần tử       | Báo `IndexError`                                       | Đạt        |
| `get(-1)`                             | Báo `IndexError`                                       | Đạt        |
| `set(3, 7500)` với bảng 4 phần tử | Thay giá cuối thành `7500`, số phần tử vẫn là 4 | Đạt        |
