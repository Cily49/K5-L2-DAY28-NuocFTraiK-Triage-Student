# Tái lập số liệu — Nhóm NuocFTraiK

Lệnh đã chạy (dán nguyên văn):

```
python -m evalkit --metrics all --v1
python -m evalkit --metrics all
python -m evalkit --metrics all --consecutive-idsw
```

Phép thử độ nhạy theo ngưỡng IoU chạy bằng API `evalkit` (`load_seq`, `match_all`, `summarize`) với `iou` = 0,1 / 0,3 / 0,5 / 0,7 cho cả v1 và v2. Kết quả ở bảng cuối.

## Gộp 5 sequence

| Chỉ số | Bản | Đội mô hình công bố | Nhóm đo | Chênh lệch | Tử số / mẫu số | Giải thích chênh lệch |
| --- | --- | --- | --- | --- | --- | --- |
| Recall | v1 | 83,4% | 83,4% | 0 | 5683 / 6816 | Khớp. Cùng giao thức: BEV IoU ≥ 0,3, tham lam, không xét class, cộng tử số và mẫu số rồi mới chia |
| Recall | v2 | 79,8% | 79,8% | 0 | 5438 / 6816 | Khớp |
| Precision | v1 | 96,8% | 96,8% | 0 | 5683 / 5869 | Khớp |
| Precision | v2 | 95,9% | 95,9% | 0 | 5438 / 5673 | Khớp |
| IDSW | v1 | 49 | 49 | 0 | 49 lần | Đếm trên mỗi track nhãn: pred ID của lần khớp khác pred ID của lần khớp gần nhất trước đó (kể cả khi giữa hai lần khớp có frame bị miss) |
| IDSW | v2 | 94 | 94 | 0 | 94 lần | Như trên |
| Frag | v1 | 207 | 207 | 0 | 207 đoạn | Trên mỗi track nhãn: số đoạn frame khớp liên tiếp trừ 1, cộng lại |
| Frag | v2 | 225 | 225 | 0 | 225 đoạn | Như trên |

Recall = TP / số hộp nhãn. Precision = TP / số hộp dự đoán. IDSW và Frag là số đếm sự kiện.

Các số gộp của nhóm khớp số công bố ở độ chính xác hiển thị. Hai bảng tiếp theo ghi kết quả riêng của 5 sequence cho mỗi phiên bản. Chênh lệch v1 → v2 là −3,6 điểm phần trăm recall (−245 TP trên cùng 6816 hộp nhãn), −1,0 điểm precision (96,83% → 95,86%), IDSW +45 (49 → 94), Frag +18.

## Theo sequence (v1)

| Sequence | Số hộp nhãn | Số hộp dự đoán | TP | Recall | Precision | IDSW | Frag |
| --- | --- | --- | --- | --- | --- | --- | --- |
| sequence_01 | 1662 | 1450 | 1431 | 86,1% | 98,7% | 18 | 57 |
| sequence_02 | 1079 | 987 | 987 | 91,5% | 100,0% | 0 | 26 |
| sequence_03 | 1155 | 1006 | 869 | 75,2% | 86,4% | 12 | 33 |
| sequence_04 | 1422 | 1125 | 1110 | 78,1% | 98,7% | 10 | 50 |
| sequence_05 | 1498 | 1301 | 1286 | 85,8% | 98,8% | 9 | 41 |

## Theo sequence (v2)

| Sequence | Số hộp nhãn | Số hộp dự đoán | TP | Recall | Precision | IDSW | Frag |
| --- | --- | --- | --- | --- | --- | --- | --- |
| sequence_01 | 1662 | 1378 | 1350 | 81,2% | 98,0% | 25 | 62 |
| sequence_02 | 1079 | 941 | 931 | 86,3% | 98,9% | 11 | 32 |
| sequence_03 | 1155 | 969 | 825 | 71,4% | 85,1% | 22 | 34 |
| sequence_04 | 1422 | 1099 | 1071 | 75,3% | 97,5% | 20 | 54 |
| sequence_05 | 1498 | 1286 | 1261 | 84,2% | 98,1% | 16 | 43 |

Cả 5 sequence đều giảm recall từ v1 sang v2: −4,9 / −5,2 / −3,8 / −2,8 / −1,6 điểm. Suy giảm không dồn vào một sequence.

## Độ nhạy theo giao thức

| Thay đổi một yếu tố | Recall v1 | Recall v2 | Chênh lệch v2 − v1 | IDSW v1 → v2 | Frag v1 → v2 |
| --- | --- | --- | --- | --- | --- |
| IoU 0,1 | 83,7% (5704/6816) | 80,1% (5459/6816) | −3,6 điểm | 51 → 96 | 204 → 222 |
| **IoU 0,3 (công bố)** | 83,4% (5683/6816) | 79,8% (5438/6816) | −3,6 điểm | 49 → 94 | 207 → 225 |
| IoU 0,5 | 82,1% (5598/6816) | 78,6% (5359/6816) | −3,5 điểm | 48 → 92 | 221 → 233 |
| IoU 0,7 | 70,3% (4792/6816) | 66,2% (4509/6816) | −4,2 điểm | 47 → 87 | 345 → 329 |
| IDSW chỉ đếm khi lần khớp trước ở frame liền kề (`--consecutive-idsw`) | — | — | — | 27 → 51 | — |

## Giao thức đã kiểm

- Ngưỡng IoU: BEV IoU ≥ 0,3, hộp xoay, bỏ qua z và h (`iou_bev`).
- Cách khớp: tham lam theo IoU giảm dần trong từng frame, mỗi hộp nhãn và mỗi hộp dự đoán dùng tối đa một lần.
- Có xét class không: không. Class chỉ dùng để dựng episode `cls`.
- Cách gộp sequence: cộng TP, số hộp nhãn và số hộp dự đoán của 5 sequence rồi mới chia (micro-average), không lấy trung bình recall từng sequence.
- Không có số nào lệch so với công bố. Đổi ngưỡng IoU trong khoảng 0,1–0,5 thì chênh lệch v1 → v2 vẫn giữ quanh 3,5–3,6 điểm. Vậy kết luận “v2 giảm recall” không do chọn ngưỡng. Đếm IDSW theo frame liền kề thì số giảm còn khoảng một nửa (27 và 51), nhưng tỉ lệ v2/v1 vẫn khoảng 1,9 lần. Cách đếm không đổi kết luận v2 đổi ID nhiều hơn.
- Phép đo bổ sung (cùng hộp nhãn, cùng frame): 245 hộp nhãn chuyển từ khớp ở v1 sang bỏ sót ở v2, và 0 hộp theo chiều ngược lại. Phép đo giữ cố định nhãn và định vị phần suy giảm quan sát được. Hai phiên bản có thể phản ứng khác nhau với một lỗi nhãn chung. Phân tích chi tiết ở `slices.md`.
