# Phân tích và thiết kế: tổng đài Mobifone

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
| :--- | :--- | :--- | :--- |
| 1. Xem hàng chờ | Phím `1` (`str`) | Danh sách `1. CGxxx \| <số>` và `Đang chờ: <n> cuộc gọi` | `Không có cuộc gọi đang chờ.` |
| 2. Có cuộc gọi đến | Phím `2`, số điện thoại (`str`) | `Đã xếp CGxxx (<số>), vị trí <n>.` | `Lỗi: Số điện thoại phải gồm 10 chữ số, bắt đầu bằng 0` / `Lỗi: Số <số> đang trong hàng chờ` |
| 3. Nhận cuộc gọi | Phím `3` (`str`) | `Đang nghe CGxxx (<số>).` | `Lỗi: Không có cuộc gọi đang chờ` |
| 4. Xem cuộc gọi tiếp theo | Phím `4` (`str`) | `Tiếp theo: CGxxx (<số>)` | `Không có cuộc gọi đang chờ.` |
| 5. Thoát | Phím `5` (`str`) | `Tổng đài kết thúc ca trực. Tạm biệt!` | Nhập sai menu (`x`, rỗng...): `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` |

## 2. Luồng chương trình
1. Khởi tạo `queue = make_queue()` gồm 3 cuộc gọi mẫu (`CG001`, `CG002`, `CG003`) và lưu số đang chờ trong `queue.pending_phones`.
2. Lặp `show_menu()` và đọc `choice`.
3. Rẽ nhánh `1..5`; mọi `ValueError` hoặc `IndexError` đều được bắt để in thông báo tương ứng và quay lại menu.
4. Gặp `5` thì in lời chào kết thúc và thoát vòng lặp.

## 3. Sơ đồ head, tail
- Ban đầu (3 cuộc gọi): `head -> CG001`, ..., `tail -> CG003`, `_size = 3`.
- Nhận `CG001`: `head -> CG002`, `tail -> CG003`, `_size = 2`.
- Nhận `CG002`: `head -> CG003`, `tail -> CG003`, `_size = 1`.
- Nhận `CG003`: `head = None`, `tail = None`, `_size = 0` (đã xóa khỏi `pending_phones`).
- Có cuộc gọi mới `CG004`: tạo node mới, `head -> CG004`, `tail -> CG004`, `_size = 1`.

## 4. Big-O và so với list
- `LinkedQueue`: `enqueue`, `dequeue`, `peek`, `is_empty`, `size` đều $O(1)$ thời gian và $O(1)$ bộ nhớ phụ.
- `incoming` / `answer`: $O(1)$ trung bình nhờ `set` `pending_phones` (không duyệt danh sách liên kết).
- `list.pop(0)` kém phù hợp khi hàng chờ dài vì phải dịch toàn bộ phần tử phía sau sang trái, tốn $O(n)$ mỗi lần nhận cuộc gọi.