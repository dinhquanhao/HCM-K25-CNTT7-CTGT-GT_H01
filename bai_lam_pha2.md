# BÀI LÀM PHA 2 – HACKATHON 01

- **Mã đề:** 02
- **Họ tên:**
- **Lớp:**
- **Link repository:**
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):** ChatGPT
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng:**

(Điền link Share thực tế trước khi nộp.)

## 4.6. Bệnh nhân rời hàng chờ

> Chấm trực tiếp trên file smilecare/hang_doi.py (phương thức roi_hang).

- [x] roi_hang

## 4.7. Kiểm thử roi_hang với pytest

> Hai hàm test chấm trực tiếp trên file smilecare/test_roi_hang.py.

### Kết quả chạy python -m pytest -q test_roi_hang.py

```text
..                                                                       [100%]
2 passed in 0.04s

```

## 4.8. Kiểm chứng và phân tích

### a) Kết quả chạy python kiem_chung.py

```text
TH1. Hàng rỗng, gọi roi_hang("HS-111")
   roi_hang trả False; to_list() = []; size() = 0; head is None: True; tail is None: True
TH2. Hàng chỉ có HS-111, bệnh nhân đó rời hàng
   roi_hang trả True; to_list() = []; size() = 0; head is None: True; tail is None: True
TH3. Hàng HS-111, HS-222, HS-333; bệnh nhân cuối rời hàng, sau đó thêm HS-444
   roi_hang trả True; to_list() = ['HS-111', 'HS-222']; size() = 2; head is None: False; tail is None: False
   Sau khi thêm HS-444: to_list() = ['HS-111', 'HS-222', 'HS-444']; size() = 3; head is None: False; tail is None: False
TH4. Hàng HS-111, HS-222; gọi roi_hang("HS-999") (không có trong hàng)
   roi_hang trả False; to_list() = ['HS-111', 'HS-222']; size() = 2; head is None: False; tail is None: False

```

| Trường hợp | Đúng/Sai so với Mục 4.6 | Nếu Sai: chỗ sai |
|---|---|---|
| TH1. Hàng rỗng | Đúng | — |
| TH2. Hàng chỉ có 1 bệnh nhân, bệnh nhân đó rời hàng | Đúng | — |
| TH3. Bệnh nhân cuối rời hàng, sau đó thêm 1 bệnh nhân mới | Đúng | — |
| TH4. Mã hồ sơ không có trong hàng | Đúng | — |

### b) Độ phức tạp của roi_hang

| Bước | Độ phức tạp (xấu nhất) | Lý do (một câu) |
|---|---|---|
| Tìm node có giá trị value | O(n) | Trường hợp xấu nhất phải duyệt qua n node để tìm giá trị hoặc xác định không có giá trị. |
| Gỡ node khỏi hàng (đã biết node đó và node đứng trước) | O(1) | Chỉ cập nhật một số cố định con trỏ head, tail hoặc next và giảm _size. |

Đổi sang danh sách liên kết đôi, độ phức tạp của cả roi_hang có giảm không? Vì sao?

Không. Danh sách liên kết đôi vẫn cần O(n) để tìm node theo value nếu không có cấu trúc tra cứu bổ sung, còn bước gỡ node vẫn là O(1). Do đó toàn bộ roi_hang vẫn là O(n) trong trường hợp xấu nhất.

**Ghi chú:** Trong Pha 2, bổ sung enqueue, dequeue và size còn bỏ trống trong starter-kit để kiểm thử roi_hang, theo quy định cho phép sửa tiếp mã Pha 1 trong Pha 2. Không thay đổi bai_lam_pha1.md hay các phần Pha 1 khác. Kết quả kiểm thử trên được chạy trên bản này.
