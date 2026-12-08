# Báo cáo cá nhân Day 22 OMS

## Phần việc phụ trách

- Gán lượt đầu: OMS `wa06–wa10`, Pose `wa08–wa09` (T06). Gán độc lập: OMS `wa17`, Pose `wa20`.
- Tạo bốn task CVAT, hướng dẫn nhóm tạo task (T04), điều phối sửa sau review (T11).
- Review chéo bản của An (Quân review An); QC các lô B05, B06, B09, B12.

## Đóng góp và kiểm chéo

- Xuất `Quan_OMS_before/indep` và `Quan_Pose_before/indep`, sau review xuất `Quan_OMS_after` và `Quan_Pose_after`. Checker: 0 ERROR cả hai bản after.
- Kiểm chéo An: đối chiếu 4 file (OMS wa11–15, Pose wa13, indep wa08) với ảnh gốc. Box OMS và belt đạt; 4 điểm nhỏ ghi trong `qc/review_log.csv` (hông wa08 sát ranh giới S4/S5, cổ tay ID 10, mép `child_seat`, mũi/mắt wa13), đã đóng sau khi An trả lời: 2 fixed, 1 confirmed, 1 ignored.
- QC thêm: chốt `can_review` cho trẻ wa08, wa13, wa15 (đều ngồi ghế trẻ em); chốt belt wa17 là `not_fastened`; wa11 bản An đúng, bản độc lập đảo seat.
- Ca tôi đã giải quyết: Pose `wa08` skeleton S3 bị đảo trái/phải ảnh (6/6 cặp ngược). Tôi gán lại theo quy ước ID chẵn = bên phải ảnh; bản after có 0 cặp ngược. Pose độc lập `wa20` cũng bị đảo, đã ghi nhận, bản đó không nộp.

## Bằng chứng

- `work/inbox/after/Quan_OMS_after.xml` (export lại sau khi sửa seat item thứ hai wa10 S3→S5, item nằm bên phải ảnh): 5 ảnh, 9 box, 0 ERROR, 1 REVIEW (`R_PENDING`, `wa08`, đã xác nhận trẻ).
- `work/inbox/after/Quan_Pose_after.xml`: 2 ảnh, 3 skeleton, 0 ERROR, không cặp trái/phải nào ngược.
- `qc/review_log.csv` (các dòng reviewer Quân/Khánh): 12 dòng (ảnh wa08, wa11, wa13, wa15, wa17, wa20).
- Bản trước: `work/inbox/before/Quan_*_before.xml`, `Quan_*_indep.xml`.

Lệnh chạy lại:

```text
.venv\Scripts\python.exe -m oms_lab normalize --input work/inbox/after/Quan_OMS_after.xml --manifest work/images.jsonl --out work/quan_oms_after
.venv\Scripts\python.exe -m oms_lab check --input work/quan_oms_after --out reports/quan_oms_after --config config/lab.yaml
```
