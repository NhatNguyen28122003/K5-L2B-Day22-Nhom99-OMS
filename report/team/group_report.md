# Báo cáo nhóm Day 22 OMS

**Nhóm 99 · L2B · Ca chiều (`class-b`) · Gói `class-b-student`**

## Seat map và bộ dữ liệu

- **Bộ ảnh:** 20 ảnh bài làm `d22_wb01.jpg`–`d22_wb20.jpg`, cài bằng `install-pack` từ gói `class-b-student`. SHA-256 của 20 ảnh đã được kiểm, giữ nguyên `qc/pack_manifest.jsonl`. Pose làm trên 8 ảnh có `pose_required=true`: wb01, wb03, wb04, wb05, wb08, wb09, wb13, wb20.
- **Seat map:** `config/seat_maps/zoe_rear.json`, camera hàng sau Renault Zoe.
  - S1 và S2 là `not_present`, không gán.
  - S3 là ghế bên trái ảnh, S5 là ghế bên phải ảnh.
  - S4 hợp lệ khi hông nằm giữa băng sau, nhưng trong bộ ảnh của ca không có ai ngồi giữa.
  - Ghế được xác định theo vị trí hông, không theo đầu hay tay.
  - Bản cuối chỉ dùng S3 và S5, checker báo 0 `E_SEAT_LAYOUT`.
- **Giấy phép:** ảnh là cảnh tổng hợp từ SVIRO (DFKI, WACV 2020), giấy phép **CC BY-NC-SA 4.0**. Ảnh chỉ dùng cho học tập, không thương mại, và JPEG của lớp không đưa lên fork. Xem `data/licenses/SVIRO.md`.
- **Calibration:** cả nhóm xem `d22_c01`–`c04` trước khi gán để thống nhất các quy ước:
  - Ghế trẻ em trống vẫn gán `child_seat`.
  - Trẻ trên ghế trẻ em gán `age=child` và bật `can_review`.
  - Chỉ gán `belt=fastened` khi thấy dây chéo vai–hông.

## Before/after và ca khó

| | `reports/before` | `reports/after` |
|---|---:|---:|
| Số ảnh OMS | 20 | 20 |
| Số box | 40 | 41 |
| Số skeleton | 9 | 10 |
| ERROR | 0 | 0 |
| `R_CHILD_REVIEW_FLAG` | 2 | 0 |
| `R_PENDING` (box trẻ có `can_review`) | 6 | 8 |

**Gán độc lập lần hai.** Trần Đức Kỳ gán lại OMS trên wb08, wb11, wb13, wb15, wb17 và pose trên wb08, wb13, wb20. Người gán lần hai không xem bản của người gán lần đầu. Reviewer đối chiếu hai bản trên ảnh gốc và trên bản đã tăng sáng, chỉ dùng để nhìn. Kết quả:

- **wb11 (OMS) và wb20 (pose):** hai bản gần như trùng nhau. Box OMS wb11 lệch dưới 5 px. Pose wb20 chỉ khác ở điểm 4 (`outside` và `occluded`), điểm 12 (`occluded` và `visible`) và điểm 7 (lệch khoảng 21 px).
- **wb08 (pose):** bản độc lập gán ngược `seat` (bé S5, người lớn S3), mâu thuẫn với box OMS. Bản cuối giữ pose của Nguyễn Ngọc Đồng (`845c2db7baf30990-p1` S3, `-p2` S5).
- **wb08 (belt):** bé S3 (`845c2db7baf30990-b1`) được một người gán `unknown`, người kia gán `not_fastened`. Thân bé nhìn rõ và không có dây chéo, nên chốt `not_fastened`.
- **wb13 (OMS):** box bé S3 (`b3c031e8f6ed0651-b2`) của bản độc lập gần trùng box ghế sơ sinh. Giữ box của bản chính và kéo cạnh dưới xuống 580 cho ôm đủ đầu bé.
- **wb15 và wb17:** box trẻ của bản chính rộng hơn người. Đã chỉnh `xbr` từ 832 về 811 (wb15) và `ytl` từ 269 về 284 (wb17).

**Lỗi reviewer tự phát hiện.** Checker không báo thiếu box, nên reviewer soát bằng mắt cả 20 ảnh:

- **wb18:** thiếu `child_seat` S5 (`7056a4b8651142f5-b1`). Prelabel có box này nhưng bị xóa ở lượt đầu. Ảnh rất tối, chỉ khi tăng sáng mới thấy ghế. Đã thêm lại.
- **wb15, wb20:** box trẻ chưa bật `can_review`. Đã bật, `R_CHILD_REVIEW_FLAG` về 0.
- **wb09:** người lớn S5 có `belt=unknown` dù vùng vai–hông nhìn rõ. Đổi thành `not_fastened`.

**Prelabel cố ý có lỗi**, đã được sửa ở lượt gán đầu:

| Ảnh | Lỗi trong prelabel | Đã sửa thành |
|---|---|---|
| wb11 | Ghế S1, thiếu người S5 | S3, thêm người S5 |
| wb12 | `person` cho thùng carton | `item` |
| wb16 | `person` cho túi | `item` |
| wb19 | `person` cho túi | `item` |
| wb14 | Box người trùng lặp | Xóa box thừa |

**Pose và điều kiện scope.**
- **wb13:** lượt gán đầu chưa có skeleton. Bản bổ sung chỉ có 5 điểm `visible`, dưới ngưỡng 6 điểm, vì nhiều điểm bị đánh `occluded` trong ảnh tối. Bản độc lập có 16 điểm `visible` và vị trí khớp với bản bổ sung. Trên ảnh tăng sáng, các điểm định vị được, nên bản cuối dùng skeleton này (`b3c031e8f6ed0651-p1`, S3).
- **wb01:** skeleton S3 có đúng 6 điểm `visible`, và mốc đầu (ID 1–4) là `occluded`, nên vẫn đủ scope.
- Không còn ca `UNCERTAIN_SCOPE`.
- Mỗi skeleton đều có box `person` cùng ảnh, cùng ghế (10/10).

## QC và quyết định bàn giao

- **Phiếu QC:** [`qc/qc_form.csv`](../../qc/qc_form.csv). Cả 8 mục là `yes`.
- **Review log:** [`qc/review_log.csv`](../../qc/review_log.csv), 23 dòng:
  - 13 dòng `fixed`, 2 dòng `confirmed`
  - 8 dòng `ignored`: `R_PENDING` trên box trẻ, đúng guideline
  - Không còn dòng `open`

**Đề xuất: Release.**

Căn cứ:
- Bản cuối có 0 ERROR, mọi bất đồng giữa hai lượt gán đã có quyết định, không bỏ sót trẻ và không có trẻ bị gán thành người lớn.
- Không có kiểu lỗi nào lặp từ 3 lần trở lên trong bản cuối.
- Phiếu QC đạt cả 8 mục, review log không còn mục `open`.

Ở vòng kiểm cuối, reviewer phát hiện 5 `child_seat` có trẻ ngồi bên trong vẫn để `occluded=0`: wb13 S3, wb15 S5, wb17 S3, wb18 S3, wb20 S5. Lúc đó nhóm đề xuất Hold. Nguyễn Quốc Hưng đã sửa trong CVAT và export lại; tọa độ box không đổi. Reviewer gộp lại `exports/after/oms.xml` và chạy lại checker: vẫn 0 ERROR.

Tỷ lệ lỗi box chính thức do Coach tính theo gold của ca.

## Phân công và lệnh chạy lại

Danh sách thành viên ở [TEAM.md](../../TEAM.md).

| Vai trò | Thành viên | Việc |
|---|---|---|
| A | Đặng Thu Thúy | OMS wb01–wb05, pose wb01, wb03, wb04, wb05 |
| B | Nguyễn Ngọc Đồng | OMS wb06–wb10, pose wb08, wb09, wb13, wb20 |
| C | Nguyễn Quốc Hưng | Sửa prelabel OMS wb11–wb20 |
| D | Trần Đức Kỳ | Gán độc lập lần hai: OMS wb08, wb11, wb13, wb15, wb17; pose wb08, wb13, wb20 |
| E | Nguyễn Văn Nhất | Reviewer: đối chiếu hai lượt gán, phiếu QC, review log, chạy checker, đề xuất bàn giao |

Lệnh chạy lại, từ gốc repo, trong môi trường `.venv`:

```text
python -m oms_lab install-pack --pack "../class-b-student"
python -m oms_lab normalize --input exports/before --manifest work/images.jsonl --out work/before
python -m oms_lab check --input work/before --out reports/before --config config/lab.yaml
python -m oms_lab normalize --input exports/after --manifest work/images.jsonl --out work/after
python -m oms_lab check --input work/after --out reports/after --config config/lab.yaml
python -m oms_lab compare --before reports/before --after reports/after --out reports/compare
python -m oms_lab strip-metadata
python -m oms_lab verify-submission
```
