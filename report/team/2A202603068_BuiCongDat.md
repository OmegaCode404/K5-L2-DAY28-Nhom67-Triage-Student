# Báo cáo cá nhân · Day 28

- **MSSV:** 2A202603068
- **Họ và tên:** Bùi Công Đạt
- **Mã nhóm và vai trò:** `NHOM67` — P4 (Trưởng báo cáo & quyết định)

## Việc đã thực hiện

- **Chặng T4 (Phân loại mẫu 40 episode):**
  - Trực tiếp phân loại 8 episode được phân công (`#25` đến `#32`) trên trình xem BEV và đồ thị điểm LiDAR của `error_triage.html`, xuất bản riêng kèm đầy đủ bằng chứng số đóng góp vào [`ket-qua/triage.json`](../../ket-qua/triage.json).
- **Chặng T6 (Tổng hợp báo cáo nhóm & quyết định):**
  - Tổng hợp số liệu tái lập từ [`ket-qua/metrics_repro.md`](../../ket-qua/metrics_repro.md), phân bố nguyên nhân gốc từ [`ket-qua/triage.json`](../../ket-qua/triage.json) và căn cứ sửa nhãn từ [`ket-qua/fixes.csv`](../../ket-qua/fixes.csv) để hoàn thiện báo cáo một trang [`report/team/group_report.md`](group_report.md).
  - Hoàn thiện bảng quyết định Release / Hold / Rework kèm điều kiện đo kiểm cụ thể trong [`ket-qua/decision.md`](../../ket-qua/decision.md).

## Kiểm chứng và điều đã học

- **Kết quả đã kiểm và cách kiểm:**
  - Chạy `python -m evalkit --metrics all --v1` và `python -m evalkit --metrics all` để đối chiếu số liệu tổng hợp: Recall gộp giảm `3,6` điểm phần trăm (`83,4%` `[5683/6816]` ở v1 xuống `79,8%` `[5438/6816]` ở v2); `IDSW` tăng `49 → 94`; Recall có trọng số theo class (trọng số `2` cho Class 4–5, `1` cho Class 1–3) giảm `5,4` điểm phần trăm (`83,5%` `[7231/8658]` xuống `78,1%` `[6762/8658]`).
  - Đối chiếu phân bố mẫu `40/40` episode trong `ket-qua/triage.json`: `MDL = 21/40` (`52,5%`), `SNS = 11/40` (`27,5%`), `LBL = 7/40` (`17,5%`), `PRC = 1/40` (`2,5%`) và `10/30` thao tác trong `ket-qua/fixes.csv`.
- **Điều đã học:**
  - Không thể chỉ nhìn một chỉ số recall gộp duy nhất hay suy diễn tỷ lệ từ mẫu ưu tiên lỗi cấu trúc để quy toàn bộ nguyên nhân suy giảm cho lỗi nhãn; mọi quyết định `Rework` hay `Hold` đều phải gắn với tử số/mẫu số cụ thể, chỉ rõ giới hạn suy diễn và điều kiện kiểm chứng tiếp theo.
