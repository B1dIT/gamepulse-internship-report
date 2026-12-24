# TODO

Những thông tin còn thiếu, không tự điền vào báo cáo. Mỗi mục cần sửa ở cả bản Anh và bản Việt.

## Ảnh cần chụp

Ảnh gốc để trong `_anh-goc/` (đã gitignore, không bao giờ commit). Che bằng khối đặc: Account ID, ARN, IP, email, số điện thoại, tên tài khoản, endpoint RDS, key, mật khẩu. Xoá metadata rồi lưu đúng tên dưới đây; khung TODO tự biến mất. Kiểm tra lại chú thích cho khớp với ảnh.

Trong `static/images/5-workshop/`:

- [ ] `02-vpc-resource-map.png` (5.3.1): tab Resource map của VPC
- [ ] `03-security-groups.png` (5.3.2): quy tắc inbound của group EC2 và RDS
- [ ] `s3-gateway-endpoint.png` (5.3.3): endpoint kiểu Gateway, trạng thái Available
- [ ] `04-managed-node.png` (5.4.1, không bắt buộc, chưa có thì không hiện khung): Fleet Manager
- [ ] `05-session-manager.png` (5.4.1): shell Session Manager
- [ ] `parameter-store.png` (5.4.2): danh sách parameter, không có giá trị
- [ ] `06-sts-assume-role.png` (5.5.2): kết quả get-caller-identity
- [ ] `pipeline-running.png` (5.6.1): trạng thái hoặc log pipeline
- [ ] `dbt-success.png` (5.6.2): log dbt thành công
- [ ] `07-verification.png` (5.7): trang Data Sources

Nơi khác:

- [ ] `static/images/2-proposal/s3-raw-data.png` (Proposal mục 3): file dữ liệu gốc trong S3
- [ ] `static/images/profile.jpg` (trang đầu, không bắt buộc; không dùng thì xoá dòng `screenshot`)

## Chỉ viết là "đã làm" khi có ảnh

- [ ] Đã tạo S3 gateway endpoint (5.3.3, 5.7, Blog 1)
- [ ] Đã tạo parameter (5.4.2)
- [ ] Đã ghi dữ liệu gốc vào S3 (Proposal, 5.7)
- [ ] Subnet và security group đúng như thiết kế (5.1, 5.3, 5.7, Proposal)

## Thông tin còn thiếu

- [ ] Worklog tuần 1–4, 6–8, 11: mục tiêu, công việc, kết quả
- [ ] Worklog tuần 10: việc khác ngoài ngày 24/12
- [ ] Kết quả thử đăng nhập GitHub vào AWS ngày 19/12 (Proposal, 5.5.2)
- [ ] Nguyên nhân bước `dump_core_marts` lỗi: đọc log (khả năng: `pg_dump` 16 với server PostgreSQL 18)
- [ ] Nghiệm thu production và ngày thực hiện
- [ ] Budget: dung lượng ổ EC2, S3, CloudWatch; xác nhận RDS 20 GB; đối chiếu hoá đơn thật
- [ ] Blogs: đọc lại 3 bài nháp; sau khi đăng thì thêm ngày, link và bỏ chữ DRAFT
- [ ] Events: chưa tham dự sự kiện nào
- [ ] Self-Assessment: mức đánh giá 12 tiêu chí, minh chứng còn trống, điểm mạnh, điểm cần cải thiện, hướng phát triển
- [ ] Sharing and Feedback: toàn bộ
- [ ] Trường có yêu cầu khai báo việc dùng AI không? Nhiều commit trong repo GamePulse ghi đồng tác giả là Claude.
