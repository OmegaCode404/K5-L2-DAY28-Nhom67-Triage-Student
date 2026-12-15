# Báo cáo gửi đội mô hình — Nhóm 67 (NHOM67)

Một trang. Chỉ ghi số tổng hợp; không dán ảnh, nhãn hay số liệu từng hộp của dữ liệu VinFast.

## Kết luận ngắn (2 câu)

Recall gộp 5 sequence giảm `3,6` điểm phần trăm từ `83,4%` (`5683/6816`, v1) xuống `79,8%` (`5438/6816`, v2) và số lần đổi ID (`IDSW`) tăng từ `49` lên `94`, trong đó Class 5 giảm mạnh nhất (`-40,2` điểm phần trăm). Tuyên bố quy toàn bộ nguyên nhân cho nhãn dữ liệu là chưa có cơ sở vì trong mẫu 40 episode lỗi của v2, nguyên nhân từ mô hình (`MDL`) chiếm `21/40` (`52,5%`), cảm biến (`SNS`) chiếm `11/40` (`27,5%`), lỗi nhãn (`LBL`) chỉ chiếm `7/40` (`17,5%`) và quy trình (`PRC`) chiếm `1/40` (`2,5%`), nên nhóm quyết định **Rework** mô hình v2 trước khi phát hành.

## Suy giảm recall và phân loại nguyên nhân

Recall gộp v1 = `83,4%` (`5683/6816`), v2 = `79,8%` (`5438/6816`). Chênh lệch = `-3,6` điểm phần trăm (Precision: `96,8%` `[5683/5869]` → `95,9%` `[5438/5673]`; IDSW: `49 → 94`; Frag: `207 → 225`).

| Nguyên nhân | Số episode trong mẫu v2 | Số đã phân loại dùng làm mẫu số |
| --- | --- | --- |
| MDL | 21 (`14 id, 4 miss, 2 size, 1 cls`) | 40 |
| LBL | 7 (`4 id, 1 fp, 1 miss, 1 yaw`) | 40 |
| SNS | 11 (`9 miss, 2 id`) | 40 |
| PRC | 1 (`1 miss`) | 40 |

**Giới hạn suy diễn:** Chưa đủ chứng cứ để quy phần trăm chênh lệch recall gộp từ v1 sang v2 cho từng nguyên nhân gốc, vì mẫu 40 episode được chọn ưu tiên tối đa `24` episode lỗi cấu trúc (`id`, `cls`, `yaw`, `size`) trước khi lấy `miss`/`fp` dài `≥ 3` frame nên chỉ mô tả cấu trúc lỗi của v2. Để quy phần suy giảm chính xác cần so sánh từng cặp hộp nhãn `TP ở v1 → FN ở v2` tại cùng frame trên toàn bộ 5 sequence và lấy mẫu ngẫu nhiên phân tầng trên tập hộp suy giảm đó.

## Căn cứ sửa nhãn

Nhóm đã nộp `10/30` thao tác sửa nhãn có bằng chứng LiDAR trong `ket-qua/fixes.csv` (không sửa theo hộp dự đoán v2):
- Dòng 1 (`split`, `sequence_05`): Tách track nhãn tại frame `39` khi đối tượng có dấu hiệu nhảy/tách đoạn bất thường trên quỹ đạo.
- Dòng 2–4, 10 (`delete_label`, `sequence_01, 03, 04, 05`): Xóa các hộp nhãn thừa ("nhãn ma") không có điểm LiDAR (`0` điểm trong hộp) ở cự ly gần/trung bình dù không bị che khuất.
- Dòng 5–9 (`set_yaw`, `sequence_01`): Chuẩn hóa lại góc hướng `yaw` (`1,57 rad`) cho 5 frame liên tiếp (`f0–f4`) bị lật hướng so với hướng di chuyển thực của cụm điểm LiDAR trên track.
- Các lỗi `LBL` ngoài 6 lệnh sửa (như thiếu hộp nhãn trên vật thể có thật gây `fp` kéo dài, hoặc hộp to nhỏ bất thường cần đo lại toàn bộ) được ghi vào khuyến nghị cho đội nhãn. *(Phần chất lượng nhãn khôi phục sẽ cập nhật sau khi Coach trả kết quả chấm `fixes.csv`).*

## Phát hiện

| # | Nguyên nhân gốc | Bằng chứng (số) | Khuyến nghị | Ưu tiên |
| --- | --- | --- | --- | --- |
| 1 | `MDL` (Detector yếu ở Class 5 & Tracker hay đổi ID) | `21/40` (`52,5%`) mẫu thuộc `MDL` (`14` ca `id`, `4` ca `miss`); Recall Class 5 tụt từ `84,5%` (`441/522`) xuống `44,3%` (`231/522`, `-40,2` điểm %); `IDSW` tăng `49 → 94` | Huấn luyện/tinh chỉnh lại detector cho Class 5 và rà soát logic liên kết ID của tracker v2 trước khi phát hành | **Cao (P0)** |
| 2 | `LBL` (Nhãn rỗng, lật hướng & thiếu nhãn) | `7/40` (`17,5%`) mẫu thuộc `LBL`; đã sửa `10` thao tác trong `fixes.csv` (`4` `delete_label`, `5` `set_yaw`, `1` `split`), còn ca thiếu hộp nhãn (`fp` dài) không sửa được bằng công cụ | Chạy QC tự động kiểm tra hộp `0` điểm LiDAR, nhảy `yaw`/`size` theo track và bổ sung nhãn thiếu trên CVAT | **Trung bình (P1)** |
| 3 | `SNS` & `PRC` (Thưa điểm tầm xa & khoảng đứt dữ liệu) | `11/40` (`27,5%`) thuộc `SNS` (`9` ca `miss` ở xa/bị che); `1/40` thuộc `PRC` gần khoảng đứt `ego = null` ở `sequence_02`–`05` | Đối chiếu Camera–LiDAR ở cự ly `≥ 30 m` và tách báo cáo chỉ số riêng cho vùng quanh khoảng đứt dữ liệu | **Thấp (P2)** |

## Recall có trọng số theo class

Chọn trọng số dương `2` cho **Class 4 và Class 5** (nhóm đối tượng kích thước nhỏ / nhạy cảm an toàn và có mẫu ít hơn, dễ bị che lấp bởi chỉ số gộp) và `1` cho **Class 1, 2, 3**. Dùng cùng bộ trọng số này cho cả v1 và v2 (khớp BEV IoU `≥ 0,3`, class-agnostic).

| Phiên bản | Tổng trọng số hộp nhãn đã khớp | Tổng trọng số mọi hộp nhãn | Recall có trọng số |
| --- | --- | --- | --- |
| v1 | `7231` | `8658` | `83,5%` |
| v2 | `6762` | `8658` | `78,1%` |

So với recall thường (`-3,6` điểm %: `83,4% → 79,8%`), **recall có trọng số giảm mạnh hơn (`-5,4` điểm %: `83,5% → 78,1%`)** do v2 sụt giảm nghiêm trọng ở Class 5 (`-40,2` điểm %). Số lần đổi ID (`IDSW`) báo riêng tăng từ **`49` lần (v1) lên `94` lần (v2)** (`+45` lần đổi ID).

## Quyết định: Rework — điều kiện: Sửa lỗi mô hình v2 (Class 5, IDSW) và QC bổ sung nhãn thiếu trước khi phát hành

Chi tiết trong `ket-qua/decision.md`.
