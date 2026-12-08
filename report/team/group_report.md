# Báo cáo nhóm Day 22 OMS

## Seat map và bộ dữ liệu

- Ca sáng, class-a. Gói `class-a-student`: 20 ảnh bài làm `d22_wa01.jpg`–`d22_wa20.jpg` (960×640), trong đó 8 ảnh cần pose: wa01, wa03, wa04, wa05, wa08, wa09, wa13, wa20. Manifest giữ nguyên tại [qc/pack_manifest.jsonl](../../qc/pack_manifest.jsonl).
- Seat map `config/seat_maps/zoe_rear.json` (Renault Zoe, camera hàng sau): chỉ S3 (trái ảnh), S4 (giữa), S5 (phải ảnh) là `observable`; S1/S2 `not_present`. Seat xác định theo vị trí hông.
- Ảnh SVIRO (DFKI), cảnh tổng hợp, giấy phép CC BY-NC-SA 4.0 — xem [data/licenses/SVIRO.md](../../data/licenses/SVIRO.md). Không commit JPEG lớp, ZIP hay prelabel.
- Prelabel nhiễu chỉ dùng cho wa11–wa20 (An sửa wa11–15, Khánh sửa wa16–20); wa01–wa10 gán từ ảnh trống.
- Công cụ: mỗi người gán trên CVAT local (Docker) của mình, không dùng AI Tools/auto-annotation; export CVAT for images 1.1 không kèm ảnh. Không đưa ảnh lên dịch vụ ngoài.
- Thống nhất calibration: seat theo bệ ghế mà hông đặt lên (không theo đầu, tay, tâm box); hông nằm trong dải mơ hồ ±0.04 của seat map thì chọn seat chứa hông và ghi vào review_log (guideline không quy định thêm; `can_review` chỉ dùng cho ca trẻ em). Belt theo quy tắc chung của guideline cho mọi trường hợp, kể cả ghế trẻ em: fastened khi thấy dây chéo vai–hông, not_fastened khi vùng cần kiểm nhìn rõ mà không có dây, unknown khi thiếu bằng chứng. child_seat (chốt 08/12, theo guideline "box ôm phần nhìn thấy, cờ occluded đúng"): có trẻ ngồi thì box chỉ ôm ghế (chân/giày thò ra thuộc box person) và occluded=1; ghế trống không bị che thì occluded=0.
- Gán độc lập (không xem bản của người thứ nhất cho tới khi cả hai export): OMS wa08 (An), wa11 (Loan), wa13 + wa15 (Khánh), wa17 (Quân); Pose wa08 (An), wa13 (Khánh), wa20 (Quân).

## Before/after và ca khó

| Lượt | Ảnh | Box | Skeleton | ERROR | REVIEW |
|---|---|---|---|---|---|
| Before (`reports/before/issues.csv`) | 20 | 41 | 10 | 0 | 8: 6 `R_PENDING`, 2 `R_CHILD_REVIEW_FLAG` (wa04, wa05) |
| After (`reports/after/issues.csv`) | 20 | 41 | 9 | 0 | 8: đều `R_PENDING` (wa04, 05, 08, 13, 15, 17, 18, 20) |

So sánh: `reports/compare/compare.json`. Checker không bắt được lỗi trái/phải pose hay belt sai, nên phần lớn thay đổi before → after đến từ review chéo (30 dòng `qc/review_log.csv`, 0 open):

- **R_CHILD_REVIEW_FLAG wa04, wa05 (Loan):** bé trong ghế trẻ em chưa bật `can_review`; An phát hiện, Loan bật ở bản after. 8 `R_PENDING` còn lại là cờ trẻ em đúng, mỗi cờ có reviewer xác nhận (`reports/after/r_pending_evidence.csv`).
- **Pose đảo trái/phải:** wa08 S3 (6/6 cặp) và wa08 S5 (1 cặp) bản chính của Quân, wa05 S3 của Loan, bản độc lập wa20 của Quân. Bản after kiểm 0 cặp ngược (`reports/after/pose_side_check.csv`); cặp cổ tay 10/11 ở wa03 S3 là tay duỗi chéo, An xác nhận hợp lệ.
- **Bất đồng chính – độc lập** (`reports/before/disagreements_oms.csv`, ghép IoU 0.5, đạt 0.70/0.85 theo cạnh ngắn; pose ±5 px visible, ±20 px occluded):
  - wa11 (An – Loan indep): seat S3/S5 đảo và age adult/child ở cả hai người; Quân phân xử bản An đúng (trái ảnh S3, phải ảnh S5, đều người lớn).
  - wa13 item S5: IoU 0.83 < 0.85 do mép dưới; giữ box An (đáy túi y≈497).
  - wa17 belt S3: not_fastened (Khánh) – unknown (Quân indep); chốt not_fastened vì thân trẻ nhìn rõ, không có dây chéo.
- **Seat item wa10 (Quân):** item thứ hai nằm bên phải ảnh (tâm x≈0.70) nhưng gán S3 → sửa S5; phát hiện khi tích hợp vì file after chưa được export lại sau khi sửa.
- **Belt wa03 (Loan):** S3 fastened và S5 unknown → not_fastened cả hai sau review của An.
- **Pose ngoài scope:** wa05 S3 có 6 điểm visible nhưng ID 1–5 đều outside (ảnh tối) → `OUT_OF_SCOPE` theo GUIDELINE (không phải `UNCERTAIN_SCOPE`). Loại skeleton khỏi `pose.xml`, giữ box person OMS; ghi review_log và báo cáo của Loan. Không có ca `UNCERTAIN_SCOPE` nào.

## QC và quyết định bàn giao

- Phiếu QC: [qc/qc_form.csv](../../qc/qc_form.csv). Review log: [qc/review_log.csv](../../qc/review_log.csv).
- Phiếu QC 8/8 mục `yes`, có bằng chứng và reviewer (Loan, T13); phạm vi bằng chứng từng câu ghi trong cột evidence.
- `verify-submission`: PASS (định dạng và schema bản cuối).
- Quyết định: **Release** (đề xuất của Data Quality Lead, nhóm thống nhất) — 0 ERROR, mọi REVIEW đã có reviewer xác nhận, review_log đóng hết, phiếu QC đủ bằng chứng. Căn cứ theo [RUBRIC.md](../../RUBRIC.md#release-hold-và-rework).
- Giới hạn: nhóm không có gold nên không báo tỷ lệ lỗi hay độ chính xác; quy ước ±0.04, belt và child_seat occluded là quy ước nhóm, chưa có Coach xác nhận. Nếu Coach thấy hồ sơ thiếu bằng chứng thì chuyển Hold.

## Phân công và lệnh chạy lại

Phân công: [TEAM.md](../../TEAM.md). Mỗi người export từ task CVAT của mình (CVAT for images 1.1, không kèm ảnh); trưởng nhóm gộp theo tên ảnh, không sửa nhãn khi gộp.

```text
python -m oms_lab strip-metadata
python -m oms_lab normalize --input exports/before --manifest work/images.jsonl --out work/before
python -m oms_lab check --input work/before --out reports/before --config config/lab.yaml
python -m oms_lab normalize --input exports/after --manifest work/images.jsonl --out work/after
python -m oms_lab check --input work/after --out reports/after --config config/lab.yaml --fail-on-confirmed-errors
python -m oms_lab compare --before reports/before --after reports/after --out reports/compare
python -m oms_lab verify-submission
```
