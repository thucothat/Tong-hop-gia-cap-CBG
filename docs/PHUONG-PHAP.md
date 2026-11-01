# Phương pháp tổng hợp

## Quy trình

1. Tạo sổ ghi chú mới trong Google NotebookLM.
2. Tải 4 file trong `data/raw/` lên làm nguồn.
3. Yêu cầu NotebookLM tạo file Excel (.xlsx) tổng hợp bằng prompt bên dưới.
4. Tải file về và lưu vào `data/processed/bao-gia-tong-hop.xlsx`.

## Prompt đã dùng

> Hãy tạo cho tôi MỘT FILE EXCEL (.xlsx) tổng hợp giá từ cả 4 nguồn: Hanaka, Phú Thắng, Vạn Xuân, Cadivi Miền Bắc.
> Sheet 1 "Tong hop": mỗi dòng hàng hóa trong file gốc là đúng một dòng, không bỏ sót, các cột: Nhà cung cấp | STT trong file gốc | Mã vật tư / Ký hiệu | Tên hàng hóa và quy cách | ĐVT | Đơn giá chưa VAT | Đơn giá có VAT | VAT (%) | Số trang | Ghi chú nghi ngờ.
> Quy tắc: lấy giá đúng theo dòng và đúng theo cột của dòng đó, tuyệt đối không lấy nhầm giá của dòng khác hoặc của nhà cung cấp khác, không suy đoán, không tự tính, chép nguyên văn số liệu. Chỗ nào chữ mờ, ô trống, ô gộp, không rõ cột giá hoặc không chắc chắn thì để trống và ghi rõ lý do vào cột Ghi chú nghi ngờ.
> Sheet 2 "Nghi ngo": liệt kê riêng tất cả dòng nghi ngờ gồm nhà cung cấp, STT, lý do.
> Sheet 3 "Doi chieu": số dòng trích xuất của từng nhà cung cấp so với tổng số dòng trong file gốc.
> Xuất ra file .xlsx để tôi tải về.

## Nguyên tắc

- Giá lấy theo đúng dòng và đúng cột, không tự tính hay suy đoán.
- Dữ liệu không chắc chắn được để trống và ghi chú, không tự điền.
- File PDF trong `data/raw/` giữ nguyên, không chỉnh sửa.
