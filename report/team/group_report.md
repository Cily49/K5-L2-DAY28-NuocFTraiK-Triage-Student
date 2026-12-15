# Báo cáo gửi đội mô hình · NuocFTraiK

**Đề xuất tạm thời: Hold v2.** Trên cùng 6.816 hộp nhãn, recall giảm từ 83,38% (5683/6816) xuống 79,78% (5438/6816), tương đương −3,59 điểm phần trăm. IDSW tăng từ 49 lên 94. Kết quả khớp thẻ công bố ở ngưỡng BEV IoU 0,3 và chiều giảm recall giữ nguyên ở ngưỡng 0,5.

| Ưu tiên | Quan sát | Phép kiểm nguyên nhân |
| --- | --- | --- |
| 1 | Class 5 giảm 40,23 điểm phần trăm (441/522 xuống 231/522) và chiếm 210/245 lượt bỏ sót mới. | Đối chiếu các hộp class 5 cùng frame ở v1/v2. Kiểm class và độ ổn định của nhãn qua frame lân cận trước khi quy lỗi cho mô hình. |
| 2 | Với hộp dưới 8 điểm, cả hai bản khớp ít (73/888 và 71/888). Ở lát từ 20 điểm, v2 khớp ít hơn 218/4851 hộp. | So tiếp theo khoảng cách và mức che khuất. Ưu tiên kiểm hộp nhiều điểm có nhãn ổn định để phân biệt lỗi mô hình và lỗi nhãn. |
| 3 | Tỉ lệ bỏ sót mới gần khoảng đứt là 47/1274 (3,69%), ngoài vùng là 198/5542 (3,57%). | Kiểm ghép timestamp tại các cụm nhiều track cùng lỗi, bắt đầu từ cửa sổ có 17 lượt bỏ sót mới ở sequence_03. |

## Mẫu v2 và sửa nhãn

Mẫu có 40/1009 episode và ưu tiên các loại lỗi cấu trúc cùng các đoạn `miss`/`fp` dài. Nhóm chưa rà BEV để đếm MDL, LBL, SNS và PRC hoặc xác thực thao tác sửa nhãn. Phép so sánh theo từng hộp và cùng frame xác nhận 245 lượt bỏ sót mới và 0 lượt khôi phục. Phần suy giảm quy cho từng nguyên nhân còn chờ bằng chứng trực tiếp và cách hiệu chỉnh thiên lệch lấy mẫu.

## Recall có trọng số theo class

Dùng trọng số 2 cho class 4–5 và 1 cho class 1–3 ở cả hai bản. Đây là phép kiểm độ nhạy theo phương án trong hướng dẫn lab, đặt trọng số cao hơn cho class 4–5 khi đếm bỏ sót.

| Phiên bản | Tổng trọng số hộp khớp | Tổng trọng số hộp nhãn | Recall có trọng số | IDSW |
| --- | ---: | ---: | ---: | ---: |
| v1 | 7231 | 8658 | 83,52% | 49 |
| v2 | 6762 | 8658 | 78,10% | 94 |

Recall có trọng số giảm 5,42 điểm phần trăm, lớn hơn mức giảm 3,59 điểm phần trăm của recall thường. Đối chiếu cách tính và điều kiện xem xét lại trong `ket-qua/metrics_repro.md`, `ket-qua/slices.md` và `ket-qua/decision.md`.
