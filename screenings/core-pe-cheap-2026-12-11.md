# 🔎 Lọc Cổ Phiếu Rẻ Theo P/E Trên Lãi Cốt Lõi

- **Ngày dữ liệu:** vốn hóa ngày 10/12/2026; BCTC 8 quý gần nhất (Q4/2024–Q3/2026) và BCTC năm 2021–2025; thanh khoản 20 phiên đến 11/12/2026.
- **Nguồn:** VNDirect Finfo API (`/v4/financial_statements`, `/v4/ratios/latest`, `/v4/stock_prices`). Đã quét toàn bộ 1.642 mã trong [listed_companies.json](../companies/listed_companies.json).
- **Quy ước:** định giá thể hiện bằng **vốn hóa (tỷ VNĐ)**. Lợi nhuận là phần thuộc **cổ đông công ty mẹ**. Tiền ròng = tiền và đầu tư tài chính ngắn hạn − vay ngắn hạn − vay dài hạn.
- **Lý do làm bộ lọc này:** khi xem danh sách P/E thấp nhất thị trường (BNA, VNE, XPH, DRH, SMC...), gần như mọi mã P/E 1–3 lần đều là bẫy: lãi một lần, bị đình chỉ giao dịch, vốn chủ âm hoặc lãi đang ở đỉnh chu kỳ. P/E chỉ có ý nghĩa khi mẫu số là lãi lặp lại được.

## 1. Cách tính lãi cốt lõi

Lãi cốt lõi trước thuế của mỗi quý được tính như sau:

```
Lãi cốt lõi = Lãi gộp − Chi phí bán hàng − Chi phí quản lý (đã chỉnh) − Chi phí tài chính
            + Doanh thu tài chính (đã chặn trần) + Lãi công ty liên kết (đã chặn trần)
```

| Khoản mục | Cách xử lý | Bẫy được loại |
|---|---|---|
| Thu nhập khác, lãi bán BĐS đầu tư | **Bỏ hoàn toàn** | Thanh lý đất, bán tàu, lãi mua rẻ công ty con (L10, SMC, GTX, TPP, VST) |
| Doanh thu tài chính | Mỗi quý chặn ở mức **2 lần trung vị 8 quý** | Cổ tức đột biến, lãi bán khoản đầu tư (XPH 113 tỷ từ Xavinco, VNE 125 tỷ) |
| Chi phí quản lý | Mỗi quý ít nhất bằng **50% trung vị 8 quý** và 50% chi phí quản lý bình quân năm, không âm | Hoàn nhập dự phòng làm chi phí quản lý âm (DLG, ABC, SMC) |
| Chi phí tài chính | Trừ toàn bộ, nhưng không cho phép âm | Hoàn nhập dự phòng đầu tư (KSQ) |
| Lãi công ty liên kết | Chặn ở mức 2 lần trung vị | Lãi liên kết đột biến |

Sau đó trừ thuế theo thuế suất thực tế 4 quý (dùng 20% nếu số liệu bất thường) và nhân với tỷ lệ phần lợi nhuận thuộc công ty mẹ. Lãi cốt lõi các năm 2021–2025 được tính theo cùng công thức trên BCTC năm.

- **P/E lõi** = Vốn hóa / Lãi cốt lõi 4 quý gần nhất.
- **P/E chuẩn hóa** = Vốn hóa / **trung vị** của (lãi cốt lõi 2023, 2024, 2025, 4 quý gần nhất). Chỉ số này để tránh chọn nhầm doanh nghiệp đang ở đỉnh chu kỳ.

## 2. Bộ lọc

| # | Tiêu chí | Số mã bị loại |
|---|---|---:|
| 0 | Có đủ BCTC 4 quý Q4/2025–Q3/2026 và vốn hóa (ngân hàng, chứng khoán, bảo hiểm không áp dụng) | 604 (còn lại 1.038 mã) |
| 1 | **P/E lõi ≤ 6** (lãi cốt lõi 4 quý dương) | 867 |
| 2 | Lãi cốt lõi 4 quý ≥ 3 tỷ | 0 |
| 3 | Lãi cốt lõi 2 quý gần nhất ≥ 30% lãi cốt lõi 4 quý (không sụp đổ gần đây) | 16 |
| 4 | Lãi cốt lõi năm 2024 và 2025 đều dương | 9 |
| 5 | **P/E chuẩn hóa ≤ 10** | 24 |
| 6 | Vốn chủ sở hữu công ty mẹ dương | 0 |
| 7 | Tổng CFO 2023–2025 dương | 15 |
| 8 | Có giá đến tháng 12/2026 và ít nhất 5/20 phiên có khớp lệnh | 9 |

**Kết quả: 98 mã đạt.** Trong đó **15 mã thuộc nhóm A** (chất lượng cao nhất), đạt thêm cả các điều kiện sau:
- P/E lõi ≤ 5 và P/E chuẩn hóa ≤ 7.
- CFO 3 năm ≥ 0,8 lần lãi cốt lõi.
- Thanh khoản ≥ 0,1 tỷ/phiên.
- Không có quý nào lãi gộp vượt 2,5 lần trung vị.
- Thu nhập khác dưới 20% lãi cốt lõi.

> [!WARNING]
> - **604 mã không được xét** vì thiếu ít nhất một quý BCTC (chủ yếu là mã UPCOM chỉ nộp báo cáo bán niên hoặc nộp chậm). Nhóm này đã được lọc riêng bằng số liệu năm trong [core-pe-cheap-annual-2026-12-11.md](core-pe-cheap-annual-2026-12-11.md) (26 mã đạt, 4 mã nhóm A).
> - **Công thức không tách được lãi gộp đột biến** từ bàn giao bất động sản hay quyết toán công trình. Bộ lọc 3 và 5 đã loại BTH, L10, BCE, PNJ, nhưng mã có cờ "lãi gộp đột biến" trong CSV vẫn cần đọc thuyết minh.
> - **Số liệu cần đối chiếu:** vốn hóa VNDirect của ALC (1.039 tỷ) và ABT (702 tỷ) lệch hơn 20% so với giá × vốn điều lệ (706 và 863 tỷ). Doanh thu 4 quý của GDH (3.200 tỷ) cao hơn nhiều so với doanh thu cả năm 2025 (1.839 tỷ).
> - Đây là danh sách sàng lọc định lượng, không phải khuyến nghị đầu tư. Các ngưỡng ở trên do tôi tự đặt.

## 3. Bẫy P/E thấp đã bị loại

Đây là các mã nằm trong danh sách P/E thấp nhất thị trường. Sau khi tính lại theo lãi cốt lõi, chúng không còn rẻ.

| Mã | Vốn hóa | LNST mẹ 4Q | P/E báo cáo | Lãi lõi 4Q | P/E lõi | Lãi lõi theo quý Q4/25 · Q1 · Q2 · Q3/26 | Lý do loại |
|---|---:|---:|---:|---:|---:|---|---|
| **VNE** | 146 | 114 | 1,3 | -54 | lỗ lõi | 18 · -20 · -38 · -13 | Q4/2025 lãi nhờ 125 tỷ doanh thu tài chính và hoàn nhập chi phí quản lý; hoạt động cốt lõi lỗ |
| **XPH** | 162 | 111 | 1,5 | -5 | lỗ lõi | -1 · -1 · -0 · -3 | 113,5 tỷ cổ tức từ Xavinco trong Q2/2026; bán hàng lỗ |
| **SMC** | 729 | 434 | 1,7 | -149 | lỗ lõi | -52 · -49 · -26 · -22 | Bán đất và tài sản công ty con, hoàn nhập dự phòng nợ Novaland; kinh doanh thép lỗ |
| **DLG** | 590 | 398 | 1,5 | -82 | lỗ lõi | 21 · -29 · -39 · -34 | Quý nào cũng hoàn nhập dự phòng (chi phí quản lý âm) và có lãi tài chính; cốt lõi lỗ, lỗ lũy kế lớn |
| **PNJ** | 5.731 | 1.690 | 3,4 | 1.612 | 3,6 | 1.246 · 1.533 · -890 · -277 | Bộ lọc 3: Q2 và Q3/2026 lỗ cốt lõi (Q2 lãi gộp âm 667 tỷ); vốn hóa đã giảm khoảng 80% |
| **BTH** | 475 | 243 | 2,0 | 243 | 2,0 | 154 · 29 · 51 · 9 | Bộ lọc 3: lãi đến từ bàn giao căn hộ Hoàng Thành Pearl, doanh thu Q3/2026 chỉ còn 2 tỷ |
| **L10** | 352 | 164 | 2,2 | 160 | 2,2 | 13 · 4 · 33 · 109 | Bộ lọc 5: Q3/2026 quyết toán công trình (biên gộp 37%); P/E chuẩn hóa 11; CFO âm 3/5 năm |
| **VPS** | 201 | 125 | 1,6 | 18 | 10,9 | 12 · -0 · 3 · 4 | Bộ lọc 1: 192 tỷ thu nhập khác Q2/2026; P/E lõi 10,9 |
| **TN1** | 793 | 318 | 2,5 | 154 | 5,2 | 34 · 14 · 53 · 54 | Bộ lọc 5: thu nhập khác 91 tỷ và lãi tài chính 79 tỷ; P/E chuẩn hóa 10,5 |
| **TPP** | 629 | 216 | 2,9 | 63 | 10,0 | 2 · 7 · 15 · 39 | Bộ lọc 1: 198 tỷ thu nhập khác Q4/2025; P/E lõi 10 |
| **SDT** | 141 | 64 | 2,2 | -27 | lỗ lõi | -26 · 3 · -7 · 3 | 79 tỷ thu nhập khác Q4/2025; cốt lõi lỗ |
| **ABC** | 201 | 110 | 1,8 | 36 | 5,6 | 9 · 8 · 10 · 9 | Bộ lọc 5: hoàn nhập 73 tỷ dự phòng vụ kiện; P/E chuẩn hóa 10,7 |
| **BCE** | 226 | 111 | 2,0 | 108 | 2,1 | 97 · -17 · -10 · 38 | Bộ lọc 7: lãi Q4/2025 dồn vào một đợt ghi nhận; tổng CFO 2023–2025 âm (năm 2025 âm 295 tỷ) |

## 4. ⭐ Nhóm A: 15 mã rẻ theo lãi cốt lõi, chất lượng cao nhất

**Chú thích:** đơn vị tỷ VNĐ · CFO/lãi lõi 3N = tổng CFO 2023–2025 / tổng lãi cốt lõi 2023–2025 · Phễu lọc = kết quả trong [screening_dashboard.md](screening_dashboard.md).

| Mã | Sàn | Phễu lọc | Vốn hóa | LNST mẹ 4Q | Lãi lõi 4Q | P/E báo cáo | P/E lõi | P/E chuẩn hóa | Lãi lõi 2023 · 2024 · 2025 | P/B | Tiền ròng | CFO/lãi lõi 3N | GTGD tỷ/phiên |
|---|---|---|---:|---:|---:|---:|---:|---:|---|---:|---:|---:|---|
| **GDH** | UPCOM | Loại B1 | 132 | 78 | 80 | 1,7 | **1,7** | 3,1 | – · 11 · 43 | 0,52 | -116 | 5,5 | 0,13 (20/20) |
| **THT** | HNX | File 5 | 179 | 77 | 74 | 2,3 | **2,4** | 3,5 | 69 · 18 · 35 | 0,49 | -376 | 5,4 | 0,33 (20/20) |
| **HTI** | HOSE | File 5 | 445 | 142 | 141 | 3,1 | **3,1** | 5,5 | 57 · 60 · 102 | 0,66 | 176 | 3,1 | 0,17 (20/20) |
| **DC4** | HOSE | Loại B1 | 593 | 169 | 167 | 3,5 | **3,5** | 4,1 | 114 · 121 · 180 | 0,43 | -44 | 0,9 | 0,39 (20/20) |
| **RAL** | HOSE | File 5 | 1.660 | 463 | 463 | 3,6 | **3,6** | 3,5 | 495 · 508 · 330 | 0,47 | -1.430 | 1,1 | 0,18 (20/20) |
| **ALC** | UPCOM | File 5 | 1.039 | 279 | 279 | 3,7 | **3,7** | 3,8 | 172 · 262 · 284 | 0,58 | -140 | 2,2 | 0,14 (20/20) |
| **UIC** | HOSE | File 5 | 444 | 113 | 113 | 3,9 | **3,9** | 5,5 | 45 · 60 · 103 | 0,69 | 246 | 1,4 | 0,19 (17/20) |
| **PAN** | HOSE | Loại B4 | 4.124 | 1.233 | 1.043 | 3,3 | **4,0** | 5,8 | 520 · 669 · 746 | 0,74 | 1.390 | 1,6 | 15,48 (20/20) |
| **HVT** | HNX | File 5 | 486 | 123 | 122 | 4,0 | **4,0** | 5,3 | 66 · 85 · 99 | 0,86 | 99 | 1,6 | 0,24 (20/20) |
| **HTG** | HOSE | File 5 | 1.467 | 356 | 342 | 4,1 | **4,3** | 5,2 | 162 · 262 · 302 | 1,11 | -175 | 1,5 | 0,36 (20/20) |
| **TNG** | HNX | File 5 | 2.060 | 474 | 457 | 4,3 | **4,5** | 5,9 | 234 · 321 · 380 | 1,01 | -3.543 | 1,8 | 7,82 (20/20) |
| **AAA** | HOSE | Loại B4 | 2.429 | 581 | 536 | 4,2 | **4,5** | 5,7 | 292 · 407 · 441 | 0,42 | -1.084 | 4,0 | 4,63 (20/20) |
| **NCT** | HOSE | File 5 | 2.007 | 440 | 423 | 4,6 | **4,7** | 6,3 | 219 · 265 · 377 | 2,56 | 671 | 1,1 | 1,61 (20/20) |
| **ABT** | HOSE | File 5 | 702 | 152 | 141 | 4,6 | **5,0** | 6,1 | 56 · 90 · 141 | 0,96 | 163 | 0,9 | 0,30 (20/20) |
| **TCL** | HOSE | File 5 | 858 | 175 | 172 | 4,9 | **5,0** | 6,0 | 126 · 137 · 150 | 1,20 | 222 | 1,1 | 0,27 (20/20) |

### Vì sao thị trường đang định giá thấp các mã nhóm A

| Mã | Hoạt động | Lý do có thể khiến giá thấp / rủi ro cần kiểm tra |
|---|---|---|
| **GDH** | Tổng thầu xây lắp và cơ điện | Biên gộp khoảng 6%, thuộc ngành ngoài vòng tròn năng lực (Loại B1). Mới lên UPCOM năm 2026, giá giảm từ 17,5 xuống 8,3. **Số liệu quý và năm trên VNDirect không khớp nhau**, cần đối chiếu BCTC gốc. |
| **THT** | Than lộ thiên TKV | Giá bán do TKV quyết định. **CFO giảm từ 751 tỷ (2021) xuống 41 tỷ (2025)**, cần xem tiền có đang bị giữ ở phải thu từ TKV không. Nợ ròng 376 tỷ. |
| **HTI** | Thu phí BOT An Sương–An Lạc | Dòng tiền chấm dứt khi hết thời hạn thu phí. Mốc 2033 chưa được TP.HCM chốt lại. |
| **DC4** | Xây lắp (DICERA) | Ngành ngoài vòng tròn năng lực (Loại B1). **CFO âm 4 năm 2021–2024**, riêng năm 2025 dương 593 tỷ. |
| **RAL** | Bóng đèn, phích nước Rạng Đông | Năm 2025 lãi giảm 39% vì chính sách thuế mới buộc phải chiết khấu, kéo giá giảm từ 109 xuống 71. 6 tháng đầu 2026 LNST tăng 37%. Thanh khoản thấp (chỉ 23,5 triệu cổ phiếu); dự án Hòa Lạc lùi đến 2028; nợ ròng 1.430 tỷ. |
| **ALC** | Tàu chở dầu và hóa chất (8 tàu) | Lợi nhuận theo giá cước, đang hưởng lợi từ căng thẳng ở Hormuz. Kế hoạch LNTT 2026 chỉ 180 tỷ, thấp hơn năm 2025. Mới lên UPCOM từ 01/2026. |
| **UIC** | Phân phối điện nước KCN Nhơn Trạch | Lãi năm 2025 gần gấp đôi; 4 quý gần nhất ổn định 25–33 tỷ/quý. Thanh khoản thấp. |
| **PAN** | Holding thực phẩm (Sao Ta, Lafooco...) | Bị chiết khấu vì là công ty holding: phần lớn lợi nhuận nằm ở công ty con có cổ đông thiểu số. CFO hợp nhất dao động rất mạnh. Xem thêm [companies/PAN/valuation.md](../companies/PAN/valuation.md). |
| **HVT** | Xút – clo Việt Trì | Giá giảm khoảng 29% trong năm. Vừa thay Chủ tịch và Tổng giám đốc. Sắp có capex lớn cho nhà máy xút – clo tại KCN Trung Hà. |
| **HTG, TNG** | Dệt may xuất khẩu | Phụ thuộc đơn hàng Mỹ và chính sách thuế quan. TNG nợ ròng 3.543 tỷ. |
| **AAA** | Bao bì nhựa An Phát | Biên mỏng, ROE thấp kéo dài (Loại B4). P/B 0,42. Nợ ròng 1.084 tỷ. |
| **NCT** | Ga hàng hóa Nội Bài | P/B 2,56 tức không rẻ theo tài sản. Lo ngại mất thị phần khi sân bay Gia Bình hoạt động; lãi Q3/2026 giảm 14%. Dự kiến chia cổ tức 100% bằng tiền mặt. |
| **ABT** | Thủy sản Bến Tre | Vốn hóa VNDirect lệch với giá × vốn điều lệ (702 so với 863 tỷ), cần kiểm tra số cổ phiếu lưu hành. |
| **TCL** | Logistics, xếp dỡ Tân Cảng | Lãi đều 126 → 150 tỷ/năm. Chưa kiểm tra định tính. |

## 5. Nhóm B: 83 mã còn lại đạt bộ lọc

Các mã này rẻ theo lãi cốt lõi nhưng vướng ít nhất một điểm: thanh khoản dưới 0,1 tỷ/phiên, CFO thấp hơn lãi, P/E chuẩn hóa từ 7 đến 10, có quý lãi gộp đột biến, hoặc thu nhập khác lớn. Đã có 45 mã nằm trong File 5.

| Mã | Sàn | Phễu lọc | Vốn hóa | LNST mẹ 4Q | Lãi lõi 4Q | P/E báo cáo | P/E lõi | P/E chuẩn hóa | Lãi lõi 2023 · 2024 · 2025 | P/B | Tiền ròng | CFO/lãi lõi 3N | GTGD tỷ/phiên |
|---|---|---|---:|---:|---:|---:|---:|---:|---|---:|---:|---:|---|
| **HII** | HOSE | File 5 | 529 | 239 | 234 | 2,2 | **2,3** | 9,0 | 62 · 20 · 55 | 0,46 | -39 | 3,5 | 1,44 (20/20) |
| **PDB** | HNX | Loại B1 | 162 | 55 | 55 | 3,0 | **3,0** | 5,0 | 3 · 14 · 51 | 0,97 | 91 | 1,6 | 0,09 (20/20) |
| **ALT** | HNX | Loại B4 | 78 | 26 | 25 | 3,0 | **3,1** | 9,7 | 6 · 4 · 11 | 0,32 | 41 | 3,3 | 0,00 (9/20) |
| **PTS** | HNX | File 5 | 54 | 17 | 16 | 3,2 | **3,3** | 7,6 | -3 · 3 · 11 | 0,46 | -32 | 4,8 | 0,05 (20/20) |
| **HCC** | HNX | Loại B1 | 165 | 49 | 49 | 3,4 | **3,4** | 7,5 | 10 · 13 · 31 | 1,32 | 86 | 1,7 | 0,07 (20/20) |
| **EID** | HNX | File 5 | 290 | 92 | 84 | 3,1 | **3,4** | 3,9 | 72 · 77 · 64 | 0,55 | 321 | 1,5 | 0,05 (18/20) |
| **M10** | UPCOM | File 5 | 632 | 181 | 180 | 3,5 | **3,5** | 4,5 | 96 · 113 · 169 | 0,80 | -232 | 1,6 | 0,02 (15/20) |
| **MNB** | UPCOM | File 5 | 600 | 178 | 170 | 3,4 | **3,5** | 5,4 | 25 · 86 · 138 | 1,03 | -1.091 | 0,7 | 0,02 (8/20) |
| **VGG** | UPCOM | Chưa lọc | 1.671 | 471 | 467 | 3,5 | **3,6** | 5,0 | 164 · 310 · 352 | 0,66 | 1.288 | 0,8 | 0,05 (18/20) |
| **UDJ** | UPCOM | Chưa lọc | 108 | 25 | 30 | 4,4 | **3,6** | 9,9 | 15 · 7 · 6 | 0,43 | 9 | 2,2 | 0,08 (20/20) |
| **QTP** | UPCOM | Chưa lọc | 4.525 | 1.239 | 1.240 | 3,7 | **3,6** | 5,6 | 519 · 553 · 1.067 | 0,76 | 1.856 | 1,9 | 1,25 (20/20) |
| **L18** | HNX | Loại B1 | 675 | 194 | 183 | 3,5 | **3,7** | 3,8 | 19 · 217 · 172 | 0,78 | -1.981 | 0,0 | 0,37 (20/20) |
| **TV1** | UPCOM | Chưa lọc | 591 | 188 | 158 | 3,1 | **3,7** | 4,8 | 77 · 94 · 154 | 1,03 | 69 | 1,5 | 3,45 (20/20) |
| **DXP** | HNX | Loại B4 | 827 | 221 | 213 | 3,7 | **3,9** | 9,7 | 54 · 54 · 116 | 0,74 | 67 | 1,5 | 2,62 (20/20) |
| **C47** | HOSE | Loại B1 | 273 | 70 | 69 | 3,9 | **4,0** | 8,9 | 10 · 1 · 51 | 0,52 | -401 | 8,5 | 0,18 (20/20) |
| **TYA** | HOSE | Loại B4 | 505 | 124 | 126 | 4,1 | **4,0** | 5,1 | 18 · 78 · 120 | 0,75 | -580 | 0,1 | 0,05 (13/20) |
| **KHS** | HNX | Loại B4 | 170 | 45 | 42 | 3,8 | **4,0** | 4,8 | -7 · 28 · 48 | 0,69 | 19 | 2,0 | 0,05 (20/20) |
| **PPH** | UPCOM | Chưa lọc | 2.016 | 529 | 501 | 3,8 | **4,0** | 6,0 | 256 · 300 · 372 | 0,86 | -2 | 0,2 | 0,43 (20/20) |
| **FMC** | HOSE | File 5 | 2.187 | 540 | 536 | 4,0 | **4,1** | 7,2 | 223 · 310 · 296 | 0,86 | 595 | 1,6 | 0,64 (20/20) |
| **PSD** | HNX | File 5 | 892 | 215 | 213 | 4,1 | **4,2** | 8,2 | 63 · 78 · 140 | 0,98 | -951 | 1,0 | 1,12 (20/20) |
| **BMF** | UPCOM | Loại B1 | 104 | 23 | 24 | 4,4 | **4,2** | 6,8 | 7 · 16 · 15 | 0,48 | -147 | 0,5 | 0,00 (8/20) |
| **TNS** | UPCOM | Chưa lọc | 64 | 14 | 15 | 4,4 | **4,3** | 4,2 | 4 · 40 · 15 | 0,60 | -11 | 1,6 | 0,00 (5/20) |
| **TOT** | HNX | File 5 | 132 | 32 | 31 | 4,2 | **4,3** | 6,0 | 22 · 18 · 22 | 0,82 | -127 | 2,0 | 0,06 (15/20) |
| **VNL** | HOSE | File 5 | 265 | 54 | 62 | 5,0 | **4,3** | 5,0 | 35 · 47 · 59 | 0,72 | 109 | 0,3 | 0,10 (14/20) |
| **DTG** | HNX | File 5 | 134 | 32 | 31 | 4,3 | **4,3** | 5,2 | 30 · 22 · 12 | 0,63 | 7 | 1,6 | 0,01 (13/20) |
| **HUB** | HOSE | Loại B1 | 308 | 77 | 71 | 4,0 | **4,3** | 5,0 | 55 · 62 · 61 | 0,47 | 226 | 0,7 | 0,23 (20/20) |
| **HDM** | UPCOM | File 5 | 623 | 148 | 144 | 4,2 | **4,3** | 5,0 | 96 · 107 · 148 | 1,07 | -58 | 1,5 | 0,03 (15/20) |
| **PJC** | HNX | File 5 | 230 | 54 | 53 | 4,3 | **4,3** | 7,5 | 24 · 25 · 37 | 1,36 | 42 | 2,0 | 0,01 (8/20) |
| **VCP** | UPCOM | Chưa lọc | 2.766 | 701 | 635 | 3,9 | **4,4** | 8,8 | 112 · 262 · 370 | 1,04 | -3.089 | 2,3 | 12,77 (20/20) |
| **POV** | UPCOM | Chưa lọc | 88 | 22 | 20 | 4,0 | **4,4** | 8,1 | 10 · 11 · 11 | 0,44 | 1 | 1,7 | 0,01 (15/20) |
| **TCW** | UPCOM | Chưa lọc | 607 | 140 | 139 | 4,3 | **4,4** | 5,5 | 93 · 103 · 119 | 1,48 | 322 | 1,0 | 0,09 (18/20) |
| **NNC** | HOSE | Loại B1 | 984 | 214 | 225 | 4,6 | **4,4** | 9,3 | 36 · 63 · 148 | 1,50 | 273 | 1,4 | 2,64 (20/20) |
| **EMS** | UPCOM | File 5 | 433 | 99 | 98 | 4,4 | **4,4** | 6,1 | 64 · 69 · 71 | 1,24 | 284 | 1,4 | 0,00 (11/20) |
| **DIH** | HNX | Loại B1 | 45 | 12 | 10 | 3,8 | **4,4** | 3,2 | 15 · 14 · 17 | 0,33 | -196 | 12,9 | 0,01 (17/20) |
| **TIP** | HOSE | File 5 | 962 | 228 | 216 | 4,2 | **4,4** | 5,0 | 173 · 180 · 206 | 0,51 | 458 | 0,2 | 0,35 (20/20) |
| **TFC** | HNX | File 5 | 614 | 139 | 138 | 4,4 | **4,5** | 4,3 | 47 · 151 · 149 | 1,04 | -163 | 0,9 | 0,00 (5/20) |
| **NT2** | HOSE | File 5 | 6.592 | 1.459 | 1.462 | 4,5 | **4,5** | 9,3 | 411 · 25 · 1.014 | 1,22 | 3.578 | 1,6 | 18,55 (20/20) |
| **POS** | UPCOM | Chưa lọc | 698 | 162 | 153 | 4,3 | **4,6** | 7,7 | 45 · 81 · 101 | 0,71 | 1.264 | 3,6 | 0,21 (20/20) |
| **VGS** | HNX | Loại B1 | 1.181 | 277 | 257 | 4,3 | **4,6** | 8,4 | 10 · 108 · 173 | 0,82 | -33 | 2,0 | 7,05 (20/20) |
| **DRI** | UPCOM | File 5 | 964 | 209 | 208 | 4,6 | **4,6** | 7,3 | 77 · 112 · 153 | 1,32 | 237 | 0,9 | 7,06 (20/20) |
| **VGT** | UPCOM | Chưa lọc | 5.263 | 1.160 | 1.122 | 4,5 | **4,7** | 8,6 | 209 · 438 · 790 | 0,65 | -843 | 1,9 | 2,61 (20/20) |
| **PSW** | HNX | File 5 | 117 | 31 | 25 | 3,8 | **4,7** | 9,1 | -0 · 10 · 16 | 0,53 | 26 | 0,5 | 0,06 (18/20) |
| **SAS** | UPCOM | Chưa lọc | 4.107 | 907 | 865 | 4,5 | **4,8** | 7,5 | 259 · 390 · 701 | 2,19 | 945 | 0,7 | 1,21 (20/20) |
| **CTT** | HNX | File 5 | 74 | 19 | 15 | 3,8 | **4,8** | 5,1 | 12 · 14 · 16 | 0,98 | -2 | 5,0 | 0,00 (8/20) |
| **SWC** | UPCOM | Chưa lọc | 1.701 | 372 | 354 | 4,6 | **4,8** | 6,7 | 200 · 243 · 266 | 0,76 | 572 | 1,0 | 0,07 (14/20) |
| **DPR** | HOSE | File 5 | 1.494 | 419 | 309 | 3,6 | **4,8** | 6,1 | 190 · 222 · 268 | 0,52 | 2.599 | 1,3 | 9,09 (20/20) |
| **CLX** | UPCOM | File 5 | 1.129 | 228 | 226 | 5,0 | **5,0** | 6,3 | 160 · 175 · 182 | 0,56 | 263 | 0,5 | 0,66 (20/20) |
| **VTO** | HOSE | Loại B4 | 815 | 168 | 163 | 4,8 | **5,0** | 7,1 | 79 · 106 · 125 | 0,68 | 954 | 2,6 | 1,06 (20/20) |
| **MCF** | HNX | Loại B3 | 75 | 15 | 15 | 4,9 | **5,0** | 8,2 | 10 · 2 · 9 | 0,61 | -42 | 2,5 | 0,02 (16/20) |
| **CLH** | HNX | Loại B1 | 270 | 55 | 54 | 4,9 | **5,0** | 6,0 | 48 · 39 · 42 | 1,39 | 191 | 1,1 | 0,19 (14/20) |
| **VFG** | HOSE | File 5 | 1.635 | 320 | 321 | 5,1 | **5,1** | 5,2 | 296 · 313 · 342 | 0,94 | 374 | 0,3 | 0,12 (18/20) |
| **DDV** | UPCOM | File 5 | 2.028 | 394 | 393 | 5,2 | **5,2** | 7,1 | 66 · 175 · 631 | 0,92 | 1.108 | 2,0 | 4,18 (20/20) |
| **MSH** | HOSE | File 5 | 3.263 | 629 | 631 | 5,2 | **5,2** | 6,4 | 223 · 409 · 606 | 1,49 | 77 | 0,6 | 4,18 (20/20) |
| **PVP** | HOSE | File 5 | 1.680 | 322 | 322 | 5,2 | **5,2** | 8,2 | 188 · 215 · 194 | 0,80 | 1.126 | 2,4 | 10,66 (20/20) |
| **SCS** | HOSE | File 5 | 3.938 | 744 | 746 | 5,3 | **5,3** | 5,7 | 456 · 628 · 753 | 2,17 | 1.594 | 1,0 | 3,22 (20/20) |
| **NFC** | HNX | File 5 | 783 | 148 | 148 | 5,3 | **5,3** | 8,9 | 25 · 44 · 133 | 2,32 | -83 | 1,2 | 0,01 (7/20) |
| **ANT** | HOSE | File 5 | 503 | 99 | 95 | 5,1 | **5,3** | 6,3 | 1 · 66 · 104 | 1,24 | -563 | 0,8 | 0,18 (19/20) |
| **VSI** | HOSE | Loại B1 | 270 | 52 | 51 | 5,2 | **5,3** | 8,5 | 28 · 26 · 36 | 1,13 | 102 | 2,2 | 0,00 (8/20) |
| **BAX** | HNX | Loại B1 | 241 | 45 | 45 | 5,3 | **5,3** | 7,4 | 29 · 27 · 36 | 0,96 | 235 | 0,7 | 0,02 (7/20) |
| **GDT** | HOSE | File 5 | 411 | 74 | 77 | 5,6 | **5,4** | 6,2 | 36 · 56 · 77 | 1,10 | -94 | 1,3 | 0,17 (20/20) |
| **ADG** | HOSE | File 5 | 144 | 26 | 27 | 5,6 | **5,4** | 7,1 | 21 · 19 · 20 | 0,40 | 39 | 1,3 | 0,01 (17/20) |
| **SZB** | HNX | File 5 | 1.350 | 252 | 250 | 5,4 | **5,4** | 6,9 | 113 · 193 · 198 | 1,72 | 426 | 1,3 | 0,24 (20/20) |
| **LHG** | HOSE | File 5 | 1.265 | 288 | 232 | 4,4 | **5,4** | 6,4 | 166 · 154 · 282 | 0,65 | 147 | 0,4 | 0,78 (20/20) |
| **HPA** | HOSE | File 5 | 6.754 | 1.245 | 1.236 | 5,4 | **5,5** | 6,3 | 171 · 917 · 1.391 | 1,43 | 1.552 | 1,9 | 1,60 (20/20) |
| **PJT** | HOSE | File 5 | 204 | 41 | 37 | 5,0 | **5,5** | 8,8 | 18 · 23 · 23 | 0,59 | -75 | 3,6 | 0,00 (12/20) |
| **SED** | HNX | File 5 | 149 | 42 | 27 | 3,6 | **5,5** | 3,5 | 46 · 63 · 40 | 0,40 | 54 | 0,8 | 0,03 (18/20) |
| **PGC** | HOSE | File 5 | 872 | 166 | 158 | 5,3 | **5,5** | 7,8 | 105 · 112 · 112 | 0,97 | 839 | 1,4 | 0,15 (20/20) |
| **PBP** | HNX | File 5 | 52 | 8 | 9 | 6,4 | **5,6** | 6,2 | 8 · 8 · 8 | 0,69 | 117 | 0,1 | 0,00 (14/20) |
| **NQN** | UPCOM | Chưa lọc | 457 | 85 | 82 | 5,4 | **5,6** | 8,1 | 53 · 55 · 57 | 0,67 | -417 | 4,8 | 0,01 (17/20) |
| **VTB** | HOSE | Loại B4 | 125 | 23 | 22 | 5,5 | **5,6** | 9,5 | 12 · 12 · 14 | 0,62 | 90 | 1,6 | 0,02 (15/20) |
| **CDN** | HNX | File 5 | 2.524 | 452 | 448 | 5,6 | **5,6** | 7,6 | 274 · 297 · 367 | 1,09 | 687 | 1,3 | 0,05 (20/20) |
| **IST** | UPCOM | File 5 | 435 | 84 | 77 | 5,2 | **5,6** | 6,0 | 55 · 69 · 82 | 1,52 | 70 | 0,9 | 0,06 (19/20) |
| **TVD** | HNX | File 5 | 414 | 74 | 73 | 5,6 | **5,6** | 4,9 | 148 · 96 · 73 | 0,65 | -838 | 3,2 | 0,21 (20/20) |
| **PTB** | HOSE | File 5 | 2.877 | 525 | 509 | 5,5 | **5,6** | 6,9 | 258 · 341 · 496 | 0,79 | -1.374 | 1,5 | 1,43 (20/20) |
| **BRC** | HOSE | File 5 | 139 | 24 | 24 | 5,7 | **5,7** | 6,6 | 20 · 22 · 20 | 0,66 | -1 | 1,5 | 0,00 (8/20) |
| **BKC** | HNX | Loại B4 | 332 | 57 | 58 | 5,8 | **5,7** | 6,2 | 3 · 50 · 62 | 0,97 | -119 | 1,2 | 0,32 (20/20) |
| **TOS** | UPCOM | Chưa lọc | 5.553 | 983 | 966 | 5,6 | **5,7** | 8,9 | 168 · 406 · 845 | 2,13 | -2.106 | 1,6 | 1,43 (20/20) |
| **GTX** | UPCOM | Loại B3 | 455 | 218 | 78 | 2,1 | **5,8** | 7,6 | – · 55 · 60 | 0,72 | -219 | 4,0 | 0,03 (18/20) |
| **SJD** | HOSE | File 5 | 807 | 138 | 139 | 5,8 | **5,8** | 5,7 | 130 · 144 · 156 | 0,76 | 195 | 1,3 | 1,05 (20/20) |
| **GMX** | HNX | Loại B1 | 147 | 25 | 25 | 5,9 | **5,9** | 7,0 | 24 · 17 · 18 | 1,30 | 13 | 0,6 | 0,00 (9/20) |
| **VLB** | UPCOM | Chưa lọc | 2.249 | 667 | 377 | 3,4 | **6,0** | 8,7 | 125 · 227 · 290 | 1,90 | 813 | 1,1 | 2,10 (20/20) |
| **TDW** | HOSE | File 5 | 378 | 71 | 63 | 5,3 | **6,0** | 7,3 | 49 · 47 · 54 | 1,42 | -76 | 2,7 | 0,02 (8/20) |
| **CLC** | HOSE | File 5 | 1.413 | 236 | 236 | 6,0 | **6,0** | 8,5 | 144 · 152 · 180 | 1,39 | -260 | 0,3 | 0,10 (13/20) |

## 6. Bước tiếp theo đề xuất

1. **Chạy phễu lọc sớm cho 16 mã chưa lọc trong nhóm B**, ưu tiên các mã có thanh khoản: QTP, TV1, VGG, PPH, VCP, VGT, SAS, TOS, TCW, SWC.
2. **Đọc thuyết minh BCTC** của các mã có cờ "lãi gộp đột biến" (HII, EID, QTP, POS, UDJ, PJT) để tách phần lãi một lần mà công thức chưa loại được.
3. ✅ **Bản lọc theo số liệu năm** cho 604 mã thiếu BCTC quý: [core-pe-cheap-annual-2026-12-11.md](core-pe-cheap-annual-2026-12-11.md).
4. **Rà lại hồ sơ phễu lọc đã lỗi thời** (phát hiện khi xem danh sách P/E thấp):
   - **BNA (File 5):** cổ phiếu bị kiểm soát và cảnh báo, chỉ giao dịch thứ Sáu; nộp trễ BCTC 2025; CFO âm 4/5 năm. VCSH thực tế 577 tỷ, không phải 330 tỷ như hồ sơ ghi.
   - **VVS (Loại B4):** ROE 2025 khoảng 64%, lý do loại không còn đúng.
5. **File CSV kèm theo:** [core-pe-cheap-2026-12-11.csv](core-pe-cheap-2026-12-11.csv) có đủ 98 mã, lãi cốt lõi từng quý và từng năm.

**Nguồn tham khảo định tính:**
- RAL: [VnEconomy — RAL báo lãi 2025 giảm 39%](https://vneconomy.vn/ral-bao-lai-2025-giam-39-sau-kiem-toan.htm), [Báo Pháp Luật — ĐHĐCĐ RAL 2026, dự án Hòa Lạc lùi đến 2028](https://doanhnhan.baophapluat.vn/dhdcd-bong-den-phich-nuoc-rang-dong-ral-2026-du-an-hoa-lac-lui-tien-do-den-2028-muon-bien-co-so-ha-dinh-thanh-trung-tam-doi-moi-sang-tao.html)
- ALC: [24hMoney — Âu Lạc tăng cước 30% vì căng thẳng Trung Đông](https://24hmoney.vn/news/hang-tau-au-lac-tang-gia-cuoc-30-vi-cang-thang-trung-dong-c1a2785617.html)
- NCT: [24hMoney — Lãi ròng NCT giảm 14% trong quý 3](https://24hmoney.vn/news/lai-rong-nct-giam-14-trong-quy-3-du-doanh-thu-tang-manh-c2a2848352.html), [DNSE — ĐHĐCĐ NCT: sân bay Gia Bình, cổ tức 100%](https://www.dnse.com.vn/senses/tin-tuc/dhdcd-nct-nghien-cuu-co-hoi-tai-san-bay-gia-binh-du-kien-nang-co-tuc-nam-2026-len-100-35240376)
- HVT: [StockBiz — HVT thay Chủ tịch và Tổng giám đốc](https://stockbiz.vn/tin-tuc/hvt-mot-doanh-nghiep-hoa-chat-dong-loat-thay-chu-tich-va-tong-giam-doc/40557890)
- Bẫy P/E: [VietnamFinance — XPH lãi nhờ cổ tức Xavinco](https://vietnamfinance.vn/xa-phong-ha-noi-bat-ngo-lai-ky-luc-nho-co-tuc-tu-cong-ty-con-vingroup-d148270.html), [24hMoney — SMC thoát lỗ nhờ đâu](https://24hmoney.vn/news/thep-smc-thoat-lo-nho-dau-c1a2733635.html), [Vietstock — BNA bị đưa vào diện kiểm soát](https://vietstock.vn/2026/05/bna-bi-dua-vao-dien-kiem-soat-830-1442879.htm)
