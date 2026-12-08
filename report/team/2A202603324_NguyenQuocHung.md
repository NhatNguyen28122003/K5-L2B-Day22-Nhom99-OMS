# Báo cáo cá nhân Day 22 OMS — Nguyễn Quốc Hưng (2A202603324)

Vai: **Người C**, ca chiều (`class-b`), Nhóm 99.

## Phần việc phụ trách

Sửa box và thuộc tính OMS trên 10 ảnh có prelabel: `d22_wb11.jpg`–`d22_wb20.jpg`, tương ứng job 31 (wb11–wb15) và job 32 (wb16–wb20) của task `class-b-Nhom99-OMS`.

Không gán pose: pose trên wb13 và wb20 thuộc người B trên task `class-b-Nhom99-Pose`.

`wb11`, `wb13`, `wb15`, `wb17` có người D gán độc lập lần hai. Tôi giữ bản của mình riêng, không mở XML của người D cho tới khi cả hai đã export.

## Đóng góp và kiểm chéo

### Lỗi prelabel sửa theo rule

| Ảnh | Lỗi | Prelabel | Tôi sửa thành |
|---|---|---|---|
| wb11 | `E_SEAT_LAYOUT` | `person seat=S1` | `seat=S3`. Seat map `zoe_rear_v1` ghi S1 là `not_present` — camera hàng sau không nhìn thấy ghế lái. Hông người này đặt trên bệ ghế trái ảnh. |
| wb12 | `E_SCHEMA` | `person seat=S3` thiếu `belt` | `belt=not_fastened`. Thân trên nhìn rõ, không có dây chéo vai–hông trong vùng quan sát được. |
| wb19 | `E_SCHEMA` | `person seat=S5` thiếu `belt` | `belt=unknown`. Vùng có dây bị che nên không đủ căn cứ; box có `occluded` không làm belt thành `fastened`. |
| wb14 | `R_DUP_SEAT` | hai `person seat=S3` chồng nhau, IoU 0,959, cả hai `age=adult` | Xoá một box. Ngoại lệ người lớn bế trẻ cần một box là `child`, nên đây là box trùng chứ không phải hai người. Giữ box ôm sát phần nhìn thấy hơn. |

### Lỗi phải mở ảnh mới thấy

Bốn chỗ dưới đây không rule nào bắt — prelabel qua được schema nhưng sai so với ảnh.

1. **wb11 — thiếu một người.** Ảnh có hai người ngồi băng sau, prelabel chỉ có một box. Vẽ thêm `person seat=S5` `[447, 71, 826, 639]`, `age=adult`, `belt=not_fastened`.
2. **wb12 — sai lớp.** Box `[552, 357, 800, 598]` được gán `person seat=S5`, nhưng toạ độ trùng đúng từng pixel với box `item` của wb13. Đối chiếu ảnh và đổi lớp thành `item seat=S5`. Vật quan sát được là ⟨điền: cái gì trong ảnh⟩.
3. **wb13 — thiếu trẻ trên ghế trẻ.** Prelabel chỉ có `child_seat seat=S3` và `item seat=S5`, không có `person` nào. Trong ảnh có người nhỏ ngồi trên ghế trẻ → vẽ `person seat=S3` `[180, 377, 343, 557]`, `age=child`, bật `can_review`. `child_seat` và `person` cùng seat là trường hợp bình thường theo guideline.
4. **wb15 — thiếu `child_seat` và sai `age`.** Thêm `child_seat seat=S5` `[555, 203, 838, 637]`. Box `person seat=S5` nằm trong ghế trẻ đó nên sửa `age` từ `adult` thành `child`, bật `can_review`.

⟨Bổ sung sau khi xong job 32: wb16–wb20.⟩

### Cờ occluded

Prelabel đặt `occluded=1` trên các box wb11–wb15. Phần thiếu của những người này là do **khung ảnh cắt** chứ không phải bị vật khác che, nên tôi bỏ cờ. Giữ `occluded` ở các box thật sự bị che một phần.

### Độ sát của box

Mọi box trong phạm vi tôi phụ trách có cạnh ngắn ≥ 240 px nên đều rơi vào ngưỡng **IoU ≥ 0,85** của rubric. Với box cỡ 311×517, nới cả bốn cạnh thêm khoảng 7 px là đã xuống dưới ngưỡng, mà ở mức zoom 100% trên ảnh 960×640 thì 7 px gần như không nhìn ra. Vì vậy tôi zoom lên rồi kéo từng cạnh thay vì chỉnh ở khung mặc định, và box ôm phần nhìn thấy chứ không vẽ nốt phần khuất sau ghế hay sau người khác. Chân bị khung ảnh cắt thì cạnh dưới chạm đáy ảnh.

## Bằng chứng

- `exports/before/oms.xml` và `exports/after/oms.xml` — frame 10–19 là phần tôi gán.
- `qc/review_log.csv` — các dòng có `reviewer = Nguyen Quoc Hung`: 4 lỗi theo rule ở bảng trên và 4 chỗ sửa theo ảnh.
- Box tôi thêm mới: wb11 `person S5`, wb13 `person S3 age=child`, wb15 `child_seat S5`. Box tôi xoá: một trong hai `person S3` của wb14.
