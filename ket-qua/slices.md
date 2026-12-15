# Cắt lát — Nhóm NHOM67

Người làm: P5, đỡ phần T3 cho P1. Giao thức giống đội mô hình: BEV IoU ≥ 0,3, khớp tham lam, không xét class. Một hộp nhãn được tính vào tử số khi `lab_match >= 0`. Mẫu số là **cùng một tập hộp nhãn** cho v1 và v2: 6816 hộp, 5 sequence × 60 frame. Mỗi ô ghi `tỉ lệ (a/b)`. Lát có b < 30 được đánh dấu *ít mẫu*.

Định nghĩa dùng chung:

- **Khoảng cách**: `hypot(x, y)` của tâm hộp nhãn trong hệ LiDAR.
- **Số điểm**: cột `n_points` của dòng `src=label` trong `support.csv`, ghép theo `(frame, track_id)`. Ghép được 6816/6816 hộp.
- **Khoảng đứt**: `ego.json` có `T[k] = null` với k ≥ 1. Seq02 có khoảng đứt ở k = 28, 49, 52. Seq03: 5, 21. Seq04: 4, 7. Seq05: 3, 20, 26, 29, 36. Seq01 không có khoảng đứt.
- **Gần khoảng đứt**: frame f ∈ [g−2, g+1], đúng định nghĩa `near_gap` của evalkit.

## 1. Các lát bắt buộc

| Lát | Định nghĩa | Recall v1 (a/b) | Recall v2 (a/b) | Nhận xét |
| --- | --- | --- | --- | --- |
| **Tổng** | mọi hộp nhãn | 83,4% (5683/6816) | 79,8% (5438/6816) | −3,6 điểm, mất 245 hộp |
| Khoảng cách 0–10 m | khoảng cách BEV < 10 m | 92,3% (492/533) | 91,2% (486/533) | −1,1 điểm |
| Khoảng cách 10–20 m | 10 ≤ d < 20 | 89,2% (1044/1171) | 80,8% (946/1171) | **−8,4 điểm**, lát khoảng cách giảm mạnh nhất |
| Khoảng cách 20–30 m | 20 ≤ d < 30 | 84,8% (1077/1270) | 79,1% (1004/1270) | −5,7 điểm |
| Khoảng cách 30–40 m | 30 ≤ d < 40 | 83,2% (1157/1390) | 78,9% (1097/1390) | −4,3 điểm |
| Khoảng cách 40–50 m | 40 ≤ d < 50 | 83,1% (828/996) | 82,5% (822/996) | −0,6 điểm |
| Khoảng cách ≥ 50 m | d ≥ 50 | 74,5% (1085/1456) | 74,4% (1083/1456) | Thấp ở cả hai bản. Lọc ≥ 8 điểm thì lên 91,7% (1055/1151) và 91,5% (1053/1151) |
| Class 1 | `cls = 1` | 82,8% (3808/4597) | 82,4% (3787/4597) | −0,5 điểm |
| Class 2 | `cls = 2` | 91,0% (202/222) | 91,0% (202/222) | Không đổi |
| Class 3 | `cls = 3` | 80,6% (125/155) | 80,6% (125/155) | Không đổi |
| Class 4 | `cls = 4` | 83,9% (1107/1320) | 82,8% (1093/1320) | −1,1 điểm |
| **Class 5** | `cls = 5` | 84,5% (441/522) | **44,3% (231/522)** | **−40,2 điểm**, mất 210 hộp |
| 0 điểm LiDAR | `n_points = 0` | 7,1% (46/649) | 6,9% (45/649) | Thấp ở cả hai bản |
| 1–7 điểm LiDAR | 1 ≤ n < 8 | 11,3% (27/239) | 10,9% (26/239) | Thấp ở cả hai bản |
| **< 8 điểm LiDAR trong hộp** | `n_points < 8` | 8,2% (73/888) | 8,0% (71/888) | Thấp ở cả hai bản, chỉ chênh 2 hộp |
| 8–49 điểm | 8 ≤ n < 50 | 92,4% (2363/2556) | 87,9% (2247/2556) | −4,5 điểm |
| 50–199 điểm | 50 ≤ n < 200 | 95,3% (1545/1622) | 88,8% (1440/1622) | −6,5 điểm, dù hộp có nhiều điểm |
| ≥ 200 điểm | n ≥ 200 | 97,3% (1702/1750) | 96,0% (1680/1750) | −1,3 điểm |
| Đầu sequence | frame 0–19 | 88,0% (2427/2758) | 83,8% (2310/2758) | −4,2 điểm |
| Giữa sequence | frame 20–39 | 83,2% (1808/2174) | 79,2% (1722/2174) | −4,0 điểm |
| Cuối sequence | frame 40–59 | 76,9% (1448/1884) | 74,6% (1406/1884) | Thấp nhất ở cả hai bản, xem mục 3 |
| **Gần khoảng đứt dữ liệu** | seq02–05, f ∈ [g−2, g+1] | 89,9% (968/1077) | 85,7% (923/1077) | **Cao hơn** phần xa khoảng đứt |
| Xa khoảng đứt | seq02–05, phần còn lại | 80,5% (3284/4077) | 77,6% (3165/4077) | Dùng để so với lát gần khoảng đứt |
| Seq01, không có khoảng đứt | sequence_01 | 86,1% (1431/1662) | 81,2% (1350/1662) | Mốc so sánh |

Gần và xa khoảng đứt theo từng sequence, v1 → v2:

- seq02: gần 91,9% (114/124) → 88,7% (110/124); xa 91,4% (873/955) → 86,0% (821/955).
- seq03: gần 82,9% (218/263) → 76,0% (200/263); xa 73,0% (651/892) → 70,1% (625/892).
- seq04: gần 89,9% (161/179) → 82,7% (148/179); xa 76,3% (949/1243) → 74,3% (923/1243).
- seq05: gần 93,0% (475/511) → 91,0% (465/511); xa 82,2% (811/987) → 80,6% (796/987).

## 2. Lát nhóm tự chọn

| Lát | Định nghĩa | Recall v1 (a/b) | Recall v2 (a/b) | Nhận xét |
| --- | --- | --- | --- | --- |
| Class 5, ≥ 8 điểm, < 40 m | người đi bộ thấy rõ, gần xe | 95,4% (334/350) | **36,0% (126/350)** | Có đủ điểm và ở gần mà v2 vẫn sót, nên nghiêng về MDL |
| Class 5, ≥ 50 điểm | người đi bộ có rất nhiều điểm | 96,0% (145/151) | 27,2% (41/151) | Càng nhiều điểm, v2 càng sót nhiều. Không phải SNS |
| Class 5, 0–20 m | | 91,7% (121/132) | 26,5% (35/132) | |
| Class 5, ≥ 40 m | | 69,6% (103/148) | 69,6% (103/148) | Không đổi. Hồi quy chỉ xảy ra ở người đi bộ gần |
| Class 5, < 8 điểm | | 12,5% (8/64) | 9,4% (6/64) | *ít mẫu*. Thấp ở cả hai bản |
| Class 1–4 | mọi phương tiện và xe đạp | 83,3% (5242/6294) | 82,7% (5207/6294) | Chỉ −0,6 điểm |
| Class 1–4, ≥ 8 điểm, ngoài khối PRC/SNS | phần "sạch" | 95,4% (4355/4563) | 94,8% (4328/4563) | Phần còn lại gần như không đổi |
| Seq03 frame 22–30 | 9 frame ngay sau khoảng đứt k = 21 | **7,6% (9/118)** | **7,6% (9/118)** | Sập ở cả hai bản. Nhãn lệch 1 frame, xem mục 3.2 → PRC |
| 4 khối mất một cung điểm | seq01 f40–54, seq03 f38–50, seq04 f10–24, seq05 f42–49 | 61,5% (905/1472) | 59,2% (872/1472) | Thấp ở cả hai bản |
| Trong 4 khối, hộp 0 điểm | | 8,2% (42/511) | 8,2% (42/511) | 511/649 = 78,7% hộp 0 điểm của cả bộ nằm trong 4 khối này → SNS |
| Trong 4 khối, hộp > 0 điểm | | 89,8% (863/961) | 86,4% (830/961) | Bình thường |
| Toàn bộ trừ seq03 f22–30 và 4 khối | | 91,3% (4769/5226) | 87,2% (4557/5226) | Chênh v1 → v2 vẫn còn −4,1 điểm. Phần suy giảm không nằm ở các khối PRC/SNS |

Class 5 theo từng sequence, v1 → v2: seq01 87,4% (132/151) → 39,1% (59/151); seq02 88,9% (96/108) → 41,7% (45/108); seq03 74,5% (70/94) → 36,2% (34/94); seq04 80,8% (59/73) → 38,4% (28/73); seq05 87,5% (84/96) → 67,7% (65/96). Recall giảm ở cả 5/5 sequence, nên đây không phải lỗi riêng của một sequence. Class 1–4 chỉ giảm 0,4–0,8 điểm ở mỗi sequence.

### So cùng hộp và cùng frame giữa v1 và v2

| Nhóm hộp nhãn | Số hộp | Theo class (1 / 2 / 3 / 4 / 5) | < 8 điểm | Gần khoảng đứt |
| --- | ---: | --- | ---: | ---: |
| v1 khớp, v2 không khớp (mất) | 245 | 21 / 0 / 0 / 14 / **210** | 2 | 45 |
| v1 không khớp, v2 khớp (được) | **0** | 0 / 0 / 0 / 0 / 0 | 0 | 0 |
| Cả hai bản đều không khớp | 1133 | 789 / 20 / 30 / 213 / 81 | 815 (603 hộp 0 điểm) | 109 |

245 − 0 = 245 hộp, đúng bằng mức chênh 5683 − 5438. Cả hai bản được đo trên cùng một bộ nhãn. Vì vậy một lỗi nhãn làm cả v1 và v2 cùng sót và không tạo ra chênh lệch. Toàn bộ 245 hộp chênh lệch là hộp v1 bắt được còn v2 bỏ sót. Trong số đó 243/245 có ≥ 8 điểm và 210/245 = 85,7% là class 5. Lỗi nhãn, cảm biến và quy trình chủ yếu nằm trong 1133 hộp mà cả hai bản cùng sót: 815/1133 có < 8 điểm.

## 3. Phân tích theo thời gian

### 3.1 Lỗi dồn vào khối frame, không rải đều

Đếm số hộp nhãn bị sót trong từng frame ở cả hai bản. Các khối dưới đây có nhiều track cùng lỗi trong cùng các frame:

| Sequence, khối frame | Hộp sót v1 / v2 trên tổng số hộp | Khoảng đứt kề bên | Dấu hiệu | Hướng nghi ngờ |
| --- | --- | --- | --- | --- |
| seq03 f22–30 | 109/118 ở cả hai bản. f22: 33/35, f23: 23/24, f24: 15/16. f31 trở về 0/11 | ngay sau k = 21, ego đứt 2,0 s | Hộp nhãn lệch khỏi dữ liệu, chi tiết ở 3.2 | **PRC** |
| seq04 f10–24 | 227/539 (v1), 238/539 (v2). f10: 15/26, f23: 27/55 (v1) và 31/55 (v2). f25 trở về 1/32 | không có (khoảng đứt gần nhất là k = 7) | 219 hộp 0 điểm trong khối, 214/219 nằm ở phương vị 0°–120°. Ở f10–12 cung này chỉ còn 0–3/3000 điểm BEV, trong khi f8–9 có 228–280 điểm | **SNS** |
| seq03 f38–50 | 126/204 ở cả hai bản. 131/204 hộp có 0 điểm. Mỗi frame f39–50 sót 6–15 hộp. f51–52 trở về 3/18 và 0/19 | không có | 131/131 hộp 0 điểm nằm ở phương vị −180°…−60° | **SNS** |
| seq05 f42–49 | 86/209 ở cả hai bản. Mỗi frame sót 3–22 hộp, nhiều nhất f45: 22/37 | không có (khoảng đứt gần nhất k = 36) | 83/83 hộp 0 điểm nằm ở phương vị 60°–180° | **SNS** |
| seq01 f40–54 | 128/520 (v1), 150/520 (v2). Mỗi frame sót 6–14 hộp (v1) và 7–16 hộp (v2) | không có khoảng đứt | 78 hộp 0 điểm, 62 hộp ở phương vị 60°–120° | **SNS** |

Ngoài 4 khối SNS chỉ còn 138 hộp 0 điểm trên 5344 hộp. Ở seq03 và seq05, v1 và v2 sót đúng cùng số hộp trong khối. Ở seq04 v2 sót thêm 11 hộp, ở seq01 thêm 22 hộp. Trong 33 hộp sót thêm này, 25 hộp là class 5 và mọi hộp đều có ≥ 15 điểm. Chúng đã được tính trong 245 hộp ở mục 2. Vì vậy các khối này giải thích recall thấp chung của cả hai bản, chứ không giải thích phần v2 kém hơn v1. Lát "cuối sequence" (frame 40–59) có recall thấp nhất ở cả hai bản vì 3 trong 4 khối mất cung nằm ở đoạn này.

Theo episode của v2, 4 frame có nhiều episode chồng nhau nhất là seq03 f22 (67 episode), f23 (52), f24 (34), f25 (24). Tiếp theo là seq04 f23 (40) và f24 (31). Kết quả này khớp với hai khối PRC và SNS ở trên.

### 3.2 Seq03 sau khoảng đứt k = 21: nhãn lệch 1 frame so với dữ liệu

- Khớp nhãn frame f với dự đoán v1 của frame f + k, cho f = 22…30. k = 0 khớp 9/118, **k = +1 khớp 110/118**, k = −1 khớp 0/118, k = +2 khớp 8/118.
- Đếm hộp nhãn có điểm LiDAR khi đặt lên đám mây điểm frame f và frame f + 1, ví dụ ở f23: 2/24 hộp có điểm ở frame f, 14/24 ở frame f + 1. f24: 2/16 so với 10/16.
- Trước khoảng đứt (f20, f21), độ lệch trung vị giữa nhãn và dự đoán gần nhất là 0,01 m. Ở f22–28, độ lệch lên 1–5 m theo trục y, là trục xe chạy. Từ f31 độ lệch về lại 0,0 m.
- Kết luận: 9 frame nhãn sau khoảng đứt bị gán lệch một frame. Đây là lỗi ghép dữ liệu hoặc gán timestamp sau khoảng đứt, tức **PRC**, không phải MDL. Cả v1 và v2 đều sót 109/118 hộp.
- Chính lát "gần khoảng đứt" ±2 frame ở mục 1 bỏ sót hiện tượng này: nó chỉ bắt được f22, còn f23–30 rơi ra ngoài cửa sổ. Lát đó cho recall gần khoảng đứt **cao hơn** phần xa (89,9% so với 80,5%). Nếu chỉ đọc lát đó, nhóm sẽ kết luận sai rằng khoảng đứt không gây lỗi.

### 3.3 Các khoảng đứt khác

Ở seq02 (k = 28, 49, 52), seq04 (k = 4, 7) và seq05 (k = 3, 20, 26, 29, 36), số hộp sót trong cửa sổ quanh khoảng đứt không cao hơn các frame khác. Seq02 sót 0–3 hộp mỗi frame quanh khoảng đứt. Seq05 sót 0–5 hộp (v1) và 0–7 hộp (v2), ngang mức f8–15 của chính seq05 với 2–8 hộp mỗi frame. Chỉ khoảng đứt k = 21 của seq03 kéo theo khối lỗi.

## Lát nào suy giảm nhiều nhất từ v1 sang v2?

**Class 5**, người đi bộ, nhãn số 5: recall giảm từ 84,5% (441/522) xuống 44,3% (231/522), mất 210 hộp, tức 85,7% của 245 hộp chênh lệch. Mức giảm mạnh nhất khi người đi bộ ở gần và có nhiều điểm: 0–20 m giảm từ 91,7% xuống 26,5%; ≥ 50 điểm giảm từ 96,0% xuống 27,2%. Đây là dấu hiệu của MDL. Lát khoảng cách 10–20 m (−8,4 điểm) và lát 50–199 điểm (−6,5 điểm) giảm mạnh chỉ vì chứa nhiều người đi bộ gần. Class 1–4 chỉ giảm 0,6 điểm, từ 83,3% (5242/6294) xuống 82,7% (5207/6294).

## Lát nào có recall thấp ở cả hai bản (khả năng không phải do mô hình)?

- **< 8 điểm LiDAR**: 8,2% (73/888) và 8,0% (71/888) → SNS. Trong đó 511/649 hộp 0 điểm nằm trong 4 khối mất một cung điểm ở mục 3.1.
- **Seq03 f22–30**: 7,6% (9/118) ở cả hai bản → PRC, nhãn lệch 1 frame sau khoảng đứt.
- **≥ 50 m**: 74,5% và 74,4%. Lọc ≥ 8 điểm thì lên 91,7% và 91,5%, nên nguyên nhân là ít điểm chứ không phải bản thân khoảng cách.

## Lát làm thay đổi kết luận và lát không làm thay đổi

1. **Class làm thay đổi kết luận.** Recall gộp chỉ giảm 3,6 điểm, nhìn như "giảm nhẹ". Cắt theo class thì thấy người đi bộ giảm 40,2 điểm còn class 1–4 giảm 0,6 điểm. So cùng hộp cho thấy v2 không bắt được thêm hộp nào mà v1 sót (0 hộp). Kết luận của đội mô hình rằng "nguyên nhân là nhãn dữ liệu" không đứng được: nhãn giống nhau ở cả hai bản, và 243/245 hộp bị mất có ≥ 8 điểm.
2. **Cửa sổ khoảng đứt làm thay đổi kết luận theo hướng ngược.** Lát ±2 frame cho thấy khoảng đứt "vô hại". Phân tích theo thời gian lại tìm ra một khối PRC 9 frame ở seq03. Nhóm cần đọc theo frame, không chỉ dùng một lát cố định.
3. **Không làm thay đổi kết luận:** lát < 8 điểm, lát ≥ 50 m, class 2 và class 3. Các lát này thấp hoặc ổn định như nhau ở hai bản, chỉ chênh 0–2 hộp. Chúng giải thích recall tuyệt đối thấp, nhưng không giải thích chênh lệch v1 → v2.

## Cách tái lập

Chạy từ gốc repo, có `student_pack/`. Mỗi lát dùng cùng cách ghép như ví dụ ở mục 5 của `docs/lab-day28.html`:

```python
import numpy as np
from evalkit import load_seq, match_all, SEQS
for v1 in (True, False):
    a = b = 0
    for s in SEQS:
        seq = load_seq(s, v1=v1); L = seq["labels"]
        hit = match_all(seq)["lab_match"] >= 0
        pts = np.array([seq["support"][("label", int(f), int(t))][0] for f, t in zip(L["frame"], L["id"])])
        m = (L["cls"] == 5) & (pts >= 50)          # thay điều kiện lọc của lát ở đây
        a += int((m & hit).sum()); b += int(m.sum())
    print("v1" if v1 else "v2", f"{a}/{b}")
```
