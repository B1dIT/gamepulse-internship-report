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

- [x] Trang đầu: thêm số điện thoại, email và ảnh cá nhân (`_anh-goc/anhava.jpg` → `static/images/profile.jpg`, đã xoá EXIF và Photoshop metadata) theo yêu cầu của em, cả en và vi
- [x] Worklog tuần 1–8 và 10: đã cập nhật (en, vi)
- [x] Worklog tuần 11: đã có kế hoạch (en, vi), viết ngày 24/12
- [ ] Trang tổng Worklog (en, vi) còn ghi "Các tuần còn lại ghi TODO", nay đã cũ vì các tuần đều có nội dung
- [ ] Worklog tuần 11: thay kế hoạch bằng kết quả thật vào cuối tuần
- [ ] Worklog tuần 10, phần Open issues: còn ghi thiếu dữ liệu "đến 00:05 ngày 24/12", các trang khác ghi "đến lượt lấy đầu tiên (bắt đầu 00:05, hoàn tất 00:08)"
- [x] Mốc thời gian: lượt lấy số người chơi đầu tiên bắt đầu 00:05, hoàn tất 00:08 ngày 24/12 giờ Việt Nam (5.6.1, 5.7, worklog tuần 10, Proposal, Blog 2); chú thích ảnh log chỉ dùng mốc 00:08
- [x] Kết quả thử đăng nhập GitHub vào AWS: đạt, theo báo cáo của trưởng nhóm (Proposal, 5.5.2)
- [x] `dump_core_marts` lỗi: đã ghi nhiều khả năng do image dùng `pg_dump` 16 còn RDS chạy PostgreSQL 18 (Proposal, 5.6.1, 5.7, worklog tuần 10)
- [ ] Xác nhận nguyên nhân `dump_core_marts` bằng log
- [x] Người làm: các trang Home, Analytics, Data Sources do anh Kiên làm (Kiên phụ trách EC2, RDS, IAM); phần của em là pipeline Python, dbt, 11 bảng marts, analytics-service (7 endpoint), VPC, Systems Manager, STS (trang đầu, Proposal, chú thích ảnh 5.7). "Dashboard tiến độ" ở tuần 9 là việc khác của em, giữ nguyên
- [x] Quyền database (11 view): em tìm nguyên nhân và chuẩn bị lệnh sửa, anh Kiên chạy lệnh trên RDS, em kiểm tra lại log. Đã khớp ở worklog tuần 10, Self-Assessment tiêu chí 10, Proposal mục 4 và Workshop 5.6.2
- [x] Link tài liệu: đã kiểm tra 44 link; thay `https://awsstudygroup.com` (tên miền không còn tồn tại) bằng AWS Blogs chính thức trong menu `hugo.toml` (en: aws.amazon.com/blogs/, vi: aws.amazon.com/vi/blogs/)
- [ ] Link nhóm Facebook AWS Study Group yêu cầu đăng nhập Facebook để xem
- [x] Kiểm tra production ngày 21/12: đạt, theo báo cáo của trưởng nhóm (Proposal mục 5)
- [x] Budget: 48,09 USD/tháng, theo ước tính Pricing Calculator của nhóm ngày 19/12
- [ ] Budget: đối chiếu với hoá đơn thật khi có
- [ ] Blogs: đọc lại 3 bài nháp; sau khi đăng thì thêm ngày, link và bỏ chữ DRAFT
- [x] Events: đã tham dự NTQ x AWS FCAJ Community Meetup ngày 05/12/2026 (trang 4 và 4.1, worklog tuần 8; en, vi). Không có ảnh `_anh-goc/event-1.jpg` nên trang 4.1 chưa có ảnh
- [x] Self-Assessment: đã có mức đánh giá 12 tiêu chí, minh chứng, điểm mạnh, điểm cần cải thiện, hướng phát triển (en, vi)
- [x] Sharing and Feedback: đã viết (en, vi)
- [ ] Trường có yêu cầu khai báo việc dùng AI không? Nhiều commit trong repo GamePulse ghi đồng tác giả là Claude.
