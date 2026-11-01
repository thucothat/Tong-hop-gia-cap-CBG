# Lưu ý chất lượng dữ liệu

## Trạng thái kiểm tra

- Số dòng: sheet `Doi chieu` do NotebookLM tự báo khớp 100% (797 dòng). Chưa đối chiếu độc lập.
- Giá: mới xem nhanh vài dòng đầu của Cadivi Miền Bắc, thấy khớp bảng gốc. Hanaka, Phú Thắng, Vạn Xuân **chưa được đối chiếu giá với PDF**.
- Sheet `Nghi ngo`: chưa được rà soát thủ công.

## Hạn chế đã biết

- Cadivi Miền Bắc: bảng gốc chỉ có cột đơn giá chưa VAT, nên cột đơn giá có VAT để trống.
- Mã vật tư của Cadivi được tách ra từ cột tên vật liệu trong bảng gốc.

## Việc cần làm

- [ ] Rà soát sheet `Nghi ngo` và xử lý từng dòng.
- [ ] Đối chiếu ngẫu nhiên giá từng nhà cung cấp với PDF (đúng dòng, đúng cột).
- [ ] Kiểm tra các dòng có đơn vị tính hoặc quy cách đặc biệt.
