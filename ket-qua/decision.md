# Quyết định tạm thời · NuocFTraiK

| Đối tượng | Quyết định | Căn cứ | Điều kiện xem xét lại |
| --- | --- | --- | --- |
| Mô hình v2 | **Hold** | Recall giảm 245/6816 hộp nhãn (3,59 điểm phần trăm). IDSW tăng 45 lượt. Class 5 chiếm 210/245 lượt bỏ sót mới. | Hoàn thành rà mẫu 40/40, phản biện chéo và kiểm lớp 5 theo cùng hộp và frame. Chạy lại recall, precision và IDSW trên cùng năm sequence sau khi thống nhất cách xử lý từng nguyên nhân có bằng chứng. So với các ngưỡng chấp nhận do đội mô hình và coach thống nhất. |
| Bộ nhãn, ưu tiên sequence_03 | **Hold đề xuất sửa** | Cửa sổ ba frame có 17 lượt bỏ sót mới gần khoảng đứt và đỉnh 12 track v2 bỏ sót cùng frame. Số này xác định vị trí ưu tiên kiểm tra. | Kiểm đồng bộ timestamp và nhãn qua các frame lân cận trước khi quyết định sửa. Chỉ đưa thao tác vào `fixes.csv` sau khi kiểm bằng chứng LiDAR và xác thực thứ tự thao tác. |

Ưu tiên xử lý class 5 trước, rồi kiểm các cụm gần khoảng đứt có nhiều track cùng lỗi. Khi tổng hợp mẫu 40, báo số đếm trên số mục đã rà và giải thích quy tắc lấy mẫu trước khi suy rộng.
