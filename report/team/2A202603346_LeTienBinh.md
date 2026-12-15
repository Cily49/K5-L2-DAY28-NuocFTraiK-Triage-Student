# Báo cáo cá nhân · Day 28

- **Họ và tên** Lê Tiến Bình
- **MSSV** 2A202603346
- **Nhóm và vai trò** `NUOCFTRAIK` · P1 Trưởng đánh giá

## Việc đã thực hiện

- T2. Tái lập recall, precision, IDSW và Frag của v1/v2 trên năm sequence. Kiểm độ nhạy với ngưỡng BEV IoU và quy tắc đếm IDSW ở hai frame liền kề. [Tái lập số liệu](../../ket-qua/metrics_repro.md)
- T3. Tổng hợp các lát theo class, khoảng cách, số điểm LiDAR, vị trí theo thời gian và khoảng đứt dữ liệu. Chuẩn bị script phân tích dùng chung cho T4–T5 theo phân công của nhóm. [Cắt lát](../../ket-qua/slices.md)

## Kiểm chứng và điều đã học

Ở IoU 0,3, lấy chênh lệch giữa 5.683 và 5.438 lượt khớp trên cùng 6.816 hộp cho mức giảm recall 3,6 điểm phần trăm. Class 5 chiếm 210/245 lượt mất khớp. Khi loại riêng class 5, recall còn 5.242/6.294 ở v1 và 5.207/6.294 ở v2, chênh khoảng 0,6 điểm. Kết quả cho thấy cần xem tử số và mẫu số theo class trước khi chọn hạng mục điều tra mô hình.
