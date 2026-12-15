# Báo cáo cá nhân · Day 28

- **MSSV:** 2A202603102
- **Họ và tên:** Vũ Minh Châu
- **Mã nhóm và vai trò:** `NHOM67` — P2 (Trưởng phân loại)

## Việc đã thực hiện

- **Chặng T4 (Phân loại nguyên nhân gốc cho mẫu 40 episode):**
  - Xuất danh sách 40 episode mẫu cố định theo mã nhóm `NHOM67` (từ tổng 1.009 episode của bản `v2`, ngưỡng `BEV IoU >= 0,3`) bằng lệnh `python -m evalkit --sample NHOM67` vào [`ket-qua/sample40.json`](../../ket-qua/sample40.json).
  - Trực tiếp phân loại phần episode được giao, đối chiếu số điểm LiDAR, khoảng cách, khoảng đứt dữ liệu và so sánh giữa hai bản `v1` và `v2`; đồng thời hợp nhất, phản biện chéo và chuẩn hóa bằng chứng số cho đủ `40/40` episode vào [`ket-qua/triage.json`](../../ket-qua/triage.json).
  - Bàn giao danh sách các ca lỗi nhãn (`LBL`) cho P3 phục vụ bước sửa nhãn (`ket-qua/fixes.csv`) và bảng thống kê tổng hợp cho P4 hoàn thiện báo cáo nhóm (`report/team/group_report.md`).

## Kiểm chứng và điều đã học

- **Kết quả đã kiểm và cách kiểm:**
  - Chạy kiểm tra tự động đối chiếu [`ket-qua/triage.json`](../../ket-qua/triage.json) với [`ket-qua/sample40.json`](../../ket-qua/sample40.json): xác nhận đủ `40/40` episode khớp đúng thứ tự và mã nhóm `NHOM67`, không trùng lặp, `40/40` mục `evidence` đều có số liệu đo kiểm cụ thể.
  - Kết quả phân bố tổng hợp trên 40 episode mẫu: **MDL = 21**, **SNS = 11**, **LBL = 7**, **PRC = 1**.
- **Điều đã học:**
  - Không thể quy toàn bộ mức suy giảm recall hay tăng IDSW của `v2` cho mô hình chỉ dựa trên chỉ số gộp hoặc loại lỗi (ví dụ cùng là `id` hoặc `miss` nhưng nguyên nhân thực tế tách bạch rõ giữa mô hình `MDL`, vùng 0 điểm LiDAR do cảm biến/che khuất `SNS`, nhãn trùng/lật hướng `LBL`, và lỗi quanh khoảng đứt dữ liệu `PRC`). Việc đối chiếu `v1` vs `v2` kết hợp số điểm LiDAR theo frame giúp tách đúng nguyên nhân gốc và tránh sửa nhãn sai lệch theo dự đoán mô hình.
