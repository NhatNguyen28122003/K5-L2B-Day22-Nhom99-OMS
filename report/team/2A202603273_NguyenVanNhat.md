# Báo cáo cá nhân Day 22 OMS

**Nguyễn Văn Nhất · 2A202603273 · Nhóm 99 · Vai trò E (reviewer, phụ trách QC) · Ca chiều `class-b`**

## Phần việc phụ trách

- **Chuẩn bị:** cài môi trường và gói `class-b-student`, chạy `preflight`. Soạn hướng dẫn nội bộ để cả nhóm thống nhất seat map S3/S5, quy tắc `child_seat` trống, `can_review` cho trẻ, belt và cách đánh ID pose theo phía ảnh.
- **Bản trước review:** gộp bài của bốn thành viên thành `exports/before/oms.xml` (20 ảnh) và `exports/before/pose.xml` (8 ảnh), chạy `normalize` và `check`.
- **Review:** đối chiếu lượt gán đầu với bản gán độc lập của Trần Đức Kỳ trên 5 ảnh OMS (wb08, wb11, wb13, wb15, wb17) và 3 ảnh pose (wb08, wb13, wb20). Soát bằng mắt cả 20 ảnh, vì checker không báo thiếu người hay thiếu ghế.
- **Bản sau review:** gửi danh sách sửa theo từng người, kiểm lại bản đã sửa, chốt `exports/after/`, chạy `compare`.
- **Hồ sơ QC:** điền `qc/qc_form.csv`, `qc/review_log.csv` và `report/team/group_report.md`, đề xuất quyết định bàn giao.

## Đóng góp và kiểm chéo

**Kiểm chéo từng thành viên:**
- **Nguyễn Quốc Hưng (wb11–wb20):**
  - wb18 bị xóa mất `child_seat` S5 có trong prelabel.
  - wb15 và wb20 có box trẻ chưa bật `can_review`.
  - Box trẻ ở wb15 và wb17 rộng hơn người.
  - Phát hiện sau cùng: 5 `child_seat` có trẻ ngồi bên trong vẫn để `occluded=0`.
- **Nguyễn Ngọc Đồng (wb06–wb10, pose):**
  - wb08 và wb09 đang để `belt=unknown` trong khi vùng vai–hông nhìn rõ.
  - Pose wb13 bị thiếu, sau đó bản bổ sung chỉ có 5 điểm `visible`.
- **Trần Đức Kỳ (gán độc lập):**
  - Pose wb08 gán ngược `seat` giữa bé và người lớn.
  - Box trẻ wb13 ôm cả ghế sơ sinh.
- **Đặng Thu Thúy (wb01–wb05):** kiểm seat của skeleton khớp với box và skeleton wb01 vẫn đủ scope (đúng 6 điểm `visible`, mốc đầu `occluded`). Không có lỗi cần sửa.

**Ca tôi đã giải quyết: wb18 thiếu ghế trẻ em.** Ảnh wb18 rất tối. Lượt gán đầu chỉ có ghế sơ sinh S3 và bé, nên checker vẫn báo 0 ERROR. Khi so với prelabel, tôi thấy box `child_seat` S5 `(562,173,915,639)` đã bị xóa. Tôi tăng sáng ảnh bằng gamma 0.45 và autocontrast, chỉ để nhìn, không đưa vào CVAT. Trên ảnh sáng thấy rõ một ghế trẻ em quay mặt về trước ở bên phải. Tôi yêu cầu bổ sung lại. Bản cuối có box `7056a4b8651142f5-b1` `(550,178,843,624)`, số box tăng từ 40 lên 41.

**Ca thứ hai: chọn pose wb13.** Hai bản pose có vị trí điểm khớp nhau nhưng khác cách đánh trạng thái: một bản để 5 điểm `visible`, bản kia 16 điểm. Trên ảnh tăng sáng, đầu, vai, hông và hai cổ chân trắng của bé định vị được. Vì vậy tôi chọn bản có 16 điểm `visible` để skeleton đủ scope, và ghi lý do vào review log.

**Kết quả:** `R_CHILD_REVIEW_FLAG` giảm từ 2 xuống 0. Số skeleton tăng từ 9 lên 10, và 10/10 skeleton có box `person` cùng ghế. Ở vòng kiểm cuối, tôi phát hiện 5 `child_seat` có trẻ ngồi vẫn để `occluded=0` nên tạm đề xuất Hold. Sau khi Hưng sửa và export lại, tôi gộp và kiểm lại bản cuối, rồi chuyển đề xuất sang **Release**.

## Bằng chứng

| Ảnh | Mã nhãn sau normalize | Nội dung |
|---|---|---|
| `d22_wb18.jpg` | `7056a4b8651142f5-b1` | `child_seat` S5 bổ sung sau review |
| `d22_wb15.jpg` | `1d68e48fb28ae4c4-b2` | Trẻ S5: bật `can_review`, `xbr` từ 832 về 811 |
| `d22_wb20.jpg` | `899305b791615060-b3` | Trẻ S5: bật `can_review` |
| `d22_wb13.jpg` | `b3c031e8f6ed0651-b2`, `b3c031e8f6ed0651-p1` | Box trẻ chỉnh `ybr` về 580; skeleton chọn từ bản độc lập |
| `d22_wb08.jpg` | `845c2db7baf30990-b1`, `-p1`, `-p2` | Belt trẻ chốt `not_fastened`; giữ pose có seat đúng |
| `d22_wb09.jpg` | `5adaf6423f2118eb-b2` | Belt người lớn đổi thành `not_fastened` |
| `d22_wb17.jpg` | `6ff1d6acf6ed5832-b2` | Box trẻ chỉnh `ytl` từ 269 về 284 |

**Tệp liên quan:**
- `qc/review_log.csv` (23 dòng)
- `qc/qc_form.csv` (8 mục)
- `reports/before/issues.csv`, `reports/after/issues.csv`, `reports/compare/compare.json`
- Mục "Before/after và ca khó" và "QC và quyết định bàn giao" trong `report/team/group_report.md`

Nguồn: `STUDENT_LAB.md`, `docs/GUIDELINE.md`, `RUBRIC.md` và gói ảnh SVIRO ca chiều. Việc gộp XML, đối chiếu và soạn hồ sơ được thực hiện với hỗ trợ AI. Các quyết định review đều được đối chiếu trên ảnh.
