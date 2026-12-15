# Báo cáo cá nhân · Day 28

- **Họ và tên** Chu Tuấn Ngọc
- **MSSV** 2A202603234
- **Nhóm và vai trò** `NUOCFTRAIK` · Hỗ trợ tái lập số liệu, phân tích theo lát và hợp nhất hồ sơ nhóm

## Việc đã thực hiện

- **T2.** Tôi dùng Codex hỗ trợ chạy `evalkit` trên năm sequence cho cả v1 và v2. Tôi đối chiếu recall, precision, IDSW và Frag với thẻ công bố. Sau đó tôi kiểm xem kết luận có đổi khi nâng BEV IoU từ 0,3 lên 0,5 hoặc chỉ đếm IDSW ở hai frame liền kề. [Kết quả tái lập](../../ket-qua/metrics_repro.md)
- **T3.** Tôi đối chiếu v1 và v2 trên cùng hộp nhãn và cùng frame, rồi cắt lát theo class, khoảng cách, số điểm LiDAR và vị trí trong sequence. [Kết quả cắt lát](../../ket-qua/slices.md)
- **T4–T6.** Tôi hỗ trợ tạo mẫu 40 episode theo mã nhóm và kiểm thứ tự mẫu giữa `evalkit` và giao diện. Khi hợp nhất hồ sơ, tôi kiểm đủ 40 mục triage đúng mẫu và có bằng chứng bằng số, rồi giữ bản báo cáo cập nhật của nhóm. [Mẫu 40 episode](../../ket-qua/sample40.json) · [Báo cáo nhóm](group_report.md)

## Kiểm chứng và điều đã học

Tại BEV IoU 0,3, v1 khớp 5.683/6.816 hộp nhãn (83,38%) và v2 khớp 5.438/6.816 (79,78%). Đối chiếu từng hộp cho thấy v2 bỏ sót thêm 245 lượt. Class 5 chiếm 210/245 lượt đó, với recall giảm từ 441/522 xuống 231/522. Tôi học được rằng số gộp xác nhận mức suy giảm, còn lát theo class giúp chọn phần cần kiểm tra trước. Để phân biệt lỗi mô hình và lỗi nhãn trong các lượt bỏ sót, tôi sẽ kiểm thêm độ ổn định của hộp nhãn và số điểm LiDAR ở các frame lân cận.
