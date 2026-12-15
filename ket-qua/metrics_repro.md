# Tái lập số liệu — Nhóm NHOM67

Lệnh đã chạy:

```
python -m evalkit --metrics all --v1
python -m evalkit --metrics all
python -m evalkit --metrics all --v1 --iou 0.5 --consecutive-idsw
python -m evalkit --metrics all --iou 0.5 --consecutive-idsw
```

## Gộp 5 sequence

| Chỉ số | Bản | Đội mô hình công bố | Nhóm đo | Chênh lệch | Tử số / mẫu số | Giải thích chênh lệch |
| --- | --- | --- | --- | --- | --- | --- |
| Recall | v1 | 83,4% | 83,4% | 0 | 5683 / 6816 | Khớp |
| Recall | v2 | 79,8% | 79,8% | 0 | 5438 / 6816 | Khớp |
| Precision | v1 | 96,8% | 96,8% | 0 | 5683 / 5869 | Khớp |
| Precision | v2 | 95,9% | 95,9% | 0 | 5438 / 5673 | Khớp |
| IDSW | v1 | 49 | 49 | 0 | 49 | Khớp |
| IDSW | v2 | 94 | 94 | 0 | 94 | Khớp |
| Frag | v1 | 207 | 207 | 0 | 207 | Khớp |
| Frag | v2 | 225 | 225 | 0 | 225 | Khớp |

## Theo sequence (v1)

| Sequence | Số hộp nhãn | Số hộp dự đoán | TP | Recall | Precision | IDSW | Frag |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| sequence_01 | 1662 | 1450 | 1431 | 86,1% | 98,7% | 18 | 57 |
| sequence_02 | 1079 | 987 | 987 | 91,5% | 100,0% | 0 | 26 |
| sequence_03 | 1155 | 1006 | 869 | 75,2% | 86,4% | 12 | 33 |
| sequence_04 | 1422 | 1125 | 1110 | 78,1% | 98,7% | 10 | 50 |
| sequence_05 | 1498 | 1301 | 1286 | 85,8% | 98,8% | 9 | 41 |

## Theo sequence (v2)

| Sequence | Số hộp nhãn | Số hộp dự đoán | TP | Recall | Precision | IDSW | Frag |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| sequence_01 | 1662 | 1378 | 1350 | 81,2% | 98,0% | 25 | 62 |
| sequence_02 | 1079 | 941 | 931 | 86,3% | 98,9% | 11 | 32 |
| sequence_03 | 1155 | 969 | 825 | 71,4% | 85,1% | 22 | 34 |
| sequence_04 | 1422 | 1099 | 1071 | 75,3% | 97,5% | 20 | 54 |
| sequence_05 | 1498 | 1286 | 1261 | 84,2% | 98,1% | 16 | 43 |

## Giao thức đã kiểm

- Ngưỡng IoU: 0,3 BEV (khi tăng lên `--iou 0.5`, recall v1 xuống 82,1% [5598/6816], v2 xuống 78,6% [5359/6816]).
- Cách khớp: tham lam theo IoU giảm dần từng frame.
- Có xét class không: không (`class_agnostic: true`).
- Cách gộp sequence: cộng tử số và mẫu số 5 sequence rồi chia.
- Thử thêm `--consecutive-idsw` (kèm `--iou 0.5`): IDSW v1 còn 27, v2 còn 51, tức khoảng một nửa số lần đổi ID xảy ra sau khi mất dấu vài frame.

## Recall có trọng số theo class (gửi P4)

Trọng số: Pedestrian (mã 5) = 3, Cyclist (mã 4) = 2, Car/Van/Truck (mã 1, 2, 3) = 1. Lý do: ưu tiên người đi bộ và xe đạp vì dễ bị sót và nguy hiểm hơn nếu miss.

| Class | Trọng số | v1 TP / GT (Recall) | v2 TP / GT (Recall) | Chênh |
| --- | ---: | --- | --- | ---: |
| 1 · Car | 1 | 3808 / 4597 (82,8%) | 3787 / 4597 (82,4%) | -0,4% |
| 2 · Van | 1 | 202 / 222 (91,0%) | 202 / 222 (91,0%) | 0,0% |
| 3 · Truck | 1 | 125 / 155 (80,6%) | 125 / 155 (80,6%) | 0,0% |
| 4 · Cyclist | 2 | 1107 / 1320 (83,9%) | 1093 / 1320 (82,8%) | -1,1% |
| 5 · Pedestrian | 3 | 441 / 522 (84,5%) | 231 / 522 (44,3%) | -40,2% |
| Recall thường | — | 5683 / 6816 (83,4%) | 5438 / 6816 (79,8%) | -3,6% |
| Recall có trọng số | — | 7672 / 9180 (83,6%) | 6993 / 9180 (76,2%) | -7,4% |

IDSW tách riêng: v1 = 49, v2 = 94. Recall thường chỉ giảm 3,6% do bị số lượng Car kéo lại, nhưng thực tế v2 mất hơn nửa số Pedestrian (tụt từ 84,5% xuống 44,3%, mất 210/245 TP).
