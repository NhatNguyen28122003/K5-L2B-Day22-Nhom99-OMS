# Báo cáo cá nhân Day 22 OMS

**Nguyễn Ngọc Đồng · 2A202603291 · Nhóm 99 · Vai trò B · Ca chiều `class-b`**

## Phần việc phụ trách

- OMS trên `d22_wb06.jpg` đến `d22_wb10.jpg`: 9 box gồm 3 `person`, 4 `child_seat` và 2 `item`.
- Pose 17 điểm trên `d22_wb08.jpg`, `d22_wb09.jpg`, `d22_wb13.jpg` và `d22_wb20.jpg`: 5 skeleton trên 4 ảnh. Bản sửa thêm skeleton `seat=S3` của bé trên `d22_wb13.jpg` theo phản hồi review.

## Đóng góp cá nhân

- Trên `wb06`, `wb07` và `wb09`, ghế trẻ em bên trái ảnh để trống nhưng vẫn có box `child_seat` ở `S3`.
- Trên `wb08`, bé ở `S3` có hai box riêng cho người và ghế trẻ em. Box người có `age=child` và `can_review=true`. Sau review, sửa dây của bé từ `unknown` thành `not_fastened` vì phần thân nhìn được và không thấy dây chéo. Box người lớn ở `S5` cũng có `belt=not_fastened`.
- Trên `wb09`, sửa dây của người lớn ở `S5` từ `unknown` thành `not_fastened` theo review vì không thấy dây chéo trong vùng vai–hông quan sát được. Hai cổ chân nằm ngoài khung. Hai gối cũng được đánh dấu `outside` vì ảnh không đủ căn cứ để đặt vị trí.
- Theo quy ước của nhóm, chỉ bật cờ box `occluded` khi một vật thể khác che khuất. Bật cho ghế trẻ em `S3` ở `wb08` vì bé che một phần ghế. Tắt cho ghế trẻ em trống ở `wb07` và `wb09`, cùng người lớn ở `wb08` và `wb09`, vì các box này chỉ bị cắt ở mép ảnh.
- Trên `wb10`, gán hai vật trên băng ghế là `item` ở `S3` và `S5`. Mép của vật bên phải khó xác định vì vùng này rất tối.
- Trên `wb13`, thêm skeleton `S3` có đủ ID 1–17 theo phía ảnh sau khi nhận phản hồi. Bản sửa có 5 mốc `visible`, 9 mốc `occluded` và 3 mốc `outside`. Checker đánh dấu `R_SCOPE` vì chỉ xác nhận được 5 mốc nhìn thấy.

## Bằng chứng

| Ảnh | Mã nhãn sau normalize | Nội dung |
|---|---|---|
| `d22_wb08.jpg` | `845c2db7baf30990-b1`, `845c2db7baf30990-b2`, `845c2db7baf30990-p1` | Bé, ghế trẻ em và skeleton tại `S3` |
| `d22_wb09.jpg` | `5adaf6423f2118eb-b2`, `5adaf6423f2118eb-p1` | Người lớn và skeleton tại `S5` |
| `d22_wb10.jpg` | `7e53676007ce5f70-b2` | Vật bên phải ảnh trong vùng rất tối |
| `d22_wb13.jpg` | `b3c031e8f6ed0651-p1` | Skeleton mới tại `S3`, có các mốc ước lượng trong vùng tối |
| `d22_wb20.jpg` | `899305b791615060-p1` | Skeleton của bé tại `S5` |

Tệp bàn giao sau review của phần B: `B_OMS.xml` và `B_Pose.xml`. Mã nhãn trong bảng lấy từ hai tệp này và có thể đổi thứ tự sau khi nhóm export. Checker cục bộ báo 0 ERROR và 2 REVIEW gồm `R_PENDING` trên box trẻ em ở `wb08` và `R_SCOPE` trên skeleton ở `wb13`.

Nguồn: `STUDENT_LAB.md`, `docs/GUIDELINE.md`, cấu hình nhãn trong repo Day 22 và gói ảnh SVIRO ca chiều. Bản gán nhãn và báo cáo được soạn với hỗ trợ AI.
