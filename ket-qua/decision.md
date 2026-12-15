# Quyết định — Nhóm NuocFTraiK

Release = đủ tốt để dùng tiếp; Hold = chưa đủ bằng chứng, nêu phép đo cần làm; Rework = lỗi đã xác nhận, nêu phần phải làm lại và ai làm.

| Đối tượng (bản mô hình / sequence) | Quyết định | Lý do (kèm số liệu) | Điều kiện / việc cần làm |
| --- | --- | --- | --- |
| Mô hình v2 | **Rework** | Recall 83,4% → 79,8% (5683 → 5438 trên 6816 hộp). Trên cùng bộ nhãn, 245 hộp v1 khớp mà v2 bỏ sót, 0 hộp ngược lại. Class 5: 84,5% → 44,3% (441 → 231 trên 522). Recall có trọng số: 83,6% → 77,1%. IDSW 49 → 94. Episode `size` class 3: 0 → 30 | Đội mô hình sửa: (1) bỏ sót class 5; (2) liên kết ID khi hai vật chạy sát nhau; (3) hồi quy chiều dài xe class 3. Chỉ phát hành khi, trên bộ nhãn đã sửa, recall class 5 ≥ v1 − 2 điểm, IDSW ≤ v1, và số episode size class 3 ≤ 5 |
| Mô hình v1 | Release (giữ làm bản so sánh và bản đang dùng) | Recall 83,4%, precision 96,8%, IDSW 49. Mẫu triage lấy từ v2 nên chỉ cung cấp đối chiếu v1 trên các ca đã chọn | Giữ v1 trong phạm vi hiện tại cho tới khi v2 đạt các điều kiện trên |
| Bộ nhãn sequence_03, frame 22–30 | **Rework** | Nhãn lệch 1 frame sau khoảng đứt ở frame 21: hộp nhãn tại f khớp dự đoán tại f+1 (31/35 ở f22), recall 7,6% (9/118) ở cả hai bản | Đội dữ liệu đồng bộ lại nhãn theo timestamp. Thêm bước kiểm lệch frame sau mỗi khoảng đứt vào quy trình xuất |
| Bộ nhãn sequence_01–05 (các lỗi khác) | **Rework** (đã sửa một phần) | 30 thao tác trong `fixes.csv` (3+1 class, 8 nhãn thừa, 6 kích thước phình, 1 track bị tách, 2 cặp tráo ID, 1 track lật hướng). Còn thiếu hộp ở seq05 L1141 (f7–11) và seq01 L1273 (f18–23), lật hướng ở 4 track (19 frame) | Đội nhãn bổ sung hộp còn thiếu và sửa hướng. Coach xác nhận mức cải thiện sau khi chấm `fixes.csv` |
| Thẻ báo cáo của đội mô hình | **Hold** | 4 cửa sổ mất cung góc LiDAR (mẫu số 1565 hộp, recall 62,6% / 60,4%) và đoạn nghi lệch frame ở seq03 có recall thấp ở cả hai bản | Báo recall chung và theo class, đồng thời tách các cửa sổ LiDAR, đoạn nghi lệch frame và vùng còn lại (v1 91,5% (4695/5133), v2 87,3% (4483/5133)). Đội dữ liệu xác minh timestamp trước khi cập nhật thẻ |

## Căn cứ 30 thao tác sửa nhãn

30 thao tác trong `ket-qua/fixes.csv`. Mọi thao tác dựa trên điểm LiDAR, chuyển động của chính track nhãn hoặc sự nhất quán bên trong track. Không thao tác nào dùng giá trị số của dự đoán. Dự đoán v1 và v2 chỉ dùng như một nguồn xác nhận độc lập: khi **cả hai** bản cùng mâu thuẫn với nhãn ở cùng một chỗ.

| Dòng | Thao tác | Căn cứ |
| --- | --- | --- |
| 1–3 | `set_class` → 1 cho seq01 L1116, seq01 L1196, seq05 L1199 | Kích thước trung vị 4,19 × 1,80 × 1,46 / 4,44 × 1,69 × 1,58 / 4,42 × 1,72 × 1,40 m là cỡ class 1 (trung vị class 1: 4,43 × 1,80 × 1,55; class 2 ở seq01: 4,67 × 2,06 × 2,15) |
| 4 | `set_class` → 3 cho seq01 L1101 | 6/7 frame ghi class 3. Riêng f6 ghi class 2 và tâm hộp nhảy 1,89 m |
| 5–12 | `delete_label` 8 track nhãn thừa (seq01 L1174, L1414; seq04 L1201, L1347, L1365; seq05 L1215, L1223, L1582), mỗi track 5 frame | Hộp có 0 điểm LiDAR ở 5/5 frame (12–43 m). l, w, h không đổi tới 0,01 m và yaw cố định. Không có dự đoán nào trong vòng 6,8 m. Nằm ngoài các cửa sổ mất cung góc và vùng lệch frame |
| 13–18 | `set_size` cho 6 track class 1 bị phình (seq01 L1111, L1294; seq04 L1348, L1351; seq05 L1305, L1420) | Sau frame đầu, l, w, h cùng tăng khoảng 1,35 lần (ví dụ 4,50 × 1,80 × 1,67 → 6,36 × 2,35 × 1,91). Đám điểm LiDAR ở các frame dày điểm rộng 1,4–1,7 m, nhỏ hơn bề rộng nhãn đã phình (2,2–2,6 m). Đặt lại theo frame chưa phình của chính track |
| 19 | `merge` seq01 L1225 + L1233 | Một vật bị cắt làm hai ID. Vị trí cuối L1225 ngoại suy sang f20 lệch 0,34 m so với đầu L1233. Cùng class, kích thước gần bằng nhau |
| 20–23 | Tráo lại ID seq01 L1324/L1329 từ f38 (2 lần `split` rồi 2 lần `merge` chéo; ID mới 30020, 30021) | Hai vật class 4 chạy song song. L1324 nhảy 7,57 m ở f38 (bình thường 3,5–3,9 m) sang quỹ đạo của vật kia |
| 24–27 | Tráo lại ID seq05 L1423/L1427 từ f33 (ID mới 30024, 30025) | Ở f33, L1423 dịch ngang từ x ≈ −8,3 sang −4,5 và L1427 ngược lại. Hai làn xe cách nhau khoảng 4 m |
| 28–30 | `set_yaw` seq05 L1426 tại f32–34 (+π) | Yaw nhãn ≈ 90° trong khi hướng chuyển động của chính track là 269–272° và 3 frame trước ghi 270° |

Lỗi nhãn đã thấy nhưng **không sửa được** bằng bộ thao tác, nên ghi thành khuyến nghị:

- Thiếu hộp trên vật có thật:
  - seq05 L1141 thiếu f7–11, xe cách 7 m, 1643–5043 điểm.
  - seq01 L1273 bắt đầu muộn 6 frame (f18–23).
- Nhãn seq03 f22–30 lệch 1 frame sau khoảng đứt ở frame 21: hộp nhãn tại f khớp dữ liệu tại f+1.
- Hướng lật thêm ở 4 track (seq01 L1121, L1244; seq04 L1378; seq05 L1424; tổng 19 frame). Không đủ thao tác để sửa.

Điểm khôi phục chất lượng nhãn đang chờ kết quả tổng hợp từ coach.
