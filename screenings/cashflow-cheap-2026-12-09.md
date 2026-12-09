# 💵 Doanh Nghiệp Dòng Tiền Đều, Vốn Hóa Chỉ Vài Lần Dòng Tiền / Lợi Nhuận — Ưu Tiên Vốn Hóa Nhỏ & Siêu Nhỏ

- **Ngày dữ liệu:** vốn hóa theo giá đóng cửa 09/12/2026; BCTC năm 2021–2025 và 4 quý gần nhất (Q4/2025–Q3/2026); bảng cân đối tại 30/09/2026; thanh khoản 20 phiên gần nhất.
- **Nguồn:** VNDirect Finfo API (`/v4/financial_statements`, `/v4/ratios/latest`, `/v4/stock_prices`). Đã quét toàn bộ 1.642 mã trong [listed_companies.json](../companies/listed_companies.json); 1.363 mã có đủ số liệu 5 năm.
- **Quy ước:** định giá thể hiện bằng **vốn hóa (tỷ VNĐ)**. LNST là **LNST công ty mẹ**. FCF = CFO − chi mua sắm TSCĐ. Tiền ròng = tiền + đầu tư tài chính ngắn hạn − vay ngắn hạn − vay dài hạn. EV = vốn hóa − tiền ròng.

## 1. Bộ lọc

| # | Tiêu chí | Ngưỡng |
|---|---|---|
| 1 | Lợi nhuận đều | LNST mẹ dương cả 5 năm 2021–2025 và tổng 4 quý gần nhất |
| 2 | Dòng tiền đều | CFO dương cả 5 năm và 4 quý gần nhất; FCF dương ít nhất 3/5 năm |
| 3 | Lợi nhuận là tiền thật | Tổng CFO 5 năm / Tổng LNST 5 năm ≥ 0,7 |
| 4 | Rẻ so với dòng tiền | **(a)** Vốn hóa ≤ 8 lần FCF bình quân 5 năm **và** ≤ 8 lần LNST (lấy số thấp hơn giữa bình quân 5 năm và 4 quý gần nhất); **hoặc (b)** EV ≤ 5 lần FCF bình quân **và** vốn hóa ≤ 10 lần LNST |

**Kết quả:** 187 mã đạt tiêu chí 1–3, trong đó **32 mã** đạt thêm tiêu chí 4: 11 mã siêu nhỏ, 11 mã nhỏ, 10 mã vừa và lớn. Chỉ 5 mã đạt mức gắt nhất (≤ 6 lần cả FCF lẫn LNST): **NBC, HTI, DHB, EID, CLH**. Ngân hàng, chứng khoán và bảo hiểm không có trong danh sách vì báo cáo theo mẫu riêng, CFO không phản ánh dòng tiền kinh doanh.

> [!WARNING]
> - **Thanh khoản là cái giá của sự rẻ.** 17/22 mã vốn hóa dưới 1.000 tỷ giao dịch dưới 0,2 tỷ/phiên; BED không có phiên khớp lệnh nào trong 20 phiên, VSM và VSI chỉ có 7. Riêng TV1 (3,6 tỷ/phiên) và VTO (~1 tỷ/phiên) dễ mua bán hơn.
> - **Công ty con của doanh nghiệp nhà nước chiếm đa số** (TKV, Petrolimex, Sabeco, Vinachem, IDICO, Tân Cảng...). Dòng tiền đều nhờ được công ty mẹ bao tiêu, nhưng cổ đông nhỏ phụ thuộc vào chính sách cổ tức và giá giao dịch nội bộ do công ty mẹ quyết định.
> - **Cổ tức 2025/VH** là tiền cổ tức thực chi trong năm 2025 trên vốn hóa hiện tại. QPH ra 53,5% vì có đợt chi đặc biệt 100% mệnh giá (186 tỷ) từ lợi nhuận giữ lại, không lặp lại hằng năm.
> - Đây là danh sách sàng lọc định lượng, không phải khuyến nghị đầu tư. Các ngưỡng ở trên do tôi tự đặt để trả lời câu hỏi "vốn hóa vài lần dòng tiền".

## 2. ⭐ Đáng chú ý nhất trong nhóm nhỏ và siêu nhỏ

Đây là các mã có dòng tiền vừa đều vừa rẻ rõ rệt, sau khi loại các trường hợp méo số liệu (xem mục 3).

| Mã | Vốn hóa (tỷ) | Tiền ròng (tỷ) | FCF bq 5N (tỷ) | EV/FCF | P/E 4Q | Vì sao đáng chú ý | Rủi ro chính cần kiểm tra |
|---|---:|---:|---:|---:|---:|---|---|
| **HTI** | 447 | 176 | 179 | 1,5 | 3,2 | FCF tăng đều 75 → 258 tỷ trong 5 năm; vốn hóa chỉ khoảng 2,5 lần FCF; cổ tức khoảng 10%/năm | **Thời hạn thu phí BOT chưa rõ.** IDICO nêu mốc 2033 nhờ đầu tư thêm cầu vượt, nhưng TP.HCM từng nói sẽ tính lại theo kiểm toán. Dòng tiền chấm dứt khi hết hạn thu phí nên P/E thấp là hợp lý một phần. |
| **EID** | 290 | 321 | 80 | âm | 3,1 | Tiền ròng lớn hơn cả vốn hóa; LNST 64–92 tỷ đều; cổ tức tiền mặt khoảng 10%/năm | Bộ "Kết nối tri thức" (EID tham gia phát hành) được chọn làm bộ SGK dùng chung từ năm học 2026–2027, có lợi về sản lượng. Nhưng giá SGK đã giảm mạnh và lộ trình miễn phí SGK đến 2030 có thể làm biên lợi nhuận giảm. CFO dao động mạnh (18–229 tỷ). |
| **WSB** | 738 | 553 | 90 | 2,0 | 6,8 | Tiền ròng chiếm 75% vốn hóa; LNST 72–109 tỷ đều; cổ tức khoảng 10%/năm | Sản xuất bia cho Sabeco nên biên lợi nhuận do công ty mẹ quyết định. Thanh khoản rất thấp. Chưa qua phễu lọc. |
| **TCW** | 605 | 322 | 78 | 3,7 | 4,3 | LNST tăng đều 72 → 113 tỷ, 4 quý gần nhất 140 tỷ; cổ tức khoảng 8%/năm | Phụ thuộc hệ sinh thái Tân Cảng (giá thuê kho, hợp đồng nội bộ). Chưa qua phễu lọc. |
| **QPH** | 481 | 270 | 74 | 2,8 | 7,3 | Thủy điện hết gánh nợ; LNST 66–77 tỷ cực đều; trả cổ tức rất hào phóng | Sản lượng phụ thuộc thủy văn. Sau đợt chia đặc biệt, VCSH còn khoảng 330 tỷ. Báo chí ghi nhận Tổng giám đốc muốn thoái vốn. Chưa qua phễu lọc. |
| **UIC** | 440 | 246 | 41 | 4,8 | 3,9 | Độc quyền phân phối điện nước KCN Nhơn Trạch 1; LNST năm 2025 gần gấp đôi, lên 102 tỷ | Cần làm rõ LNST tăng vọt năm 2025 là bền vững hay một lần (bán dự án nhà ở?). FCF các năm trước khá thấp (7–50 tỷ). |
| **TV1** | 589 | 69 | 168 | 3,1 | 3,1 | FCF 74–208 tỷ; **thanh khoản tốt nhất nhóm (3,6 tỷ/phiên)** | Lợi nhuận 4 quý gần nhất có khoảng 18% từ lãi khác. Mảng tư vấn phụ thuộc đầu tư lưới điện của EVN. Chưa qua phễu lọc. |
| **NHT** | 276 | -44 | 72 | 4,4 | 4,0 | CFO dương cả 5 năm kể cả năm 2023 khi lãi chỉ 1 tỷ; FCF bình quân 72 tỷ | Phụ thuộc đơn hàng xuất khẩu Mỹ/Nhật (thuế quan, tồn kho nhà bán lẻ). LNST biến động 1–69 tỷ. |
| **VSI** | 238 | 102 | 53 | 2,6 | 4,6 | CFO tăng đều 17 → 70 tỷ, 4 quý gần nhất 120 tỷ; cổ tức khoảng 9%/năm | Đã bị loại ở Bước 1 (xây lắp hạ tầng). Chỉ 7/20 phiên có giao dịch. |

## 3. Các trường hợp số liệu bị méo — rẻ trên giấy nhưng cần trừ hao

| Mã | Vấn đề |
|---|---|
| **NBC, CST** (than TKV) | CFO lớn chủ yếu do khấu hao mỏ, phần lớn bị tái đầu tư vào mở rộng mỏ: FCF năm 2025 âm ở cả hai mã. NBC có **nợ ròng 992 tỷ, gấp 3,4 lần vốn hóa**, nên tỷ lệ VH/FCF 0,9 không phản ánh đúng mức rẻ. EV/FCF 4,1 sát thực tế hơn. |
| **DHB** | LNST 2 → 1.779 → 858 → 7 → 11 tỷ: lãi năm 2022–2023 đến từ giá urê và tái cơ cấu nợ, không phải lợi nhuận đều. Đã bị loại Bước 4. |
| **VIP, VTO** | Lãi đột biến năm 2022 từ thanh lý tài sản (VIP). Đội tàu cũ cần thay mới. Cả hai đã bị loại Bước 4 (ROE thấp). Bù lại, **tiền ròng lớn hơn vốn hóa** (VIP 956 tỷ so với vốn hóa 650 tỷ; VTO 954 tỷ so với 803 tỷ). |
| **HNF** | Nợ ròng 662 tỷ, FCF năm 2025 âm 121 tỷ do đầu tư nhà máy. Tính theo EV thì không rẻ (EV/FCF 14,9). |
| **CLH, FCM** | Xi măng và cọc bê tông, đã bị loại Bước 1. Năm 2024 FCM chỉ lãi 2 tỷ. |
| **PTS, BED, VSM, POV** | Quy mô quá nhỏ (vốn hóa 56–87 tỷ, LNST 5–25 tỷ). BED không có giao dịch. |
| **VCS, DGC** | Rẻ nhưng LNST đang giảm dần (VCS 1.772 → 575 tỷ; DGC 5.565 → 1.854 tỷ trong 4 quý gần nhất). Đây là câu chuyện chu kỳ đi xuống, không phải dòng tiền ổn định. |

## 4. Bảng đầy đủ 32 mã

**Chú thích:** đơn vị tỷ VNĐ · VH/FCF = vốn hóa / FCF bình quân 5 năm · VH/LNST bq = vốn hóa / LNST mẹ bình quân 5 năm · P/E 4Q = vốn hóa / LNST mẹ 4 quý gần nhất · EV/FCF âm nghĩa là tiền ròng lớn hơn vốn hóa · GTGD = giá trị khớp lệnh trung bình 20 phiên (số phiên có giao dịch) · Phễu lọc = kết quả trong [screening_dashboard.md](screening_dashboard.md); "Chưa lọc" là mã chưa tới lượt theo thứ tự ABC.

### Siêu nhỏ (< 300 tỷ)

| Mã | Sàn | Hoạt động chính | Vốn hóa | LNST mẹ 2021→2025 \| 4Q | CFO 2021→2025 \| 4Q | FCF bq 5N | VH/FCF | VH/LNST bq | P/E 4Q | Tiền ròng | EV/FCF | Cổ tức 2025/VH | GTGD (tỷ/phiên) | Phễu lọc |
|---|---|---|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| **PTS** | HNX | Vận tải xăng dầu đường thủy (Petrolimex 51%) | 56 | 11 · 9 · 0 · 4 · 11 \| 17 | 37 · 30 · 22 · 19 · 27 \| 32 | 16 | 3,4 | 7,8 | 3,3 | -32 | 5,3 | 5,0% | 0,05 (18/20) | File 5 |
| **BED** | HNX | Phát hành sách & thiết bị trường học Đà Nẵng | 59 | 6 · 4 · 8 · 7 · 5 \| 18 | 2 · 3 · 11 · 6 · 8 \| 8 | 6 | 9,9 | 9,6 | 3,3 | 38 | 3,6 | 11,2% | 0,00 (0/20) | File 5 |
| **VSM** | HNX | Bãi container depot, sửa chữa container | 76 | 13 · 15 · 12 · 12 · 13 \| 13 | 19 · 15 · 28 · 21 · 6 \| 15 | 9 | 8,7 | 5,9 | 5,8 | 43 | 3,8 | 0,0% | 0,00 (7/20) | File 5 |
| **POV** | UPCOM | Bán lẻ xăng dầu PV Oil Vũng Áng | 87 | 24 · 20 · 14 · 10 · 10 \| 22 | 17 · 33 · 17 · 26 · 10 \| 12 | 11 | 7,7 | 5,5 | 3,9 | 1 | 7,6 | 4,0% | 0,01 (16/20) | Chưa lọc |
| **FCM** | HOSE | Cọc bê tông ly tâm | 114 | 13 · 21 · 14 · 2 · 19 \| 15 | 54 · 58 · 1 · 76 · 27 \| 28 | 40 | 2,8 | 8,3 | 7,7 | 77 | 0,9 | 0,0% | 0,05 (20/20) | Loại B1 |
| **BRC** | HOSE | Băng tải cao su kỹ thuật | 134 | 22 · 19 · 19 · 22 · 21 \| 24 | 14 · 17 · 40 · 23 · 29 \| 4 | 18 | 7,4 | 6,5 | 5,5 | -1 | 7,4 | 11,1% | 0,01 (8/20) | File 5 |
| **VSI** | HOSE | Xây lắp cấp thoát nước | 238 | 50 · 24 · 26 · 26 · 37 \| 52 | 17 · 62 · 62 · 67 · 70 \| 120 | 53 | 4,5 | 7,3 | 4,6 | 102 | 2,6 | 9,2% | 0,00 (7/20) | Loại B1 |
| **CLH** | HNX | Xi măng La Hiên (VVMI) | 274 | 54 · 56 · 47 · 39 · 42 \| 55 | 126 · 90 · 33 · 78 · 36 \| 66 | 64 | 4,3 | 5,7 | 5,0 | 191 | 1,3 | 10,2% | 0,04 (15/20) | Loại B1 |
| **NHT** | HOSE | Đồ chơi gỗ xuất khẩu | 276 | 54 · 66 · 1 · 23 · 48 \| 69 | 59 · 144 · 99 · 53 · 71 \| 117 | 72 | 3,8 | 7,2 | 4,0 | -44 | 4,4 | 0,0% | 0,05 (19/20) | File 5 |
| **EID** | HNX | Sách giáo khoa Kết nối tri thức (NXBGD) | 290 | 49 · 74 · 72 · 75 · 64 \| 92 | 64 · 18 · 229 · 52 · 48 \| 18 | 80 | 3,6 | 4,3 | 3,1 | 321 | -0,4 | 10,4% | 0,05 (18/20) | File 5 |
| **NBC** | HNX | Than hầm lò Núi Béo (TKV) | 292 | 45 · 47 · 104 · 37 · 41 \| 62 | 641 · 535 · 610 · 435 · 299 \| 463 | 312 | 0,9 | 5,3 | 4,7 | -992 | 4,1 | 6,3% | 0,45 (20/20) | File 5 |

### Nhỏ (300–1.000 tỷ)

| Mã | Sàn | Hoạt động chính | Vốn hóa | LNST mẹ 2021→2025 \| 4Q | CFO 2021→2025 \| 4Q | FCF bq 5N | VH/FCF | VH/LNST bq | P/E 4Q | Tiền ròng | EV/FCF | Cổ tức 2025/VH | GTGD (tỷ/phiên) | Phễu lọc |
|---|---|---|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| **UIC** | HOSE | Phân phối điện nước KCN Nhơn Trạch 1 | 440 | 55 · 52 · 49 · 57 · 102 \| 113 | 58 · 83 · 54 · 91 · 136 \| 103 | 41 | 10,8 | 7,0 | 3,9 | 246 | 4,8 | 0,0% | 0,18 (15/20) | File 5 |
| **HTI** | HOSE | Thu phí BOT QL1A An Sương–An Lạc | 447 | 36 · 55 · 57 · 64 · 169 \| 142 | 86 · 190 · 182 · 220 · 267 \| 233 | 179 | 2,5 | 5,8 | 3,2 | 176 | 1,5 | 10,0% | 0,17 (20/20) | File 5 |
| **QPH** | UPCOM | Thủy điện Quế Phong (Nghệ An) | 481 | 70 · 74 · 72 · 71 · 77 \| 66 | 108 · 79 · 74 · 66 · 50 \| 59 | 74 | 6,5 | 6,6 | 7,3 | 270 | 2,8 | 53,5% | 0,05 (11/20) | Chưa lọc |
| **SKV** | UPCOM | Nước yến Sanest Khánh Hòa | 518 | 79 · 103 · 103 · 62 · 68 \| 69 | 109 · 91 · 55 · 90 · 142 \| 113 | 70 | 7,4 | 6,2 | 7,5 | -4 | 7,4 | 8,1% | 0,04 (17/20) | Chưa lọc |
| **TV1** | UPCOM | Tư vấn điện + thủy điện Sông Bung 5 | 589 | 39 · 121 · 69 · 87 · 150 \| 188 | 149 · 207 · 78 · 211 · 208 \| 188 | 168 | 3,5 | 6,3 | 3,1 | 69 | 3,1 | 2,6% | 3,64 (20/20) | Chưa lọc |
| **HNF** | UPCOM | Bánh kẹo Hữu Nghị | 603 | 52 · 120 · 71 · 178 · 102 \| 82 | 135 · 167 · 160 · 242 · 205 \| 112 | 85 | 7,1 | 5,8 | 7,4 | -662 | 14,9 | 9,9% | 0,00 (8/20) | File 5 |
| **TCW** | UPCOM | Kho vận Tân Cảng | 605 | 72 · 81 · 89 · 97 · 113 \| 140 | 95 · 104 · 123 · 36 · 150 \| 136 | 78 | 7,8 | 6,7 | 4,3 | 322 | 3,7 | 8,3% | 0,08 (18/20) | Chưa lọc |
| **VIP** | HOSE | Vận tải xăng dầu đường biển | 650 | 10 · 248 · 87 · 93 · 86 \| 68 | 160 · 163 · 173 · 93 · 135 \| 5 | 134 | 4,9 | 6,2 | 9,5 | 956 | -2,3 | 10,5% | 0,20 (20/20) | Loại B4 |
| **CST** | HNX | Than lộ thiên Cao Sơn (TKV) | 668 | 107 · 358 · 280 · 130 · 83 \| 75 | 500 · 1.154 · 250 · 290 · 170 \| 640 | 221 | 3,0 | 3,5 | 8,9 | 66 | 2,7 | 6,4% | 1,48 (20/20) | File 5 |
| **WSB** | UPCOM | Bia Sài Gòn Miền Tây (Sabeco) | 738 | 98 · 72 · 83 · 83 · 98 \| 109 | 156 · 37 · 133 · 99 · 105 \| 100 | 90 | 8,2 | 8,5 | 6,8 | 553 | 2,0 | 9,7% | 0,05 (17/20) | Chưa lọc |
| **VTO** | HOSE | Vận tải xăng dầu đường biển | 803 | 129 · 73 · 76 · 111 · 121 \| 168 | 236 · 174 · 324 · 273 · 218 \| 210 | 205 | 3,9 | 7,9 | 4,8 | 954 | -0,7 | 9,9% | 0,99 (20/20) | Loại B4 |

### Vừa và lớn (≥ 1.000 tỷ)

| Mã | Sàn | Hoạt động chính | Vốn hóa | LNST mẹ 2021→2025 \| 4Q | CFO 2021→2025 \| 4Q | FCF bq 5N | VH/FCF | VH/LNST bq | P/E 4Q | Tiền ròng | EV/FCF | Cổ tức 2025/VH | GTGD (tỷ/phiên) | Phễu lọc |
|---|---|---|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| **GHC** | HOSE | Thủy điện Gia Lai | 1.082 | 107 · 158 · 156 · 181 · 169 \| 189 | 165 · 184 · 186 · 164 · 185 \| 72 | 173 | 6,3 | 7,0 | 5,7 | -53 | 6,6 | 8,8% | 0,23 (20/20) | File 5 |
| **SMB** | HOSE | Bia Sài Gòn Miền Trung (Sabeco) | 1.149 | 159 · 185 · 154 · 179 · 177 \| 161 | 292 · 128 · 162 · 137 · 230 \| 53 | 158 | 7,3 | 6,7 | 7,1 | 306 | 5,3 | 14,3% | 0,29 (20/20) | File 5 |
| **PVP** | HOSE | Vận tải dầu thô (PV Trans) | 1.670 | 193 · 216 · 188 · 207 · 198 \| 322 | 183 · 517 · 435 · 418 · 563 \| 634 | 168 | 10,0 | 8,3 | 5,2 | 1.126 | 3,2 | 6,2% | 10,35 (20/20) | File 5 |
| **PAT** | UPCOM | Phốt pho vàng Lào Cai | 1.751 | 256 · 963 · 286 · 265 · 343 \| 291 | 433 · 1.140 · 287 · 464 · 371 \| 273 | 530 | 3,3 | 4,1 | 6,0 | 492 | 2,4 | 3,6% | 0,28 (20/20) | Chưa lọc |
| **DDV** | UPCOM | Phân bón DAP Đình Vũ | 2.029 | 191 · 360 · 69 · 175 · 631 \| 394 | 270 · 11 · 704 · 445 · 554 \| 40 | 337 | 6,0 | 7,1 | 5,2 | 1.108 | 2,7 | 6,5% | 3,98 (20/20) | File 5 |
| **DHB** | UPCOM | Phân đạm Hà Bắc | 2.760 | 2 · 1.779 · 858 · 7 · 11 \| 1.038 | 1.379 · 2.687 · 487 · 263 · 592 \| 2.255 | 1.067 | 2,6 | 5,2 | 2,7 | 96 | 2,5 | 0,0% | 0,20 (20/20) | Loại B4 |
| **SCS** | HOSE | Ga hàng hóa Tân Sơn Nhất | 3.943 | 564 · 646 · 498 · 693 · 751 \| 744 | 591 · 588 · 455 · 666 · 735 \| 656 | 589 | 6,7 | 6,3 | 5,3 | 1.594 | 4,0 | 15,3% | 3,43 (20/20) | File 5 |
| **QTP** | UPCOM | Nhiệt điện Quảng Ninh 1.200MW | 4.507 | 578 · 764 · 612 · 619 · 1.036 \| 1.239 | 1.802 · 1.438 · 1.149 · 1.199 · 1.705 \| 1.244 | 1.451 | 3,1 | 6,2 | 3,6 | 1.856 | 1,8 | 12,0% | 1,26 (20/20) | Chưa lọc |
| **VCS** | HNX | Đá thạch anh nhân tạo | 4.528 | 1.772 · 1.149 · 846 · 807 · 694 \| 575 | 1.095 · 1.192 · 1.329 · 1.717 · 653 \| 842 | 1.125 | 4,0 | 4,3 | 7,9 | 1.723 | 2,5 | 13,4% | 0,49 (20/20) | File 5 |
| **DGC** | HOSE | Phốt pho vàng, hóa chất | 12.552 | 2.388 · 5.565 · 3.110 · 2.987 · 2.990 \| 1.854 | 2.620 · 5.937 · 2.784 · 3.119 · 1.849 \| 1.354 | 2.907 | 4,3 | 3,7 | 6,8 | 8.370 | 1,4 | 0,3% | 16,93 (20/20) | File 5 |
---

## 5. Bước tiếp theo đề xuất

1. **Chạy phễu lọc sớm cho 8 mã chưa lọc:** POV, QPH, SKV, TV1, TCW, WSB, PAT, QTP.
2. **Phân tích 10-K chuyên sâu** cho HTI (văn bản pháp lý về thời hạn thu phí BOT), WSB và TCW (giao dịch với công ty mẹ, chính sách cổ tức), UIC (nguồn gốc LNST năm 2025).
3. **File CSV kèm theo:** [cashflow-cheap-2026-12-09.csv](cashflow-cheap-2026-12-09.csv).

**Nguồn tham khảo định tính:**
- HTI, thời hạn thu phí: [Nhà Đầu Tư — Chủ đầu tư nói gì về BOT An Sương – An Lạc](https://nhadautu.vn/chu-dau-tu-noi-gi-ve-bot-an-suong--an-lac-d18530.html), [Nhà Đầu Tư — TP HCM sẽ tính lại thời gian thu phí](https://nhadautu.vn/tp-hcm-se-tinh-lai-thoi-gian-thu-phi-bot-an-suong-theo-thuc-te-d18520.html)
- QPH, cổ tức đặc biệt: [VSD](https://vsd.vn/en/ad/187643), [Báo Pháp Luật — QPH đề xuất chia cổ tức 100%](https://doanhnhan.baophapluat.vn/tong-giam-doc-muon-thoai-von-thuy-dien-que-phong-qph-bat-ngo-de-xuat-chia-co-tuc-100-86466.html)
- EID, chính sách SGK: [VnEconomy — một bộ SGK thống nhất từ 2026–2027](https://vneconomy.vn/tu-nam-hoc-2026-2027-viet-nam-chi-su-dung-mot-bo-sach-giao-khoa-thong-nhat-tren-toan-quoc.htm), [Báo Đầu Tư — giá SGK năm học 2026–2027 giảm mạnh](https://baodautu.vn/gia-sach-giao-khoa-nam-hoc-2026-2027-giam-manh-d611612.html)
