# Thành viên và phân công · Day 28

- Tên nhóm: 67
- Mã nhóm dùng cho evalkit và giao diện: NHOM67

| Họ và tên | MSSV | Vai trò | Phần việc |
| --- | --- | --- | --- |
| Phạm Công Bằng | 2A202603134 | P1 · Số liệu và Recall | Tái lập số liệu v1/v2, thử `--iou` và `--consecutive-idsw`, tính recall có trọng số theo class và báo IDSW riêng → `ket-qua/metrics_repro.md` |
| Vũ Minh Châu | 2A202603102 | P2 · Mẫu 40 episode và triage | Xuất và chia mẫu 40 episode; hợp nhất `triage.json` của 5 người, rà trùng, kiểm 40/40 → `ket-qua/sample40.json`, `ket-qua/triage.json` |
| Chu Việt Hùng | 2A202603203 | P3 · Sửa nhãn LBL | Gom ca LBL, sửa nhãn (≤ 30 thao tác) trong `error_triage.html` → `ket-qua/fixes.csv` |
| Bùi Công Đạt | (P4 điền) | P4 · Báo cáo và quyết định | Báo cáo một trang từ số liệu của P1, P2, P3, P5; chốt Release / Hold / Rework; trình bày chính ở T7 → `report/team/group_report.md`, `ket-qua/decision.md` |
| Trần Quang Vinh | 2A202603054 | P5 · Điều phối và việc chia thêm | Điền TEAM.md; cắt lát và phân tích theo thời gian; rà chéo căn cứ LiDAR của `fixes.csv`; 5 slide trình bày; mốc Git và tag; danh sách tính năng CVAT → `TEAM.md`, `ket-qua/slices.md`, `ket-qua/present.pdf`, `ket-qua/cvat_features.md` |

Cả 5 người cùng làm hai việc. Ở T4 (45–90′), mỗi người phân loại 8 episode và phản biện chéo 5 episode của người khác. Ở T6, mỗi người tự viết báo cáo cá nhân `report/team/<MSSV>_<HoTen>.md`. Phút 175–180, mỗi người tự nộp exit ticket.

| Mã | Vai trò | Dẫn chặng | Việc chính |
| --- | --- | --- | --- |
| P1 | Trưởng đánh giá | T2 (10–30′) | Chạy `evalkit`, giữ `metrics_repro.md`; mọi số đều có tử số và mẫu số; tính recall có trọng số theo class |
| P2 | Trưởng phân loại | T4 (45–90′) | Giữ `sample40.json`, `triage.json`; mỗi nguyên nhân gốc có bằng chứng bằng số |
| P3 | Trưởng sửa nhãn | T5 (90–110′) | Giữ `fixes.csv`; mỗi thao tác sửa có bằng chứng LiDAR ghi kèm |
| P4 | Trưởng báo cáo | T6 (110–135′) | Giữ `report/team/group_report.md`, `decision.md`; trình bày chính ở T7 |
| P5 | Điều phối | cả buổi | Giữ giờ, kiểm mốc nộp và tag (`fixes-d28` phút 110, `nop-d28` phút 135), giữ quy tắc bảo mật dữ liệu. Phụ trách T3 (30–45′, `slices.md`), rà chéo T5, slide T6 (`present.pdf`), đồng trình bày và trả lời chất vấn ở T7 |

Mã nhóm `NHOM67` giữ nguyên từ phút 10 đến lúc nộp. `ket-qua/sample40.json` trùng với mẫu mà `error_triage.html` hiện cho cùng mã nhóm. Từng thành viên ghi phần đóng góp và điều đã học vào [mẫu báo cáo cá nhân](templates/individual_report.md).
