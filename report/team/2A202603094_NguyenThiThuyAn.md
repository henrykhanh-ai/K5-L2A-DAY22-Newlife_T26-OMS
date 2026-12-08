# Báo cáo cá nhân Day 22 OMS

Thành viên: An · MSSV: 2A202603094 · Nhóm: Newlife_T26 · Ca sáng, gói class-a

## Phần việc phụ trách

Task T07 và các batch B05, B06, B11 trong sheet kế hoạch nhóm. Toàn bộ nhãn được vẽ tay bằng Shape trên CVAT local, không dùng AI Tools, SAM hay auto-annotation. Dùng JPEG gốc `d22_waXX.jpg` (960×640), overlap 0, nhãn dán từ `config/cvat_oms_labels.json` và `config/cvat_pose_labels.json`.

| Task CVAT | Ảnh | Loại | Nội dung |
|---|---|---|---|
| #69 `An-OMS` | `wa11`–`wa15` | OMS, sửa từ prelabel | Prelabel 9 box, bản cuối 11 box |
| #70 `An-Pose` | `wa13` | Pose 17 điểm | 1 skeleton, `seat=S3` |
| #71 `An-OMS-indep` | `wa08` | OMS gán độc lập từ ảnh trống | 3 box |
| #72 `An-Pose-indep` | `wa08` | Pose gán độc lập từ ảnh trống | 2 skeleton |

Ngoài ra: làm calibration quiz 5 câu cùng nhóm, review chéo bài của Loan (`wa03`, `wa04`, `wa05`), và trả lời review của Quân trên bài của tôi.

## Đóng góp và kiểm chéo

**Đóng góp (sửa lỗi prelabel trong `wa11`–`wa15`, kiểm trên ảnh):**
- `wa11`: một người bị gán `S1` (không tồn tại trên camera này), đổi sang `S3` theo vị trí hông.
- `wa12`: box `person` `S5` thực ra là thùng carton, đổi thành `item`; bổ sung `belt` cho người bên trái.
- `wa13`: thêm box `person` cho bé ngồi trong ghế trẻ (`S3`, `age=child`, `can_review=true`) để khớp với skeleton pose.
- `wa14`: xóa box `person` trùng (ảnh chỉ có một người), chỉnh `belt`.
- `wa15`: bé ngồi ghế trẻ ở `S5` sửa `age=child`, `can_review=true`; thêm box `child_seat` `S5`.
- Pose `wa13`: 17 điểm theo quy ước ID chẵn = phải ảnh, `seat=S3` trùng box `person`; mũi ID 1 chỉnh nhẹ (~2 px) sau review.
- Gán độc lập `wa08` (OMS và Pose) từ ảnh trống, không mở bản của Quân trước khi cả hai đã export. Kết quả T09: OMS `wa08` khớp bản chính; pose của tôi không bị đảo trái/phải.

**Kiểm chéo cho thành viên khác (review bài Loan, `wa03`–`wa05`):**
- `wa04`, `wa05`: box trẻ thiếu `can_review` (`R_CHILD_REVIEW_FLAG`); `child_seat` cần bật `occluded` theo quy ước nhóm.
- `wa04`: box `person` chưa ôm hết giày bé.
- `wa05`: pose đảo trái/phải cả 4 cặp (6/7, 12/13, 14/15, 16/17); ID 1–5 đều `outside` nên ca có thể ngoài scope (`UNCERTAIN_SCOPE`).
- `wa03`: belt `S3` và `S5` nên là `not_fastened`; ID 4 nên `occluded`; cặp cổ tay 10/11 hợp lệ (tay duỗi chéo) nên `ignored`.

**Một ca đã giải quyết:** `wa12`, box `person` `S5` trong prelabel mang `belt=fastened`, nhưng ảnh cho thấy đó là thùng carton, nên không thể là người có dây. Tôi đổi nhãn thành `item` (`seat=S5`). Ca này checker không tự báo, phải nhìn ảnh.

**Phản hồi từ review của Quân:** `wa13` item `S5` lệch IoU 0.83 giữa bản của tôi và bản độc lập của Khánh. Quân và tôi kiểm lại đáy túi trên ảnh (y≈497) và chốt giữ box của tôi. Các mục `wa08` thuộc bản độc lập (không nộp) nên tôi chỉ ghi nhận, không sửa trên CVAT để giữ tính độc lập.

## Bằng chứng

- Task CVAT: #69, #70, #71, #72 trên CVAT local.
- Export: `An_OMS_before.xml`, `An_Pose_before.xml`, `An_OMS_indep.xml`, `An_Pose_indep.xml`, `An_OMS_after.xml`, `An_Pose_after.xml`.
- Checker (`reports/before/issues.csv`): `R_PENDING` `d22_wa13.jpg` (`a227a59d85cedf62-b1`) và `d22_wa15.jpg` (`74ee075b719f8332-b3`); cả hai là bé trong ghế trẻ, giữ `can_review=true`.
- `pose_side_check.csv`: pose của tôi (`wa13`, `wa08` `S3` và `S5`) đều OK, không bị đảo.
- `disagreements_oms.csv`: `wa11` (bản độc lập của Loan đảo seat, bản của tôi đúng), `wa13` item (IoU 0.83).
- `qc/review_log.csv`: các dòng review của tôi trên bài Loan và trả lời review của Quân.
