# 🔎 Lọc Cổ Phiếu Rẻ Theo P/E Lãi Cốt Lõi — Bản Số Liệu Năm (Nhóm Thiếu BCTC Quý)

- **Bổ sung cho:** [core-pe-cheap-2026-12-11.md](core-pe-cheap-2026-12-11.md). Bản đó chỉ xét 1.038 mã có đủ BCTC 4 quý Q4/2025–Q3/2026. File này xét **604 mã còn lại**.
- **Ngày dữ liệu:** vốn hóa ngày 10/12/2026; BCTC năm 2021–2025; bảng cân đối tại 31/12/2025; thanh khoản 20 phiên đến 11/12/2026.
- **Nguồn:** VNDirect Finfo API. **VNDirect không lưu báo cáo bán niên**, nên với các mã chỉ nộp BCTC 6 tháng thì số liệu mới nhất là năm 2025.
- **Quy ước:** giống bản chính. Lãi cốt lõi bỏ thu nhập khác; doanh thu tài chính chặn ở 2 lần trung vị 5 năm; chi phí quản lý không thấp hơn 50% mức bình quân để loại hoàn nhập dự phòng; trừ toàn bộ chi phí tài chính. Lợi nhuận thuộc công ty mẹ, định giá bằng **vốn hóa (tỷ VNĐ)**.

> [!CAUTION]
> **Số liệu đã cũ khoảng 12 tháng.** Ví dụ rõ nhất là **BNA**: tính theo năm 2025 thì P/E lõi chỉ 1,0. Nhưng công ty đã lỗ trong Q2/2026, nộp trễ BCTC, cổ phiếu bị kiểm soát và chỉ giao dịch thứ Sáu. Mọi mã dưới đây **phải đọc BCTC bán niên 2026** (trên website công ty hoặc HNX) trước khi kết luận.

## 1. Thành phần 604 mã

| Nhóm | Số mã | Xử lý |
|---|---:|---|
| Có BCTC năm 2025 (mẫu doanh nghiệp) | 380 | **Lọc trong file này** |
| — trong đó ghép được đủ 4 quý gần nhất (suy Q4/2025 = năm 2025 − Q1–Q3/2025) | 3 | Dùng lãi cốt lõi 4 quý |
| Chỉ có BCTC đến năm 2024 | 30 | Bỏ qua. Chậm nộp BCTC 2025 thường đồng nghĩa bị cảnh báo hoặc hạn chế giao dịch |
| Không có BCTC năm theo mẫu doanh nghiệp | 194 | Bỏ qua. Gồm ngân hàng, chứng khoán, bảo hiểm (mẫu báo cáo riêng) và các mã đã hoặc sắp hủy niêm yết |

## 2. Bộ lọc

Bộ lọc này chặt hơn bản quý vì không có số liệu 2026 để kiểm tra xu hướng.

| # | Tiêu chí | Số mã bị loại |
|---|---|---:|
| 1 | Lãi cốt lõi dương cả 3 năm 2023, 2024, 2025 | 137 |
| 2 | **P/E lõi 2025 ≤ 6** (dùng lãi 4 quý nếu ghép được) | 160 |
| 3 | Lãi cốt lõi 2025 ≥ 3 tỷ | 4 |
| 4 | **P/E chuẩn hóa ≤ 8**, tính trên trung vị lãi cốt lõi 2023–2025 (bản quý dùng ngưỡng 10) | 4 |
| 5 | Vốn chủ sở hữu công ty mẹ dương | 0 |
| 6 | Tổng CFO 2023–2025 dương | 7 |
| 7 | Có ít nhất 5/20 phiên khớp lệnh | 42 (xem mục 5) |

**Kết quả: 26 mã đạt**, trong đó **4 mã nhóm A** đạt thêm các điều kiện sau:
- P/E lõi ≤ 5 và P/E chuẩn hóa ≤ 6.
- Lãi cốt lõi dương cả 5 năm.
- CFO ≥ 0,8 lần lãi cốt lõi.
- Thu nhập khác nhỏ.
- Nếu có quý 2026 thì lãi không giảm quá một nửa so với cùng kỳ.

Nhóm A ở bản này **không xét thanh khoản**, vì gần như toàn bộ mã đạt đều là mã UPCOM giao dịch dưới 0,1 tỷ/phiên.

## 3. ⭐ Nhóm A: 4 mã

| Mã | Sàn | Phễu lọc | Vốn hóa | Lãi lõi 2021 · 2022 · 2023 · 2024 · 2025 | LNST mẹ 2025 | P/E lõi 2025 | P/E chuẩn hóa | P/B | Tiền ròng | CFO/lãi lõi 3N | GTGD tỷ/phiên | Hoạt động |
|---|---|---|---:|---|---:|---:|---:|---:|---:|---:|---|---|
| **MQN** | UPCOM | File 5 | 164 | 18 · 18 · 37 · 38 · 57 | 56 | **2,9** | 4,3 | 0,53 | -33 | 2,1 | 0,02 (10/20) | Môi trường đô thị Quảng Ngãi |
| **AGX** | UPCOM | File 5 | 1.663 | 92 · 138 · 140 · 342 · 522 | 523 | **3,2** | 4,9 | 1,07 | 822 | 0,8 | 0,02 (14/20) | Thực phẩm Nông sản Xuất khẩu Sài Gòn |
| **SIV** | UPCOM | Chưa lọc | 139 | 19 · 13 · 21 · 25 · 30 | 30 | **4,6** | 5,6 | 0,55 | -1 | 1,1 | 0,02 (8/20) | SIVICO |
| **BRS** | UPCOM | File 5 | 77 | 14 · 14 · 15 · 15 · 17 | 17 | **4,6** | 5,0 | 1,13 | 85 | 1,6 | 0,00 (8/20) | Dịch vụ đô thị Bà Rịa |

| Mã | Ghi chú |
|---|---|
| **MQN** | Môi trường đô thị Quảng Ngãi (dịch vụ công ích), lãi năm 2025 tăng 47%. Rủi ro: **kế hoạch LNST 2026 chỉ khoảng 42 tỷ, thấp hơn mức 56 tỷ của 2025**. Công ty đang mở rộng sang nhà ở cho lực lượng vũ trang (góp 32,5 tỷ, nắm 62%) và dự kiến làm khu xử lý chất thải Nghĩa Kỳ khoảng 710 tỷ, gấp 4 lần vốn hóa. P/E lõi tính lại theo kế hoạch 2026 là khoảng 4. |
| **AGX** | Lãi cốt lõi tăng nhanh từ 140 lên 522 tỷ trong 2 năm, tiền ròng 822 tỷ. Mức tăng này cần kiểm tra là bền vững hay theo chu kỳ giá nông sản. Chưa tìm được kết quả 2026. |
| **SIV** | SIVICO, lãi đều 13–30 tỷ, chưa qua phễu lọc. |
| **BRS** | Dịch vụ đô thị Bà Rịa, lãi rất đều 14–17 tỷ/năm, tiền ròng 85 tỷ, nhưng P/B 1,13. Gần như không có giao dịch. |

## 4. Nhóm B: 22 mã còn lại

Các mã này vướng ít nhất một điểm: CFO thấp hơn lãi (HPP, A32, HEP...), có năm lỗ cốt lõi trong giai đoạn 2021–2022, hoặc P/E chuẩn hóa từ 6 đến 8.

| Mã | Sàn | Phễu lọc | Vốn hóa | Lãi lõi 2021 · 2022 · 2023 · 2024 · 2025 | LNST mẹ 2025 | P/E lõi 2025 | P/E chuẩn hóa | P/B | Tiền ròng | CFO/lãi lõi 3N | GTGD tỷ/phiên | Hoạt động |
|---|---|---|---:|---|---:|---:|---:|---:|---:|---:|---|---|
| **BTU** | UPCOM | File 5 | 47 | 5 · 6 · 7 · 10 · 14 | 14 | **3,5** | 4,7 | 0,73 | 27 | 0,5 | 0,01 (8/20) | Công trình Đô thị Bến Tre |
| **A32** | UPCOM | File 5 | 195 | 33 · 36 · 39 · 35 · 53 | 51 | **3,7** | 5,0 | 0,85 | 29 | 0,2 | 0,00 (14/20) | 32 |
| **HPP** | UPCOM | File 5 | 485 | 65 · 35 · 84 · 104 · 129 | 134 | **3,8** | 4,7 | 0,78 | -392 | 0,1 | 0,26 (18/20) | Sơn Hải Phòng |
| **HEP** | UPCOM | File 5 | 64 | 11 · 13 · 13 · 15 · 16 | 16 | **4,0** | 4,4 | 0,23 | 11 | 0,2 | 0,00 (6/20) | Môi trường và Công trình Đô thị Huế |
| **SB1** | UPCOM | Chưa lọc | 71 | -9 · 10 · 10 · 11 · 17 | 18 | **4,1** | 6,2 | 0,51 | 86 | 1,8 | 0,00 (10/20) | Bia Sài Gòn - Nghệ Tĩnh |
| **CAT** | UPCOM | File 5 | 237 | 28 · 32 · 25 · 33 · 55 | 56 | **4,3** | 7,2 | 1,23 | -54 | 1,5 | 0,69 (20/20) | Công ty Cổ phần Thủy sản Cà Mau |
| **NBE** | UPCOM | Chưa lọc | 41 | 16 · 20 · 15 · 15 · 9 | 9 | **4,4** | 2,7 | 0,40 | 5 | 0,3 | 0,00 (15/20) | Sách và Thiết bị Giáo dục Miền Bắc |
| **IN4** | UPCOM | File 5 | 67 | 8 · 7 · 8 · 10 · 15 | 15 | **4,4** | 6,7 | 0,95 | 34 | 1,7 | 0,00 (5/20) | In số 4 |
| **USD** | UPCOM | Chưa lọc | 95 | 14 · 18 · 19 · 20 · 21 | 21 | **4,5** | 4,7 | 1,13 | -18 | 0,7 | 0,01 (16/20) | Công trình Đô thị Sóc Trăng |
| **AG1** | UPCOM | File 5 | 56 | -11 · 10 · 9 · 6 · 11 | 11 | **5,1** | 6,5 | 0,97 | 17 | 1,5 | 0,01 (7/20) | Công ty Cổ phần 28.1 |
| **NHD** | UPCOM | Chưa lọc | 261 | 28 · 83 · 38 · 20 · 51 | 51 | **5,1** | 6,9 | 0,59 | -86 | 1,7 | 0,01 (9/20) | Dược phẩm Nam Hà |
| **HPD** | UPCOM | File 5 | 131 | 20 · 21 · 23 · 18 · 25 | 25 | **5,2** | 5,8 | 0,93 | -3 | 1,4 | 0,03 (19/20) | Công ty Thủy điện Đăk Đoa |
| **DOP** | UPCOM | File 5 | 57 | 6 · 8 · 12 · 12 · 11 | 11 | **5,3** | 4,6 | 0,65 | 32 | 1,3 | 0,00 (10/20) | Vận tải Xăng dầu Đồng Tháp |
| **VMD** | HOSE | Loại B4 | 198 | 5 · 28 · 37 · 2 · 38 | 42 | **5,3** | 5,4 | 0,53 | 354 | 2,1 | 0,01 (17/20) | Y Dược phẩm Vimedimex |
| **MTP** | UPCOM | Chưa lọc | 104 | 12 · 15 · 16 · 17 · 20 | 18 | **5,3** | 6,2 | 0,86 | -261 | 2,0 | 0,02 (12/20) | Dược Medipharco |
| **SNC** | UPCOM | Chưa lọc | 84 | 1 · 10 · 17 · 14 · 15 | 16 | **5,4** | 5,4 | 0,80 | -76 | 1,0 | 0,00 (5/20) | Xuất nhập khẩu Thuỷ sản Năm Căn |
| **QHW** | UPCOM | Chưa lọc | 203 | 25 · 40 · 42 · 37 · 37 | 37 | **5,4** | 5,4 | 0,68 | 244 | 1,2 | 0,05 (18/20) | Nước khoáng Quảng Ninh |
| **ALV** | UPCOM | Loại B1 | 80 | 4 · 5 · 5 · 13 · 15 | 15 | **5,5** | 6,3 | 0,71 | -19 | 0,6 | 0,07 (20/20) | Tập Đoàn MCST |
| **MTV** | UPCOM | Chưa lọc | 59 | 11 · 9 · 10 · 9 · 11 | 11 | **5,6** | 6,0 | 0,60 | 48 | 0,7 | 0,00 (6/20) | Dịch vụ Môi trường và Công trình Đô thị Vũng  |
| **FT1** | UPCOM | File 5 | 345 | 45 · 76 · 60 · 70 · 60 | 62 | **5,7** | 5,7 | 2,46 | 21 | 1,0 | 0,03 (13/20) | Phụ tùng máy số 1 |
| **ACE** | UPCOM | File 5 | 98 | 20 · 17 · 15 · 15 · 17 | 17 | **5,8** | 6,5 | 1,33 | -24 | 1,4 | 0,02 (15/20) | Bê tông ly tâm An Giang |
| **LKW** | UPCOM | File 5 | 72 | 16 · 17 · 14 · 14 · 12 | 12 | **5,9** | 5,3 | 0,85 | 38 | 0,8 | 0,00 (8/20) | Cấp nước Long Khánh |

> [!NOTE]
> - **HEP** có P/B 0,23 vì vốn chủ có thể bao gồm khoản "Nguồn kinh phí đã hình thành TSCĐ" do nhà nước cấp. P/B thực theo vốn cổ đông cao hơn.
> - Nhiều mã trong danh sách (MQN, BTU, BRS, USD, HEP, MTV, LKW...) là doanh nghiệp công ích đô thị, cấp nước của địa phương. Lãi đều nhờ hợp đồng đặt hàng của tỉnh, nhưng cổ đông nhà nước nắm chi phối và quy mô nhỏ. Doanh nghiệp quá nhỏ có thể mất tư cách đại chúng và bị hủy đăng ký giao dịch theo Luật 56/2024 (như IHK năm 2026).

## 5. Rẻ nhưng gần như không giao dịch

Có 42 mã đạt tiêu chí 1–6 nhưng có dưới 5/20 phiên khớp lệnh. Bảng dưới liệt kê 25 mã có vốn hóa từ 20 tỷ trở lên. 17 mã còn lại có vốn hóa 0–17 tỷ dù lãi hàng chục tỷ (VNX, PTG, FBC, MEF, VDB...), do giá tham chiếu đã cũ và không phản ánh giá trị thật. **BNA** nằm trong nhóm này: đây là bẫy, xem cảnh báo ở đầu file.

| Mã | Phễu lọc | Vốn hóa | Lãi lõi 2023 · 2024 · 2025 | P/E lõi 2025 | P/B | Số phiên có GD /20 | Hoạt động |
|---|---|---:|---|---:|---:|---:|---|
| **BNA** | File 5 | 56 | 45 · 51 · 56 | 1,0 | 0,10 | 0 | Tập đoàn Đầu tư Bảo Ngọc |
| **NLS** | Chưa lọc | 28 | 10 · 15 · 16 | 1,7 | 0,33 | 0 | Cấp thoát Nước Lạng Sơn |
| **X26** | Chưa lọc | 74 | 20 · 28 · 27 | 2,8 | 0,22 | 1 | 26 |
| **MLC** | File 5 | 67 | 13 · 18 · 23 | 2,9 | 0,81 | 1 | Môi trường Đô thị Tỉnh Lào Cai |
| **XLV** | Chưa lọc | 35 | 3 · 11 · 12 | 3,1 | 0,56 | 4 | Xây lắp và Dịch vụ Sông Đà |
| **GH3** | Loại B1 | 32 | 6 · 7 · 10 | 3,3 | 0,27 | 0 | Công trình Giao thông Hà Nội |
| **TBW** | Chưa lọc | 112 | 30 · 30 · 33 | 3,4 | 0,62 | 0 | Nước sạch Thái Binh |
| **NAU** | Chưa lọc | 23 | 1 · 3 · 7 | 3,5 | 0,14 | 3 | Môi trường và Công trình đô thị Nghệ An |
| **BMD** | File 5 | 21 | 6 · 6 · 6 | 3,5 | 0,56 | 4 | Môi trường và Dịch vụ đô thị Bình Thuận |
| **HLS** | File 5 | 152 | 18 · 28 · 42 | 3,6 | 0,85 | 0 | Sứ kỹ thuật Hoàng Liên Sơn |
| **EMG** | File 5 | 47 | 12 · 11 · 12 | 3,8 | 0,43 | 0 | Thiết bị Phụ tùng Cơ điện |
| **TW3** | Chưa lọc | 22 | 4 · 5 · 6 | 4,0 | 0,64 | 1 | Dược Trung ương 3 |
| **NWT** | Chưa lọc | 26 | 5 · 6 · 6 | 4,1 | 0,27 | 0 | Vận tải Newway |
| **CCV** | Loại B1 | 72 | 10 · 14 · 18 | 4,1 | 1,50 | 2 | Tư vấn Xây dựng Công nghiệp và Đô thị Việt Na |
| **TR1** | Chưa lọc | 77 | 12 · 15 · 18 | 4,2 | 0,65 | 1 | Vận tải 1 Traco |
| **GVT** | File 5 | 836 | 48 · 111 · 196 | 4,3 | 1,10 | 2 | Giấy Việt Trì |
| **VQC** | Chưa lọc | 42 | 12 · 11 · 10 | 4,3 | 0,47 | 4 | Giám định Vinacomin |
| **TSG** | Chưa lọc | 34 | 7 · 7 · 7 | 4,9 | 0,78 | 1 | Thông tin Tín hiệu Đường sắt Sài Gòn |
| **KIP** | Loại B4 | 76 | 7 · 11 · 15 | 5,0 | 0,41 | 2 | K.I.P Việt Nam |
| **UDL** | Chưa lọc | 162 | 11 · 24 · 32 | 5,1 | 1,23 | 4 | Đô thị và Môi trường Đắk Lắk |
| **MPY** | File 5 | 50 | 8 · 9 · 10 | 5,3 | 0,67 | 1 | Môi trường Đô thị Phú Yên |
| **IBD** | File 5 | 44 | 10 · 15 · 8 | 5,3 | 0,39 | 0 | In Tổng hợp Bình Dương |
| **DAN** | Loại B4 | 480 | 76 · 78 · 86 | 5,6 | 0,56 | 0 | Dược Danapha |
| **DPH** | File 5 | 150 | 27 · 25 · 26 | 5,8 | 0,60 | 1 | Dược phẩm Hải Phòng |
| **MA1** | Loại B1 | 324 | 42 · 56 · 55 | 5,9 | 1,22 | 2 | Thiết bị |

## 6. Bước tiếp theo đề xuất

1. **Đọc BCTC bán niên 2026** của 4 mã nhóm A và các mã nhóm B có thanh khoản tốt hơn (CAT, HPP, ALV, QHW) để xác nhận lãi chưa sụt giảm.
2. **Chạy phễu lọc** cho các mã chưa lọc: SIV, SB1, NBE, USD, NHD, MTP, SNC, QHW, MTV.
3. **File CSV kèm theo:** [core-pe-cheap-annual-2026-12-11.csv](core-pe-cheap-annual-2026-12-11.csv) gồm 26 mã đạt và 25 mã không có thanh khoản.

**Nguồn tham khảo định tính:**
- MQN: [Báo Pháp Luật — MQN chia cổ tức bằng cổ phiếu 13,5%](https://doanhnhan.baophapluat.vn/moi-truong-do-thi-quang-ngai-mqn-chuan-bi-chia-co-tuc-bang-co-phieu-ty-le-13-5.html), [Nhà Đầu Tư — MQN mở rộng sang phát triển nhà ở](https://nhadautu.vn/moi-truong-do-thi-quang-ngai-mo-rong-sang-linh-vuc-phat-trien-nha-o-d107067.html)
- BNA: [Vietstock — BNA bị đưa vào diện kiểm soát](https://vietstock.vn/2026/05/bna-bi-dua-vao-dien-kiem-soat-830-1442879.htm)
