# Báo cáo cá nhân · Day 28

- **MSSV:** 2A202603203
- **Họ và tên:** Chu Việt Hùng
- **Mã nhóm và vai trò:** `NHOM67` — P3 (Trưởng sửa nhãn)

## Việc đã thực hiện

- **Chặng T4–T5 (rà ca lỗi nhãn và sửa nhãn):**
  - Rà các episode được giao trong mẫu 40 và đối chiếu các ca có nguyên nhân `LBL` trong [`ket-qua/triage.json`](../../ket-qua/triage.json).
  - Tổng hợp các thao tác sửa nhãn dựa trên bằng chứng LiDAR vào [`ket-qua/fixes.csv`](../../ket-qua/fixes.csv), gồm tách track, xóa nhãn trùng/ảo và sửa hướng nhãn.
  - Nhập lại `fixes.csv` vào `error_triage.html`, kiểm tra các dòng đều báo hợp lệ, sau đó commit và push hồ sơ tại tag `fixes-d28`.

## Kiểm chứng và điều đã học

- **Kết quả đã kiểm và cách kiểm:**
  - `fixes.csv` có **10 thao tác**, dưới giới hạn 30 thao tác; các track và khoảng frame đều tồn tại trong dữ liệu tương ứng.
  - Giao diện `error_triage.html` xác nhận cả 10 dòng hợp lệ. Commit P3 là `d597730` và tag nộp là `fixes-d28`.
- **Điều đã học:**
  - Không nên cố thêm thao tác chỉ để đạt gần giới hạn 30 dòng. Mỗi sửa nhãn phải có căn cứ LiDAR cụ thể; trường hợp thiếu nhãn cần được ghi nhận riêng vì công cụ `fixes.csv` không hỗ trợ tạo nhãn mới.
