# Báo cáo cá nhân Day 22 OMS — Lê Ngọc Bích Loan (2A202603070), Data Quality Lead

## Phần việc phụ trách

- Gán nhãn thủ công trên CVAT local của chính mình: OMS wa01–wa05 (main), Pose wa01/wa03/wa04/wa05 (main), OMS độc lập wa11. Không dùng model hay prelabel; Claude chỉ hỗ trợ chạy checker, so sánh XML và soạn tài liệu, không xem ảnh và không sửa annotation.
- Calibration (T03), QC cuối (T13) và hỗ trợ tích hợp after (T12) cho nhóm.
- Cross review: Loan review Khánh (OMS wa16–wa20, Pose wa20); An review Loan.

## Đóng góp và kiểm chéo

- Review Khánh: 5/5 ảnh OMS, 1/1 ảnh Pose, 13/13 box đạt, 1/1 skeleton đạt, không thiếu/thừa đối tượng. 3 dòng R_PENDING (wa17, wa18, wa20: trẻ, can_review phù hợp) ghi `confirmed`.
- Nhận review của An (12 mục, 10 open, 2 ignored). Bản OMS after (Job 45) đã áp dụng đủ 7/7 thay đổi: belt wa03 S3 và S5 → not_fastened; wa04 mở rộng box person và bật occluded cho child_seat; wa05 bật occluded cho child_seat; can_review=true cho person trẻ wa04, wa05. Checker chính thức: 0 ERROR, 2 REVIEW (R_PENDING).
- Pose after: sửa đảo trái/phải theo quy ước ảnh; theo quyết định của Khánh, skeleton wa05 S3 bị loại vì OUT_OF_SCOPE (6 visible nhưng ID 1–5 đều outside), giữ frame wa05 và box person OMS. Kết quả: 4 ảnh, 4 skeleton, 68 keypoint, checker 0 ERROR, 0 REVIEW.
- Sự cố calibration vẫn OPEN (xem trên), tách khỏi T11. Ca đã giải quyết: wa05 S3 — ghi nhận lý do ngoài scope vào review_log (status fixed) sau quyết định của Khánh.
- Ghi chú trung thực: kết quả checker và so sánh XML chỉ là kiểm hình thức, không phải điểm gold của Coach; nhóm không có gold nên không báo điểm hay accuracy.
- Sự cố calibration: ảnh calibration từng bị đưa qua công cụ AI ngoài quy định; đã khai báo cho nhóm, loại nội dung suy ra từ ảnh khỏi tài liệu, sự cố vẫn mở chờ Khánh/Coach.

## Bằng chứng

- XML: Loan_OMS_before (SHA 7e5ea30f…4cb9), Loan_Pose_before (fa768366…5c18), Loan_OMS_indep (1ce45270…a91f6f), Loan_OMS_after (472189df…23ce), Loan_Pose_after (dd3823c6…75f6).
- Bảng xử lý review của An: T11_An_review_table.md; báo cáo review Khánh: T10_review_Khanh_report.md; review_log: dòng wa05 (fixed), 3 dòng confirmed wa17/wa18/wa20.
- Các thay đổi hình học ngoài review của An (Pose wa01 ID14/15, wa03 ID4/ID10/11, wa03 S5 ID14/15) Loan đã kiểm tra lại trên CVAT: "đúng, giữ nguyên" (OMS wa04, wa05; Pose wa03 S3 ID4, ID10/11; wa01 S3 ID14/15; wa03 S5 ID14/15). Các thay đổi này không cần khôi phục tọa độ before.
- Trạng thái: Loan đã gửi hai XML after cho Khánh để tích hợp T12; T11 chờ Khánh nghiệm thu. Phiếu QC cuối (T13) sẽ điền sau khi nhận bản tích hợp.
- wa05 OUT_OF_SCOPE: skeleton wa05 S3 có 6 điểm visible nhưng không có mốc đầu ID1–5 visible/occluded, không đạt điều kiện Scope của GUIDELINE. An xác nhận không đủ căn cứ đặt mốc đầu do ảnh tối. Theo quyết định của Khánh, skeleton bị loại khỏi Pose after; frame wa05 và person box OMS được giữ nguyên.
- wa01 S3 ID14/15: Sau khi kiểm tra lại ảnh wa01, hai khớp gối ID14 và ID15 của S3 nằm ngoài khung hình ở mép dưới ảnh. Vì vậy trạng thái outside phản ánh đúng phạm vi quan sát, thay vì giữ visible. Đây là thay đổi ngoài các mục review của An, đã được Loan kiểm tra lại.
- T12 (Loan tự kiểm lại gói của Khánh): OMS before/after 20 ảnh, 41 box (person 20, child_seat 15, item 6); Pose before 8 ảnh, 10 skeleton; Pose after 8 ảnh, 9 skeleton; checker after 0 ERROR, 8 REVIEW (đều R_PENDING can_review của trẻ, đủ bằng chứng trong review_log); review_log 30 dòng (16 fixed, 11 confirmed, 3 ignored, 0 open; dòng 30 là wa10 item S3→S5 phát hiện khi tích hợp). OMS wa01–05 trong bản tích hợp giống hệt Loan_OMS_after.xml.

## T13 — Phiếu QC cuối và quyết định bàn giao
- Phiếu QC (`qc/qc_form.csv`) đủ 8/8 mục, đều yes: câu 4 và 8 theo bằng chứng của checker và XML; câu 1, 2, 3, 5, 6, 7 dựa trên quan sát trực tiếp của Loan ở wa01–wa10 và wa16–wa20 (cộng wa12, wa13), và tổng hợp từ review của Quân ở wa11–wa15. Phạm vi bằng chứng từng câu được ghi trong cột evidence.
- Kết quả checker after: 0 ERROR, 8 REVIEW (đều R_PENDING can_review của trẻ ở wa04, wa05, wa08, wa13, wa15, wa17, wa18, wa20), cả 8 đã có reviewer xác nhận. review_log 30/30 dòng đã đóng (16 fixed, 11 confirmed, 3 ignored, 0 open). strip-metadata thành công; verify-submission PASS sau khi đủ hồ sơ cả nhóm (Khánh chạy lại sau bản sửa wa10).
- Đề xuất quyết định: **Release (có điều kiện)**. Căn cứ: 0 ERROR, mọi R_PENDING và review_log đã đóng, phiếu QC 8/8 yes có bằng chứng, hai lượt gán độc lập đã đối chiếu và xử lý. Giới hạn: nhóm không có gold của Coach nên không tính được tỷ lệ lỗi box hay độ chính xác thuộc tính theo RUBRIC; quyết định cuối thuộc Coach, và nếu Coach thấy hồ sơ thiếu bằng chứng thì chuyển Hold.
- Bài học: gán seat theo hông và belt 3 mức cần chốt từ calibration; Pose phải gán ID theo phía ảnh (lỗi đảo trái/phải xuất hiện ở wa05 và bản độc lập wa20); child_seat có trẻ cần bật occluded.
- Hạn chế và vấn đề còn mở: quy tắc seat ±0.04, belt và child_seat là quy ước nhóm, chưa được Coach xác nhận; QC câu 1–7 cho wa11–wa15 dựa trên review của Quân; kết quả tự kiểm không phải điểm gold; sự cố calibration (ảnh calibration từng bị đưa qua công cụ AI) vẫn OPEN, chưa được xử lý.
