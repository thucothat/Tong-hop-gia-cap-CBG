# Tổng hợp giá dây cáp theo công bố giá Bắc Ninh (CBG)

Dữ liệu báo giá dây, cáp, thiết bị điện và phụ kiện của 4 nhà cung cấp, dùng cho công bố giá tại Bắc Ninh (Nhóm 6). Các báo giá PDF được tổng hợp thành một file Excel bằng Google NotebookLM.

## Cấu trúc thư mục

```
.
├── data/
│   ├── raw/                  # Báo giá gốc (PDF), không chỉnh sửa
│   │   ├── hanaka.pdf
│   │   ├── phu-thang.pdf
│   │   ├── van-xuan.pdf
│   │   └── cadivi-mien-bac.pdf
│   └── processed/
│       └── bao-gia-tong-hop.xlsx   # Kết quả tổng hợp
├── docs/
│   ├── PHUONG-PHAP.md        # Quy trình và prompt đã dùng
│   └── LUU-Y-CHAT-LUONG.md   # Điểm cần kiểm tra, hạn chế đã biết
├── .gitignore
└── README.md
```

## Nguồn dữ liệu

| File | Nhà cung cấp |
|---|---|
| `data/raw/hanaka.pdf` | Công ty Cổ phần tập đoàn Hanaka |
| `data/raw/phu-thang.pdf` | Công ty Cổ phần điện và chiếu sáng Phú Thắng |
| `data/raw/van-xuan.pdf` | Công ty TNHH dây và cáp điện Vạn Xuân |
| `data/raw/cadivi-mien-bac.pdf` | Công ty TNHH một thành viên Cadivi Miền Bắc |

Tên file PDF đã được đổi sang không dấu để dễ dùng với Git. Tên gốc là "Công ty ... .pdf" theo tên nhà cung cấp ở bảng trên.

## Kết quả

File `data/processed/bao-gia-tong-hop.xlsx` có 3 sheet:

- **Tong hop**: mỗi dòng hàng hóa là một dòng. Cột: Nhà cung cấp, STT gốc, Mã vật tư / Ký hiệu, Tên hàng hóa và quy cách, ĐVT, Đơn giá chưa VAT, Đơn giá có VAT, VAT (%), Số trang, Ghi chú nghi ngờ.
- **Nghi ngo**: các dòng NotebookLM thấy không chắc chắn, kèm lý do.
- **Doi chieu**: số dòng trích xuất so với số dòng trong file gốc.

Số dòng theo sheet Doi chieu (do NotebookLM tự báo):

| Nhà cung cấp | Số dòng |
|---|---|
| Cadivi Miền Bắc | 131 |
| Hanaka | 168 |
| Phú Thắng | 324 |
| Vạn Xuân | 174 |
| **Tổng** | **797** |

## Lưu ý quan trọng

Kết quả do NotebookLM trích xuất tự động và **chưa được đối chiếu thủ công toàn bộ với PDF**. Cần kiểm tra giá trước khi dùng chính thức. Xem [docs/LUU-Y-CHAT-LUONG.md](docs/LUU-Y-CHAT-LUONG.md).
