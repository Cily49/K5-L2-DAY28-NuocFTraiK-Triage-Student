# Báo cáo cá nhân · Day 28

- **Họ và tên:** Ninh Hải Nam
- **MSSV:** 2A202603276
- **Nhóm và vai trò:** `NUOCFTRAIK` · P3 Trưởng sửa nhãn kiêm Điều phối

## Việc đã thực hiện

- **T5 – Sửa nhãn:** Giữ bảng 30 thao tác sửa nhãn và đối chiếu căn cứ theo điểm LiDAR, kích thước ổn định trong track và quỹ đạo. [Bảng sửa nhãn](../../ket-qua/fixes.csv) · [Căn cứ](../../ket-qua/decision.md#căn-cứ-30-thao-tác-sửa-nhãn)
- Kiểm thứ tự các thao tác tách rồi gộp ID. Hai cặp tráo ID cần tổng cộng 8 thao tác để khôi phục hai quỹ đạo liên tục.
- **Điều phối:** Theo dõi mốc nộp bản sửa nhãn và các mốc hoàn tất hồ sơ theo phân công P3 kiêm Điều phối của nhóm 4 người.

## Kiểm chứng và điều đã học

`fixes.csv` có 30 thao tác. Tám thao tác `delete_label` nhắm vào tám track không có điểm LiDAR trong 5/5 frame, ngoài các cửa sổ mất cung và đoạn lệch frame đã khoanh vùng. Kiểm các điều kiện này cùng nhau giúp giảm nguy cơ xóa nhầm hộp của vật trong vùng cảm biến suy hao. Điểm khôi phục chất lượng nhãn đang chờ kết quả tổng hợp từ coach. Tôi học được rằng cần kiểm cả bằng chứng hình học và điều kiện cảm biến trước khi xóa nhãn; khi chưa có kết quả chấm cuối, không nên tự kết luận mức cải thiện.
