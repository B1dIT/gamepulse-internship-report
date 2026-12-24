---
title: "Bản đề xuất"
weight: 2
pre: "<b>2.</b> "
---

**GamePulse: nền tảng dữ liệu cho thị trường game PC**

*Bản nháp dựa trên tài liệu và lịch sử Git của dự án tính đến ngày 22/12/2026.*

## 1. Tóm tắt

GamePulse gom giá, số người chơi và đánh giá của game PC về một nơi. Hệ thống theo dõi danh sách cố định gồm 1.000 game trên Steam, phục vụ trước hết là nhà phát triển độc lập và người phân tích thị trường, sau đó là người chơi PC.

Pipeline Python thu thập dữ liệu, dbt biến đổi thành các bảng đã kiểm thử trong PostgreSQL, và các API nhỏ chỉ đọc cung cấp dữ liệu cho giao diện web. Nhóm có 4 thành viên. Môi trường đích là AWS tại region Sydney (`ap-southeast-2`).

Phần dữ liệu đã chạy được trên máy cá nhân, từ khâu thu thập đến API. Tài liệu dự án ngày 18/12/2026 ghi rằng việc triển khai production trên AWS chưa được kiểm chứng. **TODO:** cập nhật trạng thái triển khai.

## 2. Vấn đề cần giải quyết

**Vấn đề.** Dữ liệu cần để hiểu vị thế của một game PC nằm rải rác ở nhiều dịch vụ, mỗi nơi có định dạng, giới hạn và mã định danh riêng. Steam chỉ cho biết số người chơi hiện tại, nên lịch sử nào không được ghi lại thì mất hẳn. Lịch sử giá lại nằm ở dịch vụ khác với đánh giá và số người chơi.

**Cách GamePulse giải quyết.**

- Ghi số người chơi mỗi giờ và tự xây dựng lịch sử.
- Ghép game giữa các nguồn bằng mã ứng dụng Steam.
- Lưu lịch sử giá theo từng khoảng thời gian, nhờ đó tra được giá trong quá khứ và giá thấp nhất.
- Gắn nhãn mỗi chỉ số là do nguồn cung cấp, tự tính hay ước tính, và báo "chưa đủ dữ liệu" thay vì đoán.

**Phạm vi.** 1.000 game Steam, giá thị trường Mỹ tính bằng USD. Dữ liệu mô tả từ IGDB và số ước tính từ SteamSpy là phần mở rộng dự kiến, hiện chưa thu thập.

## 3. Kiến trúc giải pháp

{{< mermaid >}}
graph TB
  SRC[API Steam và IsThereAnyDeal] --> PIPE[Pipeline Python]
  PIPE --> RAW[Kho dữ liệu gốc]
  RAW --> DB[(PostgreSQL)]
  DBT[Model và kiểm thử dbt] --> DB
  DB --> CAT[catalog-service]
  DB --> ANA[analytics-service]
  DB --> ADM[admin-service]
  CAT --> GW[Gateway Caddy]
  ANA --> GW
  ADM --> GW
  GW --> WEB[Giao diện web]
{{< /mermaid >}}

| Lớp | Công nghệ | Vai trò |
|---|---|---|
| Thu thập | Python, httpx, APScheduler | Gọi API nguồn theo lịch |
| Lưu trữ | PostgreSQL, Amazon S3 | Dữ liệu quan hệ; phản hồi gốc và bản dump |
| Biến đổi | dbt | Các bảng staging, core và marts kèm kiểm thử |
| API | Node.js, TypeScript, Express, Kysely | Endpoint chỉ đọc cho danh mục và phân tích, cùng phần quản trị |
| Giao diện | Vue 3, ECharts | Các trang công khai và biểu đồ |
| Cổng vào | Caddy | HTTPS và định tuyến |

**Thiết kế AWS dự kiến.** Ứng dụng chạy bằng container trên một máy EC2. PostgreSQL chạy trên Amazon RDS, không mở ra internet và chỉ nhận kết nối từ security group của ứng dụng. Quản trị viên dùng Systems Manager thay vì mở SSH ra internet. GitHub Actions lấy thông tin xác thực ngắn hạn từ AWS STS thay vì lưu access key.

**Đánh đổi chính.** Các service dùng chung một database ở chế độ chỉ đọc. Toàn bộ dữ liệu do một pipeline tạo ra, nên ở quy mô này việc tách database làm tăng công sức mà không có lợi ích rõ ràng.

## 4. Triển khai kỹ thuật

### Phần của tôi: dữ liệu

- **Pipeline.** Thu thập số người chơi mỗi giờ; thu thập dữ liệu cửa hàng, đánh giá và giá mỗi ngày. Mỗi nguồn có giới hạn tốc độ riêng. Yêu cầu được thử lại khi gặp lỗi mạng, HTTP 429 hoặc lỗi máy chủ. Phản hồi gốc chỉ được thêm, không sửa, nên có thể dựng lại các bảng phía sau.
- **dbt.** Gồm các lớp staging, intermediate, core và marts. Lịch sử giá được dựng lại hằng ngày thành các khoảng không chồng lấn. Các bảng marts là hợp đồng dữ liệu với API.
- **analytics-service.** Bảy endpoint chỉ đọc: health, tổng quan, xu hướng thể loại, phân bố giá, giảm giá nhiều nhất, nền tảng và trạng thái nguồn.
- **Dashboard.** Dashboard tiến độ lấy dữ liệu từ file tiến độ của dự án. **TODO:** xác nhận phần này có bao gồm các trang dashboard trên web hay không.

### Phần của tôi: AWS

- **VPC:** subnet công khai và riêng tư, bảng định tuyến và security group.
- **Systems Manager:** quản trị máy chủ mà không mở SSH từ bên ngoài, đồng thời lưu các giá trị cấu hình.
- **STS:** thông tin xác thực tạm thời cho người dùng và cho việc triển khai tự động.

Phần [workshop]({{< relref "/5-workshop" >}}) hướng dẫn từng bước ba chủ đề này. **TODO:** bổ sung minh chứng công việc đã làm trong tài khoản AWS của dự án.

### Phần của các thành viên khác

API danh mục, giao diện web công khai, công cụ quản trị, container và CI/CD. **TODO:** xác nhận vai trò của từng thành viên.

## 5. Tiến độ

Các ngày dưới đây lấy từ lịch sử Git. **TODO:** bổ sung ngày bắt đầu và kết thúc thực tập chính thức.

| Ngày | Cột mốc | Trạng thái |
|---|---|---|
| 19/11/2026 | Tài liệu kiến trúc và bộ khung dự án | Xong |
| 14/12/2026 | API danh mục, giao diện web, API quản trị | Xong |
| 15/12/2026 | Thiết lập container, CI/CD, chính sách IAM đầu tiên | Xong |
| 17/12/2026 | Pipeline, model dbt, analytics-service | Xong |
| 18/12/2026 | Bàn giao dữ liệu; gộp phần dữ liệu vào nhánh integration | Xong |
| 19/12/2026 | Thêm workflow thử đăng nhập từ GitHub vào AWS | Đã thêm; kết quả TODO |
| 21/12/2026 | Cấu hình triển khai, log và lập lịch trên một nhánh tính năng | Đang làm |
| TODO | Triển khai production trên AWS và nghiệm thu | TODO |
| TODO | Mở rộng: IGDB, SteamSpy, Prefect | Chưa bắt đầu |

## 6. Ngân sách

Nguyên tắc của nhóm là chỉ dùng trong phạm vi AWS credit. Dự kiến đặt cảnh báo AWS Budgets ở mức 50% và 80%.

| Hạng mục | Cấu hình dự kiến | Chi phí mỗi tháng tại Sydney |
|---|---|---|
| Amazon EC2 | 1 máy, 2 GB RAM | TODO |
| Amazon RDS for PostgreSQL | `db.t4g.micro`, một AZ, 20 GB | TODO |
| Amazon S3 | 1 bucket cho dữ liệu gốc và bản dump | TODO |
| Địa chỉ IPv4 công khai | 1 địa chỉ | TODO |
| CloudWatch | Log và cảnh báo | TODO |
| **Tổng** | | **TODO** |

Tài liệu ban đầu của dự án ước tính khoảng 32–36 USD mỗi tháng cho `us-east-1`. Con số này chưa được kiểm tra bằng AWS Pricing Calculator và không áp dụng cho Sydney. **TODO:** tính chi phí tại Sydney.

## 7. Đánh giá rủi ro

| Rủi ro | Ảnh hưởng | Cách xử lý |
|---|---|---|
| Việc thu thập số người chơi bị dừng | Không lấy lại được các giờ bị thiếu | Theo dõi các lần chạy; giữ bộ lập lịch trên máy cá nhân đến khi bản trên AWS chạy ổn |
| API nguồn giới hạn hoặc chặn yêu cầu | Dữ liệu trễ hoặc thiếu | Giới hạn tốc độ theo nguồn, thử lại, chỉ chạy một bộ lập lịch |
| Nguồn đổi định dạng phản hồi | Nạp lỗi hoặc sai giá trị | Giữ phản hồi gốc; kiểm tra kết quả bằng dbt |
| Chưa đủ lịch sử cho chỉ số xu hướng | Ban đầu chưa có số liệu tăng trưởng | Báo "chưa đủ dữ liệu" đến khi đủ số ngày |
| Lộ thông tin xác thực | Truy cập trái phép | Dùng thông tin xác thực tạm thời, Parameter Store, không để bí mật trong Git |
| Database truy cập được từ internet | Mất hoặc bị đánh cắp dữ liệu | Subnet riêng tư và security group chỉ cho phép ứng dụng |
| Chi phí vượt credit | Phải dừng dịch vụ | Cảnh báo ngân sách và xoá tài nguyên không dùng |
| Phiên bản client và server PostgreSQL khác nhau | Bước dump hằng ngày bị lỗi | Dùng client khớp phiên bản với RDS |

## 8. Kết quả kỳ vọng

| Kết quả kỳ vọng | Minh chứng đến hiện tại |
|---|---|
| Theo dõi 1.000 game | Đã chốt danh sách; thu thập được 24 giờ liên tục trên máy cá nhân trong 17–18/12 |
| Dữ liệu tin cậy, có kiểm thử | Kiểm tra trên máy cá nhân ngày 17/12: 110 kiểm thử dữ liệu, 109 đạt, 1 cảnh báo đã biết |
| Lịch sử giá | 995/1.000 game có giá hiện tại trong bản dump ngày 18/12 |
| API phân tích | Đã xây và kiểm tra 7 endpoint trên máy cá nhân |
| Triển khai AWS an toàn | TODO |
| Chỉ số xu hướng | Cần 7–14 ngày dữ liệu liên tục; TODO |

**Giá trị lâu dài.** Lịch sử số người chơi càng dài càng hữu ích, và cấu trúc hiện tại có thể nhận thêm nguồn và khu vực mới.
