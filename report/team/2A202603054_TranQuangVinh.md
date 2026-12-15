# Báo cáo cá nhân · Day 28

- **MSSV:** 2A202603054
- **Họ và tên:** Trần Quang Vinh
- **Mã nhóm và vai trò:** `NHOM67` · P5 (Điều phối, phụ trách thêm phần cắt lát, rà chéo sửa nhãn và slide)

## Việc đã thực hiện

- **T1 (0–10′):** Điền [`TEAM.md`](../../TEAM.md) với 5 thành viên, vai trò và mã nhóm `NHOM67`. Chạy `python check_setup.py` và nhận kết quả "Sẵn sàng.".
- **T3 (30–45′), đỡ cho P1:** Viết [`ket-qua/slices.md`](../../ket-qua/slices.md). File có 4 lát bắt buộc (khoảng cách, class, < 8 điểm LiDAR, gần khoảng đứt dữ liệu) và các lát tự chọn (class 5 × điểm và khoảng cách, seq03 f22–30, 4 khối mất cung điểm). Ô nào cũng ghi a/b cho cả v1 và v2. Có so sánh trên cùng hộp và cùng frame giữa v1 và v2, và phân tích theo thời gian để tìm khối lỗi.
- **T4 (45–90′):** Phân loại 8 episode được giao và phản biện chéo 5 episode của người khác, gửi P2 hợp nhất.
- **T5 (90–110′), đỡ cho P3:** Rà chéo cả 10 thao tác trong `fixes.csv` bằng `support.csv`, đám mây điểm BEV và chuyển động đã bù ego. Viết mục "Căn cứ sửa nhãn" gửi P4. Kết quả rà: 9/10 thao tác có căn cứ rõ, 1/10 tin cậy trung bình (xóa L1212 nằm trong cung mất điểm). Ghi thêm các lỗi tách, gộp và trùng còn sót thành khuyến nghị.
- **T6 (110–135′), đỡ cho P4:** Đối chiếu `report/team/group_report.md` và `ket-qua/decision.md` của P4 với số đo. Báo P4 một chỗ sai: dòng 2–4 của `fixes.csv` là xóa nhãn trùng có 62–1040 điểm, không phải "nhãn ma 0 điểm". Bổ sung số so cùng hộp v1 → v2 (245 so với 0) cho phần giới hạn. Thiết kế 5 slide [`ket-qua/present.pdf`](../../ket-qua/present.pdf) chỉ dùng bảng số tổng hợp, không dán ảnh BEV hay bản đồ nhiệt. Slide 2 dùng đúng bộ trọng số của báo cáo nhóm (2/1: 83,5% → 78,1%) và ghi thêm bộ 3/2/1 của P1 làm phép kiểm độ nhạy (83,6% → 76,2%). Slide 5 theo đúng 3 quyết định trong `decision.md`. Đồng trình bày và trả lời chất vấn ở T7.
- **Mốc Git (phút 110 và 135):** Kiểm `git status`. Kiểm tag `fixes-d28` trỏ đúng commit `d597730` và `fixes.csv` trong cây làm việc trùng với bản ở tag. Tạo và push tag `nop-d28` sau commit cuối.
- **Phần cộng:** [`ket-qua/cvat_features.md`](../../ket-qua/cvat_features.md) có 6 tính năng, mỗi tính năng gắn với seq, track hoặc episode cụ thể, kèm số và cách đo trước/sau.

## Kiểm chứng và điều đã học

- **Kết quả đã kiểm:** Toàn bộ phần chênh recall v1 → v2 (5683 → 5438, tức −245 hộp) là hộp v1 khớp mà v2 sót. Không có hộp nào ngược lại (0 hộp). 210/245 hộp là class 5 và 243/245 có ≥ 8 điểm LiDAR.
- **Cách kiểm:** Chạy `match_all` cho cả hai bản trên cùng 6816 hộp nhãn và so từng hộp. Tổng 245 − 0 khớp đúng mức chênh TP mà `python -m evalkit --metrics all [--v1]` báo.
- **Điều đã học 1:** Chỉ nhìn recall gộp (−3,6 điểm) thì dễ tin là "giảm nhẹ, do nhãn". Cắt theo class mới thấy người đi bộ giảm từ 84,5% (441/522) xuống 44,3% (231/522), trong khi class 1–4 chỉ giảm 0,6 điểm. Lỗi nhãn làm cả hai bản cùng sót, nên không tạo ra chênh lệch giữa hai bản.
- **Điều đã học 2:** Một lát cố định có thể dẫn tới kết luận sai. Lát "±2 frame quanh khoảng đứt" cho recall cao hơn phần còn lại (89,9% so với 80,5%). Đọc theo từng frame thì thấy ở seq03 có 9 frame nhãn lệch +1 frame sau khoảng đứt k = 21: dịch nhãn một frame thì khớp được 110/118 hộp, giữ nguyên chỉ 9/118.
- **Điều đã học 3:** Khi rà chéo phải xét cả track lân cận. Ban đầu tôi nghĩ xóa L1404 ở f56–59 là xóa nhầm vật thật, vì ở các frame này nó không còn trùng L1385. Kiểm thêm thì thấy L1434 trùng L1404 ở đúng 4 frame đó (IoU 0,91–0,93), nên thao tác của P3 là đúng.
- **Dùng công cụ AI:** Chỉ trên số liệu tổng hợp, không đưa gói dữ liệu hay ảnh lên công cụ ngoài. Mọi số trong `slices.md` được kiểm lại bằng cách chạy lại script trên `student_pack` và đối chiếu tổng với `metrics_repro.md` (5683/6816 và 5438/6816).
