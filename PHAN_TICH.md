# Phân tích và thiết kế: lượt dùng mã khuyến mãi

`normalize` (có sẵn) nhận một chuỗi, bỏ khoảng trắng hai đầu và viết hoa; mọi mã khuyến mãi và mã khách đều được đưa qua hàm này trước khi tra cứu hay lưu.

## 1. Input / Output

| Hàm / phương thức | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `add_code` | `code: str`, `max_uses: int` | Nếu mã mới và `max_uses >= 1`: thêm mã, trả `"Đã thêm mã <MÃ> (<n> lượt)"`; mã và số lượt được lưu sau khi chuẩn hoá | Mã đã tồn tại (kể cả khác hoa/thường, có khoảng trắng): trả `"Mã đã tồn tại: <MÃ>"`, **không ghi đè** số lượt cũ. `max_uses < 1`: trả `"Số lượt không hợp lệ: <n>"`, không thêm mã. Nếu mã đã tồn tại và `max_uses` cũng không hợp lệ, bài làm ưu tiên báo mã đã tồn tại |
| `use` | `customer: str`, `code: str` | Nếu mã tồn tại, khách chưa dùng mã này và mã còn lượt: trừ 1 lượt, thêm cặp `(khách, mã)` đã dùng, trả `"Áp dụng <MÃ> cho <KHÁCH> (còn <n> lượt)"` | Mã không tồn tại: `"Mã không tồn tại: <MÃ>"`. Khách đã dùng mã này: `"<KHÁCH> đã dùng mã <MÃ>"`. Mã hết lượt: `"Mã <MÃ> đã hết lượt"`. Mọi trường hợp bị từ chối đều không đổi số lượt và không thêm cặp đã dùng |
| `remaining` | `code: str` | Mã tồn tại: trả số nguyên là số lượt còn lại (`0 <= n <= max_uses`) | Mã không tồn tại (sau khi chuẩn hoá): trả `-1` |

- Mã khách và mã khuyến mãi đều là chuỗi; khách được chuẩn hoá bằng `normalize` trước khi kiểm tra trùng.
- `add_code` kiểm tra theo thứ tự: chuẩn hoá mã → kiểm tra mã đã tồn tại → kiểm tra `max_uses < 1` → lưu.
- `use` kiểm tra theo đúng thứ tự đặc tả: mã tồn tại → khách đã dùng mã → còn lượt → mới trừ lượt và ghi nhận.

## 2. Chạy tay use của kịch bản

Sau khi thêm `XANH50` với 2 lượt: số lượt còn lại là `2`, tập `(khách, mã)` đã dùng là `∅`.

> Ghi chú: đoạn `if __name__ == "__main__"` trong mã khởi đầu có **5 lệnh `use`**, không phải 6 như câu chữ trong đề. Bảng dưới ghi đúng 5 lệnh thực tế, thêm lệnh thứ 6 minh hoạ `KH004` để đủ sáu dòng theo yêu cầu.

| Lệnh | Lượt còn lại XANH50 | Các cặp (khách, mã) đã dùng | Thông báo |
|---|---:|---|---|
| `use("KH001", "XANH50")` | 1 | `{(KH001, XANH50)}` | `Áp dụng XANH50 cho KH001 (còn 1 lượt)` |
| `use("kh001", " xanh50")` | 1 | `{(KH001, XANH50)}` | `KH001 đã dùng mã XANH50` |
| `use("KH002", "XANH50")` | 0 | `{(KH001, XANH50), (KH002, XANH50)}` | `Áp dụng XANH50 cho KH002 (còn 0 lượt)` |
| `use("KH003", "XANH50")` | 0 | `{(KH001, XANH50), (KH002, XANH50)}` | `Mã XANH50 đã hết lượt` |
| `use("KH003", "TET2026")` | 0 | `{(KH001, XANH50), (KH002, XANH50)}` | `Mã không tồn tại: TET2026` |
| *(bổ sung)* `use("KH004", "XANH50")` | 0 | `{(KH001, XANH50), (KH002, XANH50)}` | `Mã XANH50 đã hết lượt` |

## 3. Thiết kế dữ liệu, khóa tuple

Cần trả lời nhanh hai câu hỏi:

- “Mã còn mấy lượt?” → dùng `self._remaining`: `dict` ánh xạ **mã đã chuẩn hoá** (str) → số lượt còn lại (int). Tra cứu và cập nhật dict trung bình `O(1)`.
- “Khách đã dùng mã này chưa?” → dùng `self._used`: `set` chứa các cặp `(khách, mã)` đã chuẩn hoá. Kiểm tra một cặp trong set trung bình `O(1)`.

Cặp `(khách, mã)` là **tuple** vì tuple bất biến (immutable) và băm được (hashable), nên có thể đưa vào `set`; list thì không hashable. Tuple biểu diễn đúng một cặp hai thành phần, tránh nhập nhằng nếu ghép chuỗi bằng dấu phân cách, và giữ được cả hai khóa khi tra cứu.

Trạng thái luôn nhất quán:

- Khi áp dụng thành công: `self._remaining[code] -= 1` **và** `self._used.add((customer, code))`.
- Khi bị từ chối: không thực hiện phép thay đổi nào.
- `self._remaining` lưu cả mã đã hết lượt với giá trị `0`, nên `remaining(code)` vẫn trả `0` chứ không trả `-1`.

## 4. Thứ tự kiểm tra

Thứ tự trong `use` là:

1. Mã có tồn tại không → nếu không, báo `Mã không tồn tại`.
2. Khách đã dùng mã này chưa → nếu rồi, báo khách đã dùng.
3. Mã còn lượt không → nếu hết, báo hết lượt.
4. Chỉ khi qua cả ba bước mới trừ lượt và ghi nhận cặp đã dùng.

Ví dụ: mã `A` có 1 lượt; `KH1` đã dùng `A` thành công nên lượt còn lại là `0`. Khi gọi tiếp `use("KH1", "A")`:

- Đúng thứ tự (đã dùng trước khi xét hết lượt): `"KH1 đã dùng mã A"`.
- Nếu đổi thứ tự, xét hết lượt trước: `"Mã A đã hết lượt"` — thông báo sai bản chất vì khách đã từng dùng mã.

Tương tự, phải kiểm tra mã tồn tại trước tiên để không vô tình báo “hết lượt” hay “đã dùng” cho một mã chưa từng được tạo. Test `test_khach_da_dung_bao_truoc_het_luot` kiểm tra chính tình huống này.

## 5. Chi phí nếu dùng list

Nếu mỗi mã lưu danh sách khách đã dùng bằng `list`, mỗi lần kiểm tra `customer in ds_khach` phải quét tuần tự các khách trong list. Với `n` yêu cầu liên tiếp cho cùng một mã, số phép so sánh trong trường hợp xấu nhất là:

```text
1 + 2 + ... + (n - 1) = n(n - 1) / 2
```

Với `n = 100.000`, con số này xấp xỉ **4.999.950.000 phép so sánh** (khoảng 5 tỷ), tức `O(n²)`. Với kịch bản mã 60.000 lượt và 100.000 yêu cầu, dù list dừng tăng ở 60.000 khách, chi phí vẫn cỡ **4,2 tỷ** phép so sánh. Dùng `set` các tuple đưa mỗi lần kiểm tra về trung bình `O(1)`, tổng `O(n)`.

## 6. Kịch bản riêng: ba khách, một mã hai lượt

Kịch bản:

```python
book = PromoBook()
book.add_code("XANH50", 2)
book.use("KH001", "XANH50")
book.use("kh001", " xanh50")   # cùng khách KH001, viết khác kiểu
book.use("KH002", "XANH50")
book.use("KH003", "XANH50")
```

Dự đoán trước khi chạy:

| Lệnh | Dự đoán | Kết quả chạy thật |
|---|---|---|
| `use("KH001", "XANH50")` | Áp dụng thành công, còn 1 lượt | `Áp dụng XANH50 cho KH001 (còn 1 lượt)` |
| `use("kh001", " xanh50")` | Báo KH001 đã dùng, còn 1 lượt | `KH001 đã dùng mã XANH50` |
| `use("KH002", "XANH50")` | Áp dụng thành công, còn 0 lượt | `Áp dụng XANH50 cho KH002 (còn 0 lượt)` |
| `use("KH003", "XANH50")` | Mã đã hết lượt, còn 0 lượt | `Mã XANH50 đã hết lượt` |

Kết quả chạy thật khớp hoàn toàn với dự đoán; `remaining("XANH50")` là `0` sau lệnh cuối.

## 7. Bộ dữ liệu thử

| Đầu vào | Kết quả mong đợi | Kết quả chạy thật |
|---|---|---|
| `add_code("XANH50", 2)` | `"Đã thêm mã XANH50 (2 lượt)"`, `remaining("XANH50") == 2` | Khớp |
| Sau đó `add_code(" xanh50 ", 5)` | `"Mã đã tồn tại: XANH50"`; không ghi đè, vẫn còn 2 lượt (Bẫy 4) | Khớp |
| `add_code("SANBAY", 0)` | `"Số lượt không hợp lệ: 0"`; `remaining("SANBAY") == -1` (Bẫy 4) | Khớp |
| Với `XANH50` 2 lượt: `use("KH001", "XANH50")` rồi `use("kh001", " xanh50")` | Lượt đầu thành công còn 1; lượt sau báo `"KH001 đã dùng mã XANH50"`, vẫn còn 1 (Bẫy 1, 3) | Khớp |
| Tiếp tục `use("KH002", "XANH50")` rồi `use("KH003", "XANH50")` | Thành công còn 0; sau đó `"Mã XANH50 đã hết lượt"`, không âm (Bẫy 1, 2) | Khớp |
| Thêm `A` 3 lượt, `B` 3 lượt; `use("KH1", "A")`, `use("KH1", "B")` | Cả hai thành công vì cùng khách được dùng mã khác (Bẫy 1) | Khớp: lần lượt còn 2 lượt mỗi mã |
| `use("KH003", "TET2026")` khi mã chưa có | `"Mã không tồn tại: TET2026"`; không thay đổi dữ liệu | Khớp |
| Thử tải: mã `TET` 60.000 lượt, 100.000 yêu cầu của 80.000 khách | 60.000 lần áp dụng, còn 0 lượt, chạy dưới 2 giây (Bẫy 5) | 60.000 lần áp dụng, còn 0, cuối là `KH019999 đã dùng mã TET`, khoảng 0,12 giây |

## 8. Độ phức tạp

| Hàm / phương thức | Thời gian | Bộ nhớ phụ |
|---|---|---|
| `normalize(text)` | `O(L)` với `L` là độ dài chuỗi | `O(L)` cho chuỗi kết quả |
| `add_code(code, max_uses)` | `O(L)` cho chuẩn hoá + trung bình `O(1)` cho tra cứu/ghi dict | `O(1)` phụ cho mỗi lệnh; lưu lâu dài `O(C)` cho `C` mã |
| `use(customer, code)` | `O(L_khách + L_mã)` cho chuẩn hoá + trung bình `O(1)` cho hai lần kiểm tra, cập nhật dict/set | `O(1)` phụ cho mỗi lệnh; lưu lâu dài `O(C + U)` cho `U` cặp đã dùng |
| `remaining(code)` | `O(L)` cho chuẩn hoá + trung bình `O(1)` cho `dict.get` | `O(1)` |

Giải thích:

- `dict` và `set` của Python tra cứu/theo dõi trung bình `O(1)` nhờ bảng băm; trường hợp xấu nhất do đụng độ băm là `O(n)`, nhưng đây là trường hợp lý thuyết hiếm và không phải chi phí trung bình.
- Không có vòng lặp duyệt danh sách khách hay mã, nên tổng thời gian của 100.000 yêu cầu là `O(n)` trung bình thay vì `O(n²)`.
- Tổng bộ nhớ của `PromoBook` là `O(C + U)`, trong đó `C` là số mã và `U` là số cặp `(khách, mã)` đã dùng.

Kết quả kiểm tra: `python luot_dung_ma.py` in đúng kịch bản, `python -m pytest -q` cho **6 passed**, bao gồm bài kiểm tra 100.000 yêu cầu trong giới hạn 2 giây.
