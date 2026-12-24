# TODO

Những thông tin còn thiếu, không tự điền vào báo cáo. Mỗi mục cần sửa ở cả bản Anh và bản Việt.

## Ảnh

Ảnh gốc để trong `_anh-goc/` (đã gitignore, không bao giờ commit). Che bằng khối đặc: Account ID, ARN, IP, email, số điện thoại, tên tài khoản, endpoint RDS, key, mật khẩu; che thêm ID tài nguyên và tên miền. Xoá metadata rồi lưu vào `static/images/`. Không chụp thêm ảnh: chỉ dùng ảnh đang có.

- [x] Đã chèn ảnh vào 5.3.1, 5.3.2, 5.3.3, 5.4.2, 5.5.2, 5.6.1, 5.6.2, 5.7 và Proposal mục 3
- [x] Đã bỏ khung ảnh không có: Fleet Manager (5.4.1), shell Session Manager (5.4.1, ảnh 132×32 quá nhỏ), ảnh cá nhân (trang đầu)
- [x] Dùng `architecture.jpg` (lưu thành `static/images/2-proposal/architecture.png`, không cần che gì) thay sơ đồ mermaid "On AWS" ở Proposal mục 3 và sơ đồ ở 5.1; giữ sơ đồ luồng dữ liệu mermaid đầu tiên ở Proposal
- [ ] Sơ đồ kiến trúc khác chữ, chờ quyết định (không tự sửa): GitHub Actions deploy qua SSH cổng 22 và kéo image từ GHCR, trong khi chữ ghi image pipeline build trên EC2 và quản trị qua Session Manager; không có S3 gateway endpoint (chữ ở Proposal có); đường EC2 tới S3 ghi "Manual CSV Export"; chỉ một Private subnet và một Public subnet (thực tế 3 + 3); không ghi VPC mặc định/172.31.0.0/16; pipeline ghi "optional"; không ghi phiên bản PostgreSQL 18; không có Session Manager cho quản trị viên, API Steam/IsThereAnyDeal; STS không nối với thành phần nào
- [x] `Manageroottable.png`: đã che ID và chèn vào 5.3.3 (bước chọn route table public, trước khi bấm Modify route tables)

## Đã khớp chữ với ảnh

- [x] S3 gateway endpoint: Gateway, Available, gắn vào bảng định tuyến công khai chiều 24/12/2026 (5.3.3, 5.7, Blog 1, Proposal). Ảnh route table chụp trước khi gắn, không có ảnh tuyến sau khi gắn
- [x] Parameter: chỉ có `AWS_REGION` và `SECRET_TEST`, chưa có API key (5.4, 5.4.2, 5.7, Blog 2, Proposal)
- [x] VPC mặc định `172.31.0.0/16`, nhóm không tạo mới (5.1, 5.3.1, 5.3.3, Proposal)
- [x] Security group: EC2 `launch-wizard-1`, cổng 22 mở cho vài IP; nguồn của group RDS chưa xác nhận (5.3.2, 5.7, Proposal)
- [x] STS kiểm tra bằng boto3 trong container pipeline (5.5.2, Blog 3)
- [x] Giờ trong log là UTC; dbt (`transform_hourly`) thành công lần đầu 19:20 UTC ngày 23/12 = 02:20 ngày 24/12 giờ Việt Nam (5.6.1, 5.6.2, Proposal)
- [x] Nhãn "Development" trên web ghi vào phần hạn chế (5.7, Proposal)
- [ ] Dữ liệu gốc trong S3: ảnh chỉ thấy các thư mục `source=…`, chưa có minh chứng file mới sau mỗi lần chạy (Proposal, 5.7)
- [ ] Nguồn của quy tắc cổng 5432 trong group RDS chưa xác nhận (5.3.2)

## Thông tin còn thiếu

- [ ] Worklog tuần 1–4, 6–8, 11: mục tiêu, công việc, kết quả
- [ ] Worklog tuần 10: việc khác ngoài ngày 24/12
- [x] Mốc thời gian: lượt lấy số người chơi đầu tiên bắt đầu 00:05, hoàn tất 00:08 ngày 24/12 giờ Việt Nam (5.6.1, 5.7, worklog tuần 10, Proposal, Blog 2); chú thích ảnh log chỉ dùng mốc 00:08
- [x] Kết quả thử đăng nhập GitHub vào AWS: đạt, theo báo cáo của trưởng nhóm (Proposal, 5.5.2)
- [ ] Nguyên nhân bước `dump_core_marts` lỗi: đọc log (khả năng: `pg_dump` 16 với server PostgreSQL 18)
- [x] Kiểm tra production ngày 21/12: đạt, theo báo cáo của trưởng nhóm (Proposal mục 5)
- [x] Budget: 48,09 USD/tháng, theo ước tính Pricing Calculator của nhóm ngày 19/12
- [ ] Budget: đối chiếu với hoá đơn thật khi có
- [ ] Blogs: đọc lại 3 bài nháp; sau khi đăng thì thêm ngày, link và bỏ chữ DRAFT
- [ ] Events: chưa tham dự sự kiện nào
- [ ] Self-Assessment: mức đánh giá 12 tiêu chí, minh chứng còn trống, điểm mạnh, điểm cần cải thiện, hướng phát triển
- [ ] Sharing and Feedback: toàn bộ
- [ ] Trường có yêu cầu khai báo việc dùng AI không? Nhiều commit trong repo GamePulse ghi đồng tác giả là Claude.
