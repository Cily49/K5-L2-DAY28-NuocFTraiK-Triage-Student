# Báo cáo gửi đội mô hình — Nhóm NuocFTraiK

Một trang. Chỉ ghi số tổng hợp, mã track và mã episode; không dán ảnh, nhãn hay số liệu từng hộp của dữ liệu VinFast.

## Kết luận ngắn (2 câu)

Nhóm tái lập đúng số công bố. Phần suy giảm recall từ v1 sang v2 (−3,6 điểm) đến từ mô hình, không đến từ nhãn: cả 245 hộp v1 bắt được mà v2 bỏ sót đều nằm trên **cùng bộ nhãn**, 210/245 là class 5 và 243/245 có ≥ 8 điểm LiDAR. Nhãn có lỗi thật (thiếu, thừa, sai class, sai kích thước, tráo ID), nhưng các lỗi này hạ điểm v1 và v2 như nhau, nên không giải thích được chênh lệch. Kết luận “nguyên nhân là nhãn” của đội mô hình không đứng được. Đề nghị Rework v2.

## Suy giảm recall và phân loại nguyên nhân

Recall gộp v1 = 83,4% (5683/6816), v2 = 79,8% (5438/6816). Chênh lệch = −3,6 điểm phần trăm. Kết quả bền với ngưỡng IoU 0,1–0,5 (chênh lệch −3,5 đến −3,6 điểm).

| Nguyên nhân | Số episode trong mẫu v2 | Số đã phân loại dùng làm mẫu số |
| --- | --- | --- |
| MDL | 25 (trong đó 4 mã tạm) | 40 |
| LBL | 7 | 40 |
| SNS | 5 | 40 |
| PRC | 3 | 40 |

Mẫu 40 không đại diện cho toàn bộ 1009 episode: công cụ ưu tiên tối đa 24 episode `id`/`cls`/`yaw`/`size`, nên mẫu có 16 `id` trên 124 trong tổng thể. Vì vậy nhóm **không** suy tỉ lệ nguyên nhân của tổng thể từ mẫu. Để quy phần chênh lệch cho từng nguyên nhân, nhóm so **cùng hộp nhãn và cùng frame** giữa hai bản:

- 245 hộp chuyển từ khớp (v1) sang bỏ sót (v2), và 0 hộp theo chiều ngược lại. Con số 245 bằng đúng chênh lệch TP.
- Các nguyên nhân LBL, SNS, PRC tác động lên nhãn và dữ liệu, mà hai bản dùng chung. Chúng chỉ góp vào chênh lệch nếu v1 và v2 phản ứng khác nhau với cùng một lỗi dữ liệu. Trong các vùng SNS/PRC đã xác định, mức đó là −2,1 điểm (979/1565 → 946/1565), so với −4,1 điểm ở vùng sạch.
- Ước lượng: khoảng 85% phần suy giảm (210/245 hộp) là v2 bỏ sót class 5; phần còn lại (35 hộp: 21 hộp class 1, 14 hộp class 4) cũng nằm trên hộp có điểm.
- Giới hạn: ước lượng giả định nhãn của 245 hộp này đúng. Nhóm chưa kiểm từng hộp. Nếu một phần là nhãn thừa thì v1 cũng phải bỏ sót chúng, nhưng v1 đã khớp cả 245, nên giả định này khá an toàn. Nhóm không có nhãn chuẩn.

## Căn cứ sửa nhãn

30 thao tác trong `ket-qua/fixes.csv`. Mọi thao tác dựa trên điểm LiDAR, chuyển động của chính track nhãn hoặc sự nhất quán bên trong track. Không thao tác nào dùng giá trị số của dự đoán. Dự đoán v1 và v2 chỉ dùng như một nguồn xác nhận độc lập: khi **cả hai** bản cùng mâu thuẫn với nhãn ở cùng một chỗ.

| Dòng | Thao tác | Căn cứ |
| --- | --- | --- |
| 1–3 | `set_class` → 1 cho seq01 L1116, seq01 L1196, seq05 L1199 | Kích thước trung vị 4,19 × 1,80 × 1,46 / 4,44 × 1,69 × 1,58 / 4,42 × 1,72 × 1,40 m là cỡ class 1 (trung vị class 1: 4,43 × 1,80 × 1,55; class 2 ở seq01: 4,67 × 2,06 × 2,15) |
| 4 | `set_class` → 3 cho seq01 L1101 | 6/7 frame ghi class 3. Riêng f6 ghi class 2 và tâm hộp nhảy 1,89 m |
| 5–12 | `delete_label` 8 track nhãn thừa (seq01 L1174, L1414; seq04 L1201, L1347, L1365; seq05 L1215, L1223, L1582), mỗi track 5 frame | Hộp có 0 điểm LiDAR ở 5/5 frame (12–43 m). l, w, h không đổi tới 0,01 m và yaw cố định. Không có dự đoán nào trong vòng 6,8 m. Nằm ngoài các cửa sổ mất cung góc và vùng lệch frame |
| 13–18 | `set_size` cho 6 track class 1 bị phình (seq01 L1111, L1294; seq04 L1348, L1351; seq05 L1305, L1420) | Sau frame đầu, l, w, h cùng tăng khoảng 1,35 lần (ví dụ 4,50 × 1,80 × 1,67 → 6,36 × 2,35 × 1,91). Đám điểm LiDAR ở các frame dày điểm rộng 1,4–1,7 m, nhỏ hơn bề rộng nhãn đã phình (2,2–2,6 m). Đặt lại theo frame chưa phình của chính track |
| 19 | `merge` seq01 L1225 + L1233 | Một vật bị cắt làm hai ID. Vị trí cuối L1225 ngoại suy sang f20 lệch 0,34 m so với đầu L1233. Cùng class, kích thước gần bằng nhau |
| 20–23 | Tráo lại ID seq01 L1324/L1329 từ f38 (2 lần `split` rồi 2 lần `merge` chéo; ID mới 30020, 30021) | Hai vật class 4 chạy song song. L1324 nhảy 7,57 m ở f38 (bình thường 3,5–3,9 m) sang quỹ đạo của vật kia |
| 24–27 | Tráo lại ID seq05 L1423/L1427 từ f33 (ID mới 30024, 30025) | Ở f33, L1423 dịch ngang từ x ≈ −8,3 sang −4,5 và L1427 ngược lại. Hai làn xe cách nhau khoảng 4 m |
| 28–30 | `set_yaw` seq05 L1426 tại f32–34 (+π) | Yaw nhãn ≈ 90° trong khi hướng chuyển động của chính track là 269–272° và 3 frame trước ghi 270° |

Lỗi nhãn đã thấy nhưng **không sửa được** bằng bộ thao tác, nên ghi thành khuyến nghị:

- Thiếu hộp trên vật có thật:
  - seq05 L1141 thiếu f7–11, xe cách 7 m, 1643–5043 điểm.
  - seq01 L1273 bắt đầu muộn 6 frame (f18–23).
- Nhãn seq03 f22–30 lệch 1 frame sau khoảng đứt ở frame 21: hộp nhãn tại f khớp dữ liệu tại f+1.
- Hướng lật thêm ở 4 track (seq01 L1121, L1244; seq04 L1378; seq05 L1424; tổng 19 frame). Không đủ thao tác để sửa.

Phần chất lượng nhãn được khôi phục sẽ ghi khi coach trả kết quả: …

## Phát hiện

| # | Nguyên nhân gốc | Bằng chứng (số) | Khuyến nghị | Ưu tiên |
| --- | --- | --- | --- | --- |
| 1 | MDL: v2 bỏ sót class 5 | Recall class 5: 84,5% (441/522) ở v1, 44,3% (231/522) ở v2. Với class 5 có ≥ 30 điểm: 95,9% → 25,7%. Giảm ở cả 5 sequence. Chiếm 210/245 hộp bị mất | Rework: kiểm dữ liệu huấn luyện và ngưỡng score của class 5 ở v2, chạy lại đánh giá theo từng class trước khi phát hành | Cao |
| 2 | MDL: v2 đổi ID nhiều hơn | IDSW 49 → 94 (đếm theo frame liền kề: 27 → 51). Trong mẫu, 12/16 episode `id` có nhãn mượt và v1 giữ ID. Ở đó v2 tráo sang vật bên cạnh (10 ca, nhảy 3,2–14,8 m) hoặc đứt track rồi bắt lại bằng ID mới (2 ca) | Rework phần liên kết của tracker (ngưỡng ghép, mô hình chuyển động) khi hai vật chạy sát nhau | Cao |
| 3 | MDL: v2 đoán thiếu chiều dài xe class 3 | Episode `size` class 3: 0 (v1) so với 30 (v2). v2 đoán chiều dài khoảng 0,6 lần (6,1–7,5 m so với 10–12,4 m), còn v1 lệch nhãn ≤ 5% | Sửa đầu hồi quy kích thước cho xe dài. Điều này trái với tuyên bố “v2 ổn định hơn ở xe lớn” | Trung bình |
| 4 | PRC: lệch frame sau khoảng đứt | seq03 f22–30: recall 7,6% (9/118) ở cả hai bản. Hộp nhãn tại f khớp dự đoán v1 tại f+1 (31/35 ở f22) | Đồng bộ lại nhãn theo timestamp sau mỗi khoảng đứt; thêm bước kiểm lệch frame vào quy trình xuất nhãn | Cao (dữ liệu) |
| 5 | SNS: mất cung góc | 4 cửa sổ (seq01 f40–54, seq03 f38–50, seq04 f10–24, seq05 f38–52): một cung 90–120° không có điểm nào. Recall 62,6% → 60,4% (mẫu số 1565) | Loại các cửa sổ này khỏi thẻ báo cáo hoặc báo riêng; kiểm phần cứng và đồng bộ LiDAR | Trung bình |
| 6 | LBL: lỗi nhãn | Đã sửa 30 thao tác (class, nhãn thừa, kích thước phình, ID). Còn thiếu hộp và lật hướng ở 4 track | Rà lại nhãn theo `fixes.csv` và các khuyến nghị trên. Lỗi nhãn hạ đều v1 và v2, nên không phải nguyên nhân của suy giảm | Trung bình |

## Recall có trọng số theo class

Trọng số theo mức nguy hiểm khi bỏ sót, suy từ kích thước hộp vì gói không ghi tên class:

- **Class 4 và 5: trọng số 3.** Hộp nhỏ, khoảng 2,3 × 0,8 × 1,4 m và 0,8 × 0,8 × 1,7 m, nhiều khả năng là người đi xe hai bánh và người đi bộ: dễ tổn thương nhất.
- **Class 3: trọng số 2.** Xe dài 10–12 m.
- **Class 1 và 2: trọng số 1.**

Cùng bộ trọng số và cùng cách khớp cho v1 và v2.

| Phiên bản | Tổng trọng số hộp nhãn đã khớp | Tổng trọng số mọi hộp nhãn | Recall có trọng số |
| --- | --- | --- | --- |
| v1 | 8904 | 10655 | 83,6% |
| v2 | 8211 | 10655 | 77,1% |

So với recall thường, mức suy giảm v1 → v2 tăng từ −3,6 lên **−6,5 điểm**, vì phần mất dồn vào class 5 (trọng số 3). IDSW báo riêng: 49 → 94. Theo class nhãn: class 1 39 → 66, class 2 8 → 10, class 4 2 → 11, class 5 0 → 7.

## Quyết định: Rework v2 — điều kiện: recall class 5 của v2 không thấp hơn v1 quá 2 điểm, và IDSW không cao hơn v1, trên cùng bộ nhãn đã sửa

Chi tiết trong `ket-qua/decision.md`.

## Ghi chú về công cụ AI

Nhóm dùng trợ lý AI (Claude Code), được coach cho phép, để viết script phân tích trên máy, chạy `evalkit` và soạn nháp các tệp nộp. Cách nhóm kiểm lại:

- Số ở T2 khớp từng ô với `model_report.json`.
- Mỗi kết luận trong `triage.json` được dựng từ số đo do script tính trên dữ liệu của gói.
- `fixes.csv` được kiểm theo đúng luật của bảng sửa nhãn trong `error_triage.html`: 30/30 dòng hợp lệ khi kiểm theo thứ tự.

Thành viên nhóm chịu trách nhiệm rà lại trước khi nộp.
