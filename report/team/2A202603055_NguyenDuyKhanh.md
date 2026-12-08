# Báo cáo cá nhân Day 22 OMS — Nguyễn Duy Khánh (2A202603055)

## Phần việc phụ trách

- Trưởng nhóm: fork repo, tạo môi trường, cài gói class-a (20 ảnh, 8 ảnh pose), mời thành viên, tách prelabel nhiễu theo người (An wa11–15, Khánh wa16–20), lập kế hoạch và bảng theo dõi nhóm.
- Gán nhãn: sửa OMS d22_wa16–wa20 từ prelabel; Pose d22_wa20; gán độc lập OMS d22_wa13, d22_wa15 và Pose d22_wa13 (làm và export trước khi xem bản của An).
- Tích hợp: gộp export của 4 người thành `exports/before|after/{oms,pose}.xml`, chạy normalize/check/compare, so bản chính với bản độc lập, kiểm bài nộp.

## Đóng góp và kiểm chéo

- Review OMS/Pose của Quân (wa06–10, Pose wa08, wa09) theo vòng review của nhóm: 3 mục ghi `qc/review_log.csv`, cả 3 `fixed` ở bản after — Pose wa08 S3 đảo trái/phải toàn bộ, wa08 S5 một cặp ngược (ID 2, 4), wa09 S5 điểm ID 1 thực ra là tai trái ảnh (đổi thành ID 5, các điểm không thấy chuyển outside). Kiểm lại `Quan_Pose_after.xml`: wa08 S3 7/7, wa08 S5 7/7, wa09 S5 2/2 cặp đúng phía ảnh.
- Ghi thêm 1 mục `confirmed` cho Pose độc lập wa20 của Quân (đảo 7/7 cặp, bản không nộp; bản chính của Khánh đúng).
- Tích hợp T10–T12: gộp 4 vòng review thành 29 dòng review_log, thêm 1 dòng wa10 phát hiện khi tích hợp (item bên phải ảnh gán S3, Quân export lại với S5) → 30 dòng, 0 open, đối chiếu từng bản after với before trước khi đóng mục, chốt loại skeleton wa05 S3 (OUT_OF_SCOPE: không có mốc đầu ID 1–5 theo GUIDELINE Scope), giữ box person OMS.
- Một ca đã giải quyết: `d22_wa20.jpg` là ảnh `pose_required` nhưng prelabel OMS không có person nào cho bé ngồi ghế trẻ em S5. Tôi thêm box person (age=child, can_review=true) và đổi seat skeleton từ S3 sang S5 cho khớp box. Căn cứ: GUIDELINE — seat theo hông; mỗi skeleton phải có box person cùng seat; trẻ phải có can_review.

## Bằng chứng

- Prelabel đã tách: 9 box (wa11–15) và 10 box (wa16–20), normalize đủ 10 ảnh / 19 box.
- Bài gán của Khánh (lượt đầu): OMS wa16–20 13 box + Pose wa20 1 skeleton (S5); độc lập OMS wa13, wa15 6 box + Pose wa13 1 skeleton (S3). Checker: 0 ERROR, REVIEW chỉ là `R_PENDING` (can_review đã bật cho trẻ).
- Ca đã xử lý trên bài mình: prelabel wa20 thiếu người trẻ ngồi ghế S5 (ảnh `pose_required` nhưng OMS không có person) → thêm box person child + can_review, đổi seat skeleton từ S3 sang S5 cho khớp box.
- Before (`reports/before/issues.csv`): 20 ảnh, 41 box, 10 skeleton, 0 ERROR, 8 REVIEW (6 `R_PENDING`, 2 `R_CHILD_REVIEW_FLAG` ở wa04, wa05).
- After (`reports/after/issues.csv`): 20 ảnh, 41 box, 9 skeleton, 0 ERROR, 8 REVIEW (đều `R_PENDING` can_review của trẻ, 8/8 có reviewer xác nhận — `reports/after/r_pending_evidence.csv`). So sánh: `reports/compare/compare.json`.
- Bất đồng chính–độc lập (`reports/before/disagreements_oms.csv`, `disagreements_pose.csv`): wa11 seat/age, wa13 item IoU 0.83, wa17 belt; Pose đảo trái/phải ở bản độc lập wa20 — đều đã phân xử trong review_log.
- `verify-submission`: PASS sau khi đủ 4 báo cáo cá nhân và `qc/qc_form.csv`.
