# Quyết định — Nhóm NuocFTraiK

Release = đủ tốt để dùng tiếp; Hold = chưa đủ bằng chứng, nêu phép đo cần làm; Rework = lỗi đã xác nhận, nêu phần phải làm lại và ai làm.

| Đối tượng (bản mô hình / sequence) | Quyết định | Lý do (kèm số liệu) | Điều kiện / việc cần làm |
| --- | --- | --- | --- |
| Mô hình v2 | **Rework** | Recall 83,4% → 79,8% (5683 → 5438 trên 6816 hộp). Trên cùng bộ nhãn, 245 hộp v1 khớp mà v2 bỏ sót, 0 hộp ngược lại. Class 5: 84,5% → 44,3% (441 → 231 trên 522). Recall có trọng số: 83,6% → 77,1%. IDSW 49 → 94. Episode `size` class 3: 0 → 30 | Đội mô hình sửa: (1) bỏ sót class 5; (2) liên kết ID khi hai vật chạy sát nhau; (3) hồi quy chiều dài xe class 3. Chỉ phát hành khi, trên bộ nhãn đã sửa, recall class 5 ≥ v1 − 2 điểm, IDSW ≤ v1, và số episode size class 3 ≤ 5 |
| Mô hình v1 | Release (giữ làm bản đang dùng) | Recall 83,4%, precision 96,8%, IDSW 49. Không thấy lỗi hệ thống nào riêng của v1 trong mẫu | Giữ v1 cho tới khi v2 đạt điều kiện trên |
| Bộ nhãn sequence_03, frame 22–30 | **Rework** | Nhãn lệch 1 frame sau khoảng đứt ở frame 21: hộp nhãn tại f khớp dự đoán tại f+1 (31/35 ở f22), recall 7,6% (9/118) ở cả hai bản | Đội dữ liệu đồng bộ lại nhãn theo timestamp. Thêm bước kiểm lệch frame sau mỗi khoảng đứt vào quy trình xuất |
| Bộ nhãn sequence_01–05 (các lỗi khác) | **Rework** (đã sửa một phần) | 30 thao tác trong `fixes.csv` (3+1 class, 8 nhãn thừa, 6 kích thước phình, 1 track bị tách, 2 cặp tráo ID, 1 track lật hướng). Còn thiếu hộp ở seq05 L1141 (f7–11) và seq01 L1273 (f18–23), lật hướng ở 4 track (19 frame) | Đội nhãn bổ sung hộp còn thiếu và sửa hướng. Coach xác nhận mức cải thiện sau khi chấm `fixes.csv` |
| Thẻ báo cáo của đội mô hình | **Hold** | 4 cửa sổ mất cung góc LiDAR (mẫu số 1565 hộp, recall 62,6% / 60,4%) và đoạn lệch frame ở seq03 kéo recall của **cả hai** bản xuống | Báo recall riêng cho vùng dữ liệu sạch (v1 91,5% (4695/5133), v2 87,3% (4483/5133)) và theo class. Không gộp một con số duy nhất |
