# Báo cáo gửi đội mô hình · NuocFTraiK

**Quyết định Rework v2.** Trên cùng 6.816 hộp nhãn, recall giảm từ 83,4% (5.683/6.816) xuống 79,8% (5.438/6.816), tức −3,6 điểm phần trăm. Có 245 hộp chuyển từ khớp sang bỏ sót và 0 hộp chuyển theo chiều ngược lại. Class 5 chiếm 210/245 lượt mất khớp (85,7%). IDSW tăng từ 49 lên 94.

| Mức ưu tiên · Nguyên nhân | Bằng chứng | Việc cần làm |
| --- | --- | --- |
| Cao · MDL, bỏ sót class 5 | 441/522 → 231/522 (84,5% → 44,3%). Ở class 5 có ≥30 điểm LiDAR, 213/222 → 57/222. | Đội detector rà lại dữ liệu huấn luyện và ngưỡng confidence của class 5. |
| Cao · MDL, liên kết ID | IDSW 49 → 94. Đếm riêng các lần khớp liền kề vẫn tăng 27 → 51. Triage ghi nhận 12/16 episode `id` có nhãn chuyển động mượt và v1 giữ ID. | Đội tracker kiểm cơ chế ghép track khi vật chạy gần nhau. |
| Trung bình · MDL, chiều dài class 3 | 0 → 30 episode `size` class 3. Các ca trong mẫu có dự đoán v2 dài khoảng 0,6 lần nhãn. | Kiểm đầu hồi quy kích thước xe dài. |
| Cao · PRC, đồng bộ frame | Seq03 f22–30 đạt 9/118 ở cả hai bản. Riêng f22 khớp 31/35 hộp khi đối chiếu nhãn với v1 ở f23. | Đội dữ liệu xác minh timestamp và sửa lệch frame sau khoảng đứt. |
| Trung bình · SNS, mất cung LiDAR | Bốn cửa sổ có cung 90–120° mất điểm. Recall 979/1.565 → 946/1.565 ở các cửa sổ này. | Kiểm sensor và báo song song kết quả trên các cửa sổ suy hao và vùng còn lại. |
| Trung bình · LBL, sai hộp và track | 30 thao tác có căn cứ. Còn thiếu hộp (seq05 L1141 và seq01 L1273) và 19 frame lật hướng trên 4 track. | Đội nhãn rà soát các trường hợp còn lại. Coach xác nhận điểm khôi phục nhãn. |

**Giới hạn quy nguyên nhân.** Mẫu v2 có MDL 25/40 (5 mã tạm), LBL 7/40, SNS 5/40 và PRC 3/40. Thuật toán ưu tiên nhóm `id`/`cls`/`yaw`/`size`, nên mẫu có 16/40 episode `id` trong khi tập đầy đủ có 124/1.009. Tỷ lệ trên mô tả mẫu. So cùng hộp và frame định vị phần suy giảm quan sát được. Với 243/245 hộp mất khớp có ≥8 điểm, cần kiểm thêm chất lượng nhãn, độ che khuất và sai lệch thời gian trước khi chia phần suy giảm theo nguyên nhân. Hai phiên bản có thể phản ứng khác nhau với cùng một lỗi dữ liệu.

**Recall có trọng số.** Dùng trọng số class 1–5 lần lượt 1, 1, 2, 3, 3 cho cả hai bản. Class 3 có hộp xe dài. Class 4–5 có kích thước gợi ý nhóm dễ tổn thương, cần xác minh tên class. Tổng trọng số của các hộp khớp trên tổng trọng số nhãn lần lượt là 8.904/10.655 = 83,6% và 8.211/10.655 = 77,1%. Mức giảm có trọng số là 6,5 điểm, so với 3,6 điểm recall thường. IDSW báo riêng theo số sự kiện.

**Căn cứ sửa nhãn.** Các dòng 1–4 sửa class dựa trên kích thước và sự nhất quán trong track. Dòng 5–12 xóa hộp lặp 5 frame không có điểm, ngoài vùng mất cung và lệch frame. Dòng 13–18 dùng kích thước ổn định của chính track và bề rộng cụm điểm. Dòng 19–27 nối hoặc đổi lại ID theo quỹ đạo. Dòng 28–30 sửa yaw theo hướng chuyển động. Điểm khôi phục chờ coach. [Chi tiết bằng chứng](../../ket-qua/decision.md#căn-cứ-30-thao-tác-sửa-nhãn)

**Điều kiện phát hành.** Trên cùng bộ nhãn đã sửa, v2 cần đạt recall class 5 ≥ v1 − 2 điểm, IDSW ≤ v1 và số episode `size` class 3 ≤ 5. [Quyết định theo đối tượng](../../ket-qua/decision.md)

Nhóm dùng AI hỗ trợ script và bản thảo. Nhóm đã ghi nhận việc đối chiếu thẻ công bố, kiểm từng bằng chứng triage và kiểm thứ tự thao tác. Bản rà soát hiện tại kiểm lại các số tổng hợp và cấu trúc hồ sơ.
