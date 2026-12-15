# Báo cáo cá nhân · Day 28

- MSSV: 2A202603134
- Họ và tên: Phạm Công Bằng
- Mã nhóm và vai trò: NHOM67 - P1 (Tái lập số liệu, Recall có trọng số và phân loại mẫu T4)

## Việc đã thực hiện

- T2: chạy `evalkit --metrics all` cho cả v1 và v2, thử thêm `--iou 0.5 --consecutive-idsw`, điền bảng gộp và từng sequence vào `ket-qua/metrics_repro.md`.
- Tính Recall có trọng số theo class (gán 3 cho Pedestrian, 2 cho Cyclist, 1 cho xe) cho v1, v2 và tách riêng IDSW gửi P4 ghép báo cáo nhóm.
- T4: xem 8 episode đầu trong `ket-qua/sample40.json` dựa theo số điểm LiDAR, khoảng cách và `near_gap`.

## Kiểm chứng và điều đã học

Chạy `evalkit` với giao thức BEV IoU >= 0,3 ra khớp số đội mô hình báo: v1 recall 83,4% (5683/6816), IDSW 49; v2 recall 79,8% (5438/6816), IDSW 94. Khi bật `--iou 0.5 --consecutive-idsw`, IDSW tụt còn 27 (v1) và 51 (v2), chứng tỏ nhiều ca đổi ID xảy ra sau khi đứt track chứ không phải ở 2 frame sát nhau.

Tính riêng từng class mới thấy vấn đề nằm ở Pedestrian (mã 5): v1 bắt được 84,5% (441/522) nhưng v2 tụt xuống còn 44,3% (231/522), mất tới 210 hộp trong tổng 245 TP bị hụt. Vì Car chiếm tới 4597/6816 hộp nên nhìn recall gộp 79,8% rất dễ chủ quan, trong khi tính theo trọng số an toàn thì recall v2 rớt từ 83,6% xuống 76,2%.
