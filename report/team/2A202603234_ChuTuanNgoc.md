# Báo cáo cá nhân · Day 28

- **Họ và tên** Chu Tuấn Ngọc
- **MSSV** 2A202603234
- **Nhóm và vai trò** `NUOCFTRAIK` · P2 Trưởng phân loại (T4), theo [phân công nhóm](../../TEAM.md)

## Việc đã thực hiện

- **T4.** Tôi đối chiếu thứ tự 40 episode do `evalkit` chọn với danh sách trong giao diện theo mã nhóm `NUOCFTRAIK`. Khi hợp nhất hồ sơ, tôi kiểm mỗi episode trong mẫu có đúng một mục trong `triage.json` và bằng chứng chứa ít nhất một con số. Kết quả chung của nhóm gồm 25 lỗi mô hình (MDL), 7 lỗi nhãn (LBL), 5 lỗi cảm biến (SNS) và 3 lỗi quy trình (PRC). [Mẫu 40 episode](../../ket-qua/sample40.json) · [Số đếm trong báo cáo nhóm](group_report.md)
- **Hỗ trợ T2–T3.** Tôi dùng Codex hỗ trợ chạy lại `evalkit` và kiểm chéo số liệu tổng hợp. Ở BEV IoU 0,3, recall v1 là 83,4% (5.683/6.816) và v2 là 79,8% (5.438/6.816), theo cách làm tròn của báo cáo nhóm. Khi so cùng hộp nhãn và cùng frame, v2 có 245 lượt bỏ sót mới, trong đó 210 lượt thuộc class 5. [Kết quả tái lập](../../ket-qua/metrics_repro.md) · [Kết quả cắt lát](../../ket-qua/slices.md)

## Kiểm chứng và điều đã học

Phép kiểm ở T4 cho thấy 40/40 mã episode trong tệp bàn giao khớp với mẫu của nhóm. Tôi học được rằng kết quả phân loại phụ thuộc vào cách lấy mẫu. Mẫu có 16/40 episode đổi ID, trong khi tập đầy đủ có 124/1.009. Vì công cụ ưu tiên các loại lỗi như đổi ID, tôi chỉ dùng tỉ lệ nguyên nhân để mô tả 40 episode đã rà. Phép so cùng hộp và frame cho thấy recall giảm tập trung ở class 5. Để gán nguyên nhân cho các lượt bỏ sót này, cần kiểm thêm chất lượng nhãn và số điểm LiDAR.
