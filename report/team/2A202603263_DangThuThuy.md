# Báo cáo cá nhân Day 22 OMS

- Họ và tên: Đặng Thu Thúy
- MSSV: 2A202603263
- Nhóm 99, ca chiều `class-b`, vai trò A

## Phần việc phụ trách

- OMS từ đầu trên `d22_wb01.jpg` đến `d22_wb05.jpg`. Kết quả lượt đầu có 6 box `person` và 2 box `child_seat`.
- Pose 17 điểm trên `wb01`, `wb03`, `wb04` và `wb05`. Kết quả có 5 skeleton. Riêng `wb03` có hai skeleton, ở `S3` và `S5`. `wb02` chỉ gán OMS.

## Đóng góp

- Trong `wb04` và `wb05`, box trẻ và box ghế trẻ em đều ở `S3`. Cả hai box trẻ có `age=child` và `can_review=true`.
- Ở `wb01`, vùng tối làm thiếu bằng chứng về dây an toàn nên để `belt=unknown`. Skeleton có 6 điểm `visible` ở vai, khuỷu và cổ tay, cùng các mốc đầu `occluded`. Ca này sát ngưỡng pose và cần xem kỹ khi review.
- Ở `wb05`, quai ghế sơ sinh che các mốc mặt. Các mốc đầu còn căn cứ được đặt `occluded`, các mốc tai thiếu căn cứ để `outside`. Skeleton có 9 điểm `visible`, đủ số điểm để giữ trong lượt đầu. Box trẻ dùng `belt=unknown` do thiếu bằng chứng về đường dây vai–hông.
- Đã chạy `oms_lab normalize` và `oms_lab check` của đề. Reviewer của nhóm sẽ chốt các ca khó và ghi các thay đổi sau review.

## Bằng chứng

Nhãn lượt đầu đã được nhập và kiểm tra trên CVAT cục bộ. [Job OMS phần A](http://localhost:8080/tasks/45/jobs/43) · [Job Pose phần A](http://localhost:8080/tasks/46/jobs/44)

| Ảnh | Mã từ bản chuẩn hóa phần A | Kết quả kiểm |
|---|---|---|
| `d22_wb01.jpg` | `e8e680bd647e83b3-p1` | 6 điểm visible, cần rà lại vùng tối |
| `d22_wb03.jpg` | `736df97a23bc2eb4-p1`, `736df97a23bc2eb4-p2` | Pose và box người khớp ghế `S3` và `S5` |
| `d22_wb04.jpg` | `92258c17549c4aac-b1` | `R_PENDING` do bật `can_review` cho trẻ |
| `d22_wb05.jpg` | `34a27eb5dca8b327-b1`, `34a27eb5dca8b327-p1` | `R_PENDING` cho box trẻ, pose có 9 điểm visible |

Checker lượt đầu trên 5 ảnh phần A trả về 0 `ERROR` và 2 `REVIEW`. Các mục `REVIEW` là hai box trẻ đã bật `can_review`. Nguồn ảnh SVIRO, giấy phép CC BY-NC-SA 4.0. [Quy tắc nhãn OMS và Pose 17](https://github.com/NhatNguyen28122003/K5-L2B-Day22-Nhom99-OMS/blob/main/docs/GUIDELINE.md)
