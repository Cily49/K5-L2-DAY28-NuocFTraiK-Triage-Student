# Cắt lát — Nhóm NuocFTraiK

Mỗi ô recall ghi tỉ lệ và tử số / mẫu số. Lát có mẫu số dưới 30 được ghi là ít mẫu. Cả v1 và v2 dùng cùng tập hộp nhãn và cùng điều kiện lọc. Một hộp được tính vào tử số khi `lab_match >= 0` (BEV IoU ≥ 0,3, khớp tham lam). Khoảng cách là khoảng cách BEV từ tâm hộp nhãn tới xe thu. Số điểm lấy theo `n_points` của dòng `src=label` trong `support.csv`, ghép theo frame và ID nhãn.

## Các lát chính

| Lát | Định nghĩa | Recall v1 (a/b) | Recall v2 (a/b) | Nhận xét |
| --- | --- | --- | --- | --- |
| Khoảng cách 0–10 m | `hypot(x, y) < 10` | 92,3% (492/533) | 91,2% (486/533) | Gần như không đổi (−1,1 điểm) |
| Khoảng cách 10–20 m | 10 ≤ d < 20 | 89,2% (1044/1171) | 80,8% (946/1171) | Giảm mạnh nhất theo khoảng cách (−8,4 điểm, mất 98 hộp) |
| Khoảng cách 20–30 m | 20 ≤ d < 30 | 84,8% (1077/1270) | 79,1% (1004/1270) | −5,7 điểm |
| Khoảng cách 30–40 m | 30 ≤ d < 40 | 83,2% (1157/1390) | 78,9% (1097/1390) | −4,3 điểm |
| Khoảng cách 40–50 m | 40 ≤ d < 50 | 83,1% (828/996) | 82,5% (822/996) | Gần như không đổi |
| Khoảng cách ≥ 50 m | d ≥ 50 | 74,5% (1085/1456) | 74,4% (1083/1456) | Thấp ở cả hai bản, không đổi |
| Class 1 | `cls == 1` | 82,8% (3808/4597) | 82,4% (3787/4597) | −0,5 điểm |
| Class 2 | `cls == 2` | 91,0% (202/222) | 91,0% (202/222) | Không đổi |
| Class 3 | `cls == 3` (xe dài 10–12 m) | 80,6% (125/155) | 80,6% (125/155) | Recall không đổi, nhưng v2 đoán chiều dài ngắn đi (xem T4) |
| Class 4 | `cls == 4` | 83,9% (1107/1320) | 82,8% (1093/1320) | −1,1 điểm |
| **Class 5** | `cls == 5` (hộp khoảng 0,8 × 0,8 × 1,7 m) | **84,5% (441/522)** | **44,3% (231/522)** | **−40,2 điểm, mất 210 hộp** |
| < 8 điểm LiDAR trong hộp | `n_points < 8` | 8,2% (73/888) | 8,0% (71/888) | Thấp ở cả hai bản. Không phải lỗi riêng của v2 |
| 8–29 điểm | 8 ≤ n < 30 | 92,8% (1637/1764) | 89,3% (1576/1764) | −3,5 điểm |
| 30–99 điểm | 30 ≤ n < 100 | 93,2% (1615/1732) | 86,1% (1492/1732) | −7,1 điểm: v2 bỏ sót cả hộp có nhiều điểm |
| ≥ 100 điểm | n ≥ 100 | 97,0% (2358/2432) | 94,5% (2299/2432) | −2,4 điểm |
| Gần khoảng đứt dữ liệu | trong vòng 1 frame quanh một khoảng đứt (`ego.T[k] = null`, k > 0) | 89,9% (968/1077) | 85,7% (923/1077) | −4,2 điểm, gần mức chung (−3,6). Lát gộp chưa cho thấy mức suy giảm tập trung mạnh quanh khoảng đứt |
| Xa khoảng đứt | cách khoảng đứt > 2 frame | 81,8% (4350/5321) | 78,3% (4164/5321) | −3,5 điểm |

## Lát nhóm tự chọn

| Lát | Định nghĩa | Recall v1 (a/b) | Recall v2 (a/b) | Nhận xét |
| --- | --- | --- | --- | --- |
| Bỏ class 5 | `cls != 5` | 83,3% (5242/6294) | 82,7% (5207/6294) | Bỏ class 5 thì chênh lệch chỉ còn −0,6 điểm |
| Class 5, gần (< 20 m) | `cls == 5` và d < 20 | 91,7% (121/132) | 26,5% (35/132) | −65,2 điểm |
| Class 5, ≥ 30 điểm | `cls == 5` và n ≥ 30 | 95,9% (213/222) | 25,7% (57/222) | −70,3 điểm: vật đủ điểm mà v2 vẫn bỏ sót |
| Class 5, 0–10 m | `cls == 5` và d < 10 | 92,9% (13/14) | 92,9% (13/14) | Ít mẫu |
| Class 5 theo sequence | seq01 / 02 / 03 / 04 / 05 | 87,4% (132/151) · 88,9% (96/108) · 74,5% (70/94) · 80,8% (59/73) · 87,5% (84/96) | 39,1% (59/151) · 41,7% (45/108) · 36,2% (34/94) · 38,4% (28/73) · 67,7% (65/96) | Giảm ở cả 5 sequence, không phải lỗi của riêng một sequence |
| seq03 frame 22–30 | ngay sau khoảng đứt ở frame 21 | 7,6% (9/118) | 7,6% (9/118) | Gần như toàn bộ hộp nhãn bị bỏ sót ở cả hai bản. Xem phân tích thời gian |
| 4 cửa sổ mất cung góc | seq01 f40–54, seq03 f38–50, seq04 f10–24, seq05 f38–52 | 62,6% (979/1565) | 60,4% (946/1565) | Thấp ở cả hai bản |
| Ngoài hai vùng trên | phần còn lại | 91,5% (4695/5133) | 87,3% (4483/5133) | −4,1 điểm, chiếm 212/245 lượt mất khớp. Lát này loại hai vùng đã phát hiện bất thường |

## So cùng hộp nhãn giữa hai bản

- 245 hộp nhãn được v1 khớp nhưng v2 bỏ sót, và 0 hộp được v2 khớp mà v1 bỏ sót. Con số 245 bằng đúng chênh lệch TP (5683 − 5438).
- Theo class, 245 hộp này gồm: class 5 có 210 hộp (85,7%), class 1 có 21, class 4 có 14.
- Theo số điểm, 243/245 hộp có ≥ 8 điểm LiDAR, 1 hộp có 1–7 điểm, 1 hộp có 0 điểm. Mất khớp hiếm khi đi cùng số điểm cực thấp theo ngưỡng này. Cần kiểm phân bố điểm, độ che khuất và chất lượng nhãn để tách ảnh hưởng cảm biến, nhãn và mô hình.

## Lát nào suy giảm nhiều nhất từ v1 sang v2?

Class 5 giảm 40,2 điểm (441/522 → 231/522) và chiếm 210/245 hộp bị mất. Lát này làm thay đổi kết luận: bỏ class 5 thì v2 gần như ngang v1 (−0,6 điểm). Các lát khoảng cách 10–40 m và 30–99 điểm cũng giảm, chủ yếu vì class 5 tập trung ở đó. Trong lát gần nhất (0–10 m), class 5 chỉ có 14 hộp, quá ít mẫu nên không kết luận được. IDSW tăng 45 lần, chủ yếu ở class 1 (39 → 66), class 4 (2 → 11) và class 5 (0 → 7).

## Lát nào có recall thấp ở cả hai bản (khả năng không phải do mô hình)?

- **< 8 điểm LiDAR:** 8,2% và 8,0%, mẫu số 888. Vật quá thưa điểm, nghiêng về cảm biến hoặc giới hạn tầm nhìn.
- **≥ 50 m:** 74,5% và 74,4%. Do khoảng cách, không đổi giữa hai bản.
- **seq03 frame 22–30, ngay sau khoảng đứt ở frame 21:** 7,6% ở cả hai bản. Hộp nhãn tại frame f khớp với dự đoán v1 tại frame f+1 (31/35 hộp ở f22, 20/24 hộp ở f23, 16/16 hộp ở f24, 11/11 hộp ở f30), nhưng chỉ khớp 0–2 hộp với dự đoán cùng frame. Nhãn bị lệch một frame so với dữ liệu sau khoảng đứt. Đây là lỗi quy trình (PRC), không phải lỗi mô hình.
- **4 cửa sổ mất cung góc** (seq01 f40–54, seq03 f38–50, seq04 f10–24, seq05 f38–52): trong khoảng 5–50 m có một cung góc 90–120° liên tục không có điểm nào (seq04: 15–105°; seq05 và seq01: 60–165°; seq03: 195–285°). Các hộp nhãn 0 điểm trong các frame này đều có phương vị nằm trong cung đó, và cả v1 lẫn v2 đều bỏ sót. Đây là dấu hiệu cảm biến (SNS).

## Phân tích theo thời gian

| Vị trí trong sequence | Recall v1 (a/b) | Recall v2 (a/b) | Chênh lệch |
| --- | --- | --- | --- |
| Frame 0–19 | 88,0% (2427/2758) | 83,8% (2310/2758) | −4,2 điểm |
| Frame 20–39 | 83,2% (1808/2174) | 79,2% (1722/2174) | −4,0 điểm |
| Frame 40–59 | 76,9% (1448/1884) | 74,6% (1406/1884) | −2,2 điểm |

- Recall giảm dần về cuối sequence ở **cả hai bản**. Các cửa sổ mất cung góc ở seq01, 03 và 05 tập trung trong frame 38–54 và là một yếu tố có thể giải thích xu hướng này. Để định lượng, tính lại recall ba đoạn thời gian sau khi loại các cửa sổ đã khoanh vùng.
- Có ba loại cụm “nhiều track cùng lỗi trong cùng frame”, mỗi loại khác hình dạng:
  1. **seq03 f22–30** (sau khoảng đứt ở frame 21): 33 hộp bị bỏ sót ở f22, giảm dần còn 4–10 hộp mỗi frame. v1 và v2 giống hệt nhau. Nhãn khớp dự đoán ở frame f+1. Mã PRC.
  2. **Cửa sổ mất cung góc**: seq04 f10–24 có 8–31 hộp bị bỏ sót mỗi frame, seq05 f42–46 có 10–22, seq03 f43–50 có 10–15, seq01 f40–54 có 7–16. v1 gần bằng v2. Mã SNS.
  3. **Suy giảm riêng của v2**: rải đều theo thời gian, chỉ v2 bỏ sót. Ví dụ seq01 f2: v1 bỏ sót 2 hộp, v2 bỏ sót 10. seq02 f9–11: v1 bỏ sót 3/4/2, v2 bỏ sót 8/10/7. Chủ yếu là class 5. Mã MDL.
- Khoảng đứt dữ liệu (seq02–05) chỉ gây cụm lỗi ở seq03 frame 21. Các khoảng đứt khác (seq02 f28/49/52, seq04 f4/7, seq05 f3/20/26/29/36) không tạo cụm. Lát “gần khoảng đứt” giảm 4,2 điểm, tương đương mức chung.
