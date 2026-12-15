# Exit ticket — Ninh Hải Nam, nhóm NuocFTraiK

1. Để phân biệt lỗi mô hình với lỗi nhãn trong một episode `miss`, tôi sẽ so khớp trên cùng hộp nhãn và cùng frame giữa v1 và v2, đồng thời kiểm số điểm LiDAR và vị trí hộp ở frame lân cận. Nếu v1 khớp nhưng v2 bỏ sót trên vật có đủ điểm và track nhãn ổn định, bằng chứng nghiêng về lỗi v2; nếu cả hai cùng lệch theo một hướng thời gian sau khoảng đứt, cần kiểm tra lỗi đồng bộ nhãn/quy trình.

2. Episode gộp các frame lỗi liên tiếp hoặc gần nhau trên cùng track thành một sự kiện, nên tránh đếm nhiều lần cùng một nguyên nhân. Ví dụ `03-miss-L1259-22` kéo dài từ f22 đến f30 nhưng được phân tích như một episode; dấu hiệu chính là nhãn lệch một frame sau khoảng đứt ở f21, không phải chín lỗi mô hình độc lập.

3. Tôi chưa chắc chắn về episode `01-id-P20260-56`: đó có thể là lỗi nhãn trùng (LBL) hoặc lỗi ghép ID. Phép đo tiếp theo là đếm các cụm điểm LiDAR riêng biệt trong vùng 3 m quanh vị trí (2,9; −34) ở f48–56. Một cụm sẽ ủng hộ giả thuyết nhãn trùng; hai cụm sẽ ủng hộ có hai vật thật và lỗi ghép ID.
