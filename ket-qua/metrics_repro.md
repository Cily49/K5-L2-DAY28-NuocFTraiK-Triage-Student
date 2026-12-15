# Tái lập số liệu · NuocFTraiK

Chạy từ thư mục gốc sau khi `check_setup.py` báo sẵn sàng.

```sh
.venv/bin/python -m evalkit --metrics all --v1
.venv/bin/python -m evalkit --metrics all
.venv/bin/python -m evalkit --metrics all --v1 --iou 0.5
.venv/bin/python -m evalkit --metrics all --iou 0.5
.venv/bin/python -m evalkit --metrics all --v1 --consecutive-idsw
.venv/bin/python -m evalkit --metrics all --consecutive-idsw
```

## Kết quả gộp năm sequence

| Chỉ số | Công bố v1 | Đo v1 | Công bố v2 | Đo v2 | Chênh lệch đo so với công bố | v2 trừ v1 |
| --- | ---: | ---: | ---: | ---: | --- | ---: |
| Recall | 83,38% | 83,38% (5683/6816) | 79,78% | 79,78% (5438/6816) | 0,00 điểm % ở độ chính xác công bố | −3,59 điểm % |
| Precision | 96,83% | 96,83% (5683/5869) | 95,86% | 95,86% (5438/5673) | 0,00 điểm % ở độ chính xác công bố | −0,97 điểm % |
| IDSW | 49 | 49 | 94 | 94 | 0 sự kiện | +45 |
| Frag | 207 | 207 | 225 | 225 | 0 sự kiện | +18 |

## Theo sequence (v1)

| Sequence | Hộp nhãn | Dự đoán | TP | Recall | Precision | IDSW | Frag |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| sequence_01 | 1662 | 1450 | 1431 | 86,10% | 98,69% | 18 | 57 |
| sequence_02 | 1079 | 987 | 987 | 91,47% | 100,00% | 0 | 26 |
| sequence_03 | 1155 | 1006 | 869 | 75,24% | 86,38% | 12 | 33 |
| sequence_04 | 1422 | 1125 | 1110 | 78,06% | 98,67% | 10 | 50 |
| sequence_05 | 1498 | 1301 | 1286 | 85,85% | 98,85% | 9 | 41 |

## Theo sequence (v2)

| Sequence | Hộp nhãn | Dự đoán | TP | Recall | Precision | IDSW | Frag |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| sequence_01 | 1662 | 1378 | 1350 | 81,23% | 97,97% | 25 | 62 |
| sequence_02 | 1079 | 941 | 931 | 86,28% | 98,94% | 11 | 32 |
| sequence_03 | 1155 | 969 | 825 | 71,43% | 85,14% | 22 | 34 |
| sequence_04 | 1422 | 1099 | 1071 | 75,32% | 97,45% | 20 | 54 |
| sequence_05 | 1498 | 1286 | 1261 | 84,18% | 98,06% | 16 | 43 |

## Giao thức và kiểm độ nhạy

- Ghép tham lam một-một trong từng frame với BEV IoU ≥ 0,3, IoU cao nhất trước, không lọc theo class. Cộng tử số và mẫu số qua năm sequence rồi chia. Recall dùng số hộp nhãn và precision dùng số hộp dự đoán làm mẫu số.
- IDSW cộng các lần đổi ID dự đoán so với lần khớp gần nhất trên cùng track nhãn, kể cả qua đoạn bỏ sót. Frag cộng số đoạn khớp liên tiếp trừ một trên các track có khớp.
- Nếu chỉ đếm đổi ID giữa hai lần khớp ở hai frame liền kề, số lượt là 27 (v1) và 51 (v2). Mức tăng giảm từ 45 xuống 24 lượt. Kết luận về chiều tăng giữ nguyên.

| Chỉ số ở BEV IoU ≥ 0,5 | v1 | v2 | v2 trừ v1 |
| --- | ---: | ---: | ---: |
| Recall | 82,13% (5598/6816) | 78,62% (5359/6816) | −3,51 điểm % |
| Precision | 95,38% (5598/5869) | 94,47% (5359/5673) | −0,92 điểm % |
| IDSW | 48 | 92 | +44 |
| Frag | 221 | 233 | +12 |

Recall v2 thấp hơn v1 ở cả hai ngưỡng IoU. Số liệu tham chiếu lấy từ thẻ báo cáo đi kèm gói.
