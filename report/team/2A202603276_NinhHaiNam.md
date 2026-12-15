# Báo cáo cá nhân · Day 28

- **Họ và tên** Ninh Hải Nam
- **MSSV** 2A202603276
- **Nhóm và vai trò** `NUOCFTRAIK` · P3 Trưởng sửa nhãn kiêm Điều phối

## Việc đã thực hiện

- T5. Giữ bảng 30 thao tác sửa nhãn và đối chiếu căn cứ theo điểm LiDAR, kích thước ổn định trong track và quỹ đạo. Theo dõi mốc nộp bản sửa nhãn. [Bảng sửa nhãn](../../ket-qua/fixes.csv) · [Căn cứ](../../ket-qua/decision.md#căn-cứ-30-thao-tác-sửa-nhãn)
- Kiểm các bước tách rồi gộp ID theo thứ tự dòng. Hai cặp tráo ID cần tổng cộng 8 thao tác để khôi phục hai quỹ đạo liên tục.

## Kiểm chứng và điều đã học

Tám thao tác `delete_label` nhắm vào tám track có 0 điểm LiDAR trong 5/5 frame, ngoài các cửa sổ mất cung và đoạn lệch frame đã khoanh vùng. Kiểm các điều kiện này cùng nhau giúp giảm nguy cơ xóa nhầm hộp của vật nằm trong vùng cảm biến bị suy hao. Điểm khôi phục chất lượng nhãn cần kết quả tổng hợp từ coach.
