# Báo cáo cá nhân · Day 28

- **MSSV** 2A202603346
- **Họ và tên** Lê Tiến Bình
- **Mã nhóm và vai trò** `NUOCFTRAIK` · P1 Trưởng đánh giá

## Việc đã thực hiện

Coach cho phép dùng AI, và tôi làm phần việc của mình cùng trợ lý AI Claude Code chạy trên máy. Tôi giao việc, chọn mã nhóm và phân vai, duyệt kết quả, rồi commit và tạo tag. Trợ lý viết và chạy các script phân tích trên gói dữ liệu, rồi soạn nháp các tệp kết quả.

- **T2.** Chạy `evalkit` cho v1 và v2 trên 5 sequence, tái lập đúng cả 12 ô số công bố. Thử đổi ngưỡng BEV IoU (0,1 / 0,5 / 0,7) và cách đếm IDSW theo frame liền kề. [metrics_repro.md](../../ket-qua/metrics_repro.md)
- **T3.** Cắt lát theo khoảng cách, class, số điểm LiDAR, khoảng đứt dữ liệu và vị trí trong sequence. So từng hộp nhãn giữa v1 và v2. Xác định hai vùng làm hạ cả hai bản: seq03 f22–30 bị lệch frame sau khoảng đứt (PRC), và 4 cửa sổ mất một cung góc LiDAR (SNS). [slices.md](../../ket-qua/slices.md)
- **Script dùng chung cho T4–T5.** Các script đo dịch chuyển track sau khi bù ego, số điểm trong hộp, lệch frame và cung góc mất điểm. Chúng là căn cứ cho [triage.json](../../ket-qua/triage.json) và [fixes.csv](../../ket-qua/fixes.csv).
- **Nộp bài.** Commit hồ sơ, tạo và push tag `fixes-d28` ở commit `2a58084`.

## Kiểm chứng và điều đã học

**Kết quả đã kiểm.** Theo số gộp, recall giảm từ 83,4% (5683/6816) xuống 79,8% (5438/6816). Khi so từng hộp nhãn: 245 hộp v1 khớp mà v2 bỏ sót, và 0 hộp theo chiều ngược lại. Con số 245 bằng đúng chênh lệch TP. Trong 245 hộp đó, 210 là class 5, và 243 có từ 8 điểm LiDAR trở lên. Vì hai bản dùng chung bộ nhãn, phần chênh lệch này không thể do lỗi nhãn.

**Cách kiểm.** Tôi đối chiếu từng ô số với `model_report.json`, rồi xác nhận lại 245 = 5683 − 5438.

**Điều đã học.** Một con số gộp có thể đúng mà vẫn gây hiểu sai nguyên nhân. Lỗi nhãn có thật trong dữ liệu (nhãn thừa, sai class, tráo ID), nhưng hạ v1 và v2 như nhau. Chỉ phép so cùng hộp, cùng frame mới tách được phần do mô hình gây ra.

Điều tôi chưa chắc: 3 episode ở cụm hộp chồng nhau tại seq01 (2,9; −34) đang gán mã tạm MDL. Phép đo tiếp theo là đếm số cụm điểm riêng biệt trong vùng đó.
