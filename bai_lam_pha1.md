# BÀI LÀM PHA 1 – HACKATHON 01

- **Mã đề:** 01
- **Họ tên:** Nguyễn Tuấn Đạt
- **Lớp:** CNTT3
- **Link repository:** 
- **Hệ điều hành (Windows/macOS):** Windows
- **Phiên bản Python (gõ `python --version`):** 3.14.5

## 4.1. Phân tích độ phức tạp

| Hàm | Độ phức tạp thời gian (xấu nhất) | Lý do (một câu) |
|---|---|---|
| tim_don_giat | O(n) | Vì dùng vòng lặp for để duyệt tìm hết các phàn tử n |
| loc_trung | O(n) | Vì dùng vòng lặp for để duyệt tìm hết các phàn tử n |
| goi_het | O(n) | Vì dùng vòng lặp while để duyệt tìm hết các phàn tử n |

## 4.2. Hàng đơn giặt chờ giặt

> Chấm trực tiếp trên file cleanpro/hang_doi.py. Đánh dấu `[x]` vào các mục đã làm để tự kiểm tra.

- [X] enqueue
- [X] dequeue (gồm trường hợp hàng rỗng và lấy phần tử cuối cùng)
- [X] size

## 4.3. Lịch nhận đồ có nút Hoàn tác

> Chấm trực tiếp trên file cleanpro/lich_nhan.py.

- [X] huy_nhan
- [X] hoan_tac

## 4.4. Nút Làm lại

> Chấm trực tiếp trên file cleanpro/lich_nhan.py.

- [X] hoan_tac đẩy thao tác vào _lam_lai
- [X] lam_lai
- [X] dat_nhan, huy_nhan xoá hết các thao tác chờ làm lại

## 4.5. Đệ quy

> Mục a và phần sửa hàm ở mục b chấm trực tiếp trên file cleanpro/de_quy.py.

### b) Mã làm hàm la_doi_xung lỗi

```text
if len(ma) == 1:

```

### b) Tên lỗi Python báo

```text
IndexError: string index out of range
```

### b) Nguyên nhân

Trường hợp cơ sở chỉ kiểm tra len(ma) == 1, nên khi truyền chuỗi rỗng "" hoặc chuỗi chẵn đối xứng sau khi cắt hết và hàm vẫn chạy tiếp tới ma[0] != ma[-1] và gây lỗi truy cập ngoài chỉ số.