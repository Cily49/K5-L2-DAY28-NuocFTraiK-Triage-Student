# Cắt lát · NuocFTraiK

Recall là số hộp nhãn được khớp chia số hộp nhãn trong lát. Hai bản dùng cùng tập hộp nhãn và ngưỡng BEV IoU ≥ 0,3. Khoảng cách tính từ tâm hộp nhãn tới gốc LiDAR. Số điểm lấy từ `support.csv` với nguồn `label`, ghép theo frame và ID. Frame có phép biến đổi ego rỗng sau frame 0 đánh dấu khoảng đứt. Lát gần khoảng đứt gồm các frame cách mốc này tối đa hai frame.

| Tiêu chí | Lát | Recall v1 | Recall v2 | v2 trừ v1 (điểm %) |
| --- | --- | ---: | ---: | ---: |
| Khoảng cách | 0 đến dưới 10 m | 92,31% (492/533) | 91,18% (486/533) | −1,13 |
| Khoảng cách | 10 đến dưới 20 m | 89,15% (1044/1171) | 80,79% (946/1171) | −8,37 |
| Khoảng cách | 20 đến dưới 30 m | 84,80% (1077/1270) | 79,06% (1004/1270) | −5,75 |
| Khoảng cách | Từ 30 m | 79,91% (3070/3842) | 78,14% (3002/3842) | −1,77 |
| Class | Class 1 | 82,84% (3808/4597) | 82,38% (3787/4597) | −0,46 |
| Class | Class 2 | 90,99% (202/222) | 90,99% (202/222) | +0,00 |
| Class | Class 3 | 80,65% (125/155) | 80,65% (125/155) | +0,00 |
| Class | Class 4 | 83,86% (1107/1320) | 82,80% (1093/1320) | −1,06 |
| Class | Class 5 | 84,48% (441/522) | 44,25% (231/522) | −40,23 |
| Điểm LiDAR | Dưới 8 điểm | 8,22% (73/888) | 8,00% (71/888) | −0,23 |
| Điểm LiDAR | 8 đến 19 điểm | 93,78% (1010/1077) | 91,46% (985/1077) | −2,32 |
| Điểm LiDAR | Từ 20 điểm | 94,83% (4600/4851) | 90,33% (4382/4851) | −4,49 |
| Điểm LiDAR | Thiếu số đo | 0/0 | 0/0 | — |
| Vị trí | Frame 0–19 | 88,00% (2427/2758) | 83,76% (2310/2758) | −4,24 |
| Vị trí | Frame 20–39 | 83,16% (1808/2174) | 79,21% (1722/2174) | −3,96 |
| Vị trí | Frame 40–59 | 76,86% (1448/1884) | 74,63% (1406/1884) | −2,23 |
| Khoảng đứt | Trong ±2 frame | 88,46% (1127/1274) | 84,77% (1080/1274) | −3,69 |
| Khoảng đứt | Ngoài ±2 frame | 82,21% (4556/5542) | 78,64% (4358/5542) | −3,57 |

## Phân tích theo thời gian

Với mỗi sequence, chọn cửa sổ ba frame liền có nhiều lượt bỏ sót mới nhất. Một lượt bỏ sót mới là cùng một hộp nhãn có khớp ở v1 và không khớp ở v2. Cột đỉnh đếm số track nhãn bị bỏ sót trong cùng một frame ở cửa sổ.

| Sequence | Frame | Khoảng đứt trong cả sequence | Cửa sổ chạm vùng ±2 frame | Bỏ sót v1 | Bỏ sót v2 | Bỏ sót mới | Đỉnh đồng thời v2 |
| --- | --- | ---: | --- | ---: | ---: | ---: | ---: |
| sequence_01 | 2–4 | 0 | Không | 7/97 | 19/97 | 12 | 10 |
| sequence_02 | 9–11 | 3 | Không | 9/109 | 25/109 | 16 | 10 |
| sequence_03 | 18–20 | 2 | Có | 11/146 | 28/146 | 17 | 12 |
| sequence_04 | 1–3 | 2 | Có | 9/84 | 25/84 | 16 | 11 |
| sequence_05 | 24–26 | 5 | Có | 10/135 | 18/135 | 8 | 7 |

- **Class 5 giảm mạnh nhất** trong các lát đã đo, từ 441/522 xuống 231/522, giảm 40,23 điểm phần trăm. Tính trên từng hộp và cùng frame, v2 có 245 lượt bỏ sót mới và 0 lượt khôi phục so với v1. Class 5 chiếm 210/245 lượt bỏ sót mới. Trong các dải khoảng cách, mức giảm lớn nhất thuộc dải 10 đến dưới 20 m (98/1171 hộp, tương đương 8,37 điểm phần trăm).
- **Hộp dưới 8 điểm LiDAR có recall thấp ở cả hai bản** (73/888 và 71/888). Đây là lát ưu tiên kiểm mức thưa điểm và độ che khuất. Ở lát từ 20 điểm trở lên, v2 khớp ít hơn 218/4851 hộp.
- Đoạn 0–19 có nhiều lượt bỏ sót mới nhất (117/245), với mức giảm 117/2758. Cửa sổ 18–20 của sequence_03 có 17 lượt bỏ sót mới, đỉnh 12 track v2 bỏ sót trong cùng một frame, gần một khoảng đứt. Hai cửa sổ đứng đầu của sequence_01 và sequence_02 nằm ngoài vùng ±2 frame.
- Gần khoảng đứt có 47/1274 lượt bỏ sót mới (3,69%). Ngoài vùng này có 198/5542 (3,57%). Cần đối chiếu timestamp và ghép frame ở các cụm cụ thể trước khi gán nguyên nhân quy trình.
