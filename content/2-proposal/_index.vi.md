---
title: "Bản đề xuất"
weight: 2
pre: "<b>2.</b> "
---

**GamePulse: nền tảng dữ liệu cho thị trường game PC**

*Dựa trên tài liệu, lịch sử Git của dự án và phần đã triển khai trên AWS tính đến ngày 24/12/2026.*

## 1. Tóm tắt

GamePulse gom giá, số người chơi và đánh giá của game PC về một nơi. Hệ thống theo dõi danh sách cố định gồm 1.000 game trên Steam, phục vụ trước hết là nhà phát triển độc lập và người phân tích thị trường, sau đó là người chơi PC.

Pipeline Python thu thập dữ liệu, dbt biến đổi thành các bảng đã kiểm thử trong PostgreSQL, và các API nhỏ chỉ đọc cung cấp dữ liệu cho giao diện web. Nhóm có 4 thành viên. Hệ thống chạy trên AWS tại region Sydney (`ap-southeast-2`).

Pipeline dữ liệu đã chạy trên AWS từ ngày 24/12/2026. Số người chơi được lấy mỗi giờ, giá và đánh giá được lấy mỗi ngày lúc 08:00 giờ Việt Nam. Hệ thống vẫn còn hạn chế, trong đó có một khoảng thiếu dữ liệu người chơi; em ghi rõ ở mục 7.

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
| Lưu trữ | Amazon RDS for PostgreSQL 18; Amazon S3 theo thiết kế | Dữ liệu quan hệ; phản hồi gốc và bản dump |
| Biến đổi | dbt | Các bảng staging, core và marts kèm kiểm thử |
| API | Node.js, TypeScript, Express, Kysely | Endpoint chỉ đọc cho danh mục và phân tích, cùng phần quản trị |
| Giao diện | Vue 3, ECharts | Các trang công khai và biểu đồ |
| Cổng vào | Caddy | HTTPS và định tuyến |

**Trên AWS.** Toàn bộ hệ thống nằm ở region Sydney:

{{< mermaid >}}
graph TB
  subgraph SERVER["EC2 t3.small, Docker Compose"]
    CADDY[Caddy gateway] --> SVC["catalog, analytics, admin"]
    PIPE["pipeline, dbt"]
  end
  U[Người dùng web] --> CADDY
  ADMIN[Quản trị viên] --> SSM[Session Manager]
  SSM --> PIPE
  STS[AWS STS] -->|quyền tạm thời| PIPE
  API["Steam, IsThereAnyDeal"] --> PIPE
  SVC --> RDS[(RDS PostgreSQL 18)]
  PIPE --> RDS
{{< /mermaid >}}

- **EC2 `t3.small`** chạy các container của ứng dụng bằng Docker Compose.
- **RDS PostgreSQL 18, `db.t4g.micro`, Single-AZ** lưu dữ liệu. Theo thiết kế, database không mở ra internet và chỉ nhận kết nối từ security group của ứng dụng.
- **Caddy** phục vụ trang web qua HTTPS với tên miền DuckDNS.
- **Không dùng NAT gateway**, vì chỉ máy EC2 cần gọi ra internet.
- **Session Manager** cho quản trị viên mở shell mà không cần SSH key.
- **AWS STS** cấp quyền tạm thời cho instance role, nên pipeline không cần AWS access key.

Production được cấu hình lưu phản hồi gốc vào Amazon S3 (`RAW_STORAGE=s3`). **TODO:** xác nhận bằng ảnh rằng file đã có ở đó.

{{< screenshot src="2-proposal/s3-raw-data.png" caption="Dữ liệu gốc trong Amazon S3" need="Ảnh cần có: thư mục dữ liệu gốc trong bucket S3, thấy file và giờ tải lên. Che tên bucket và Account ID." >}}

**Đánh đổi chính.** Các service dùng chung một database ở chế độ chỉ đọc. Toàn bộ dữ liệu do một pipeline tạo ra, nên ở quy mô này việc tách database làm tăng công sức mà không có lợi ích rõ ràng.

## 4. Triển khai kỹ thuật

### Phần của em: dữ liệu

- **Pipeline.** Thu thập số người chơi mỗi giờ; thu thập dữ liệu cửa hàng, đánh giá và giá mỗi ngày. Mỗi nguồn có giới hạn tốc độ riêng. Yêu cầu được thử lại khi gặp lỗi mạng, HTTP 429 hoặc lỗi máy chủ. Phản hồi gốc chỉ được thêm, không sửa, nên có thể dựng lại các bảng phía sau.
- **dbt.** Gồm các lớp staging, intermediate, core và marts. Lịch sử giá được dựng lại hằng ngày thành các khoảng không chồng lấn. Các bảng marts là hợp đồng dữ liệu với API.
- **analytics-service.** Bảy endpoint chỉ đọc: health, tổng quan, xu hướng thể loại, phân bố giá, giảm giá nhiều nhất, nền tảng và trạng thái nguồn.
- **Dashboard.** Các trang Home, Analytics và Data Sources trên web GamePulse.

### Phần của em: AWS

- **VPC:** subnet công khai và riêng tư, bảng định tuyến và security group. **TODO:** bổ sung minh chứng từ tài khoản AWS của dự án.
- **Systems Manager:** ngày 24/12/2026, em mở shell trên máy EC2 bằng Session Manager, build image pipeline và bật pipeline.
- **STS:** pipeline dùng quyền tạm thời của instance role. Không lưu AWS access key nào cho pipeline.
- **Quyền trong database:** ban đầu dbt báo lỗi `must be owner of view`, vì 11 view khôi phục từ dump thuộc user `postgres`. Em chuyển chúng sang `pipeline`, và dbt chạy thành công từ 02:20 cùng ngày.

Pipeline đọc API key từ file `.env.prod` trên máy chủ. Parameter Store là nơi lưu các giá trị này ở dạng mã hoá.

Phần [workshop]({{< relref "/5-workshop" >}}) hướng dẫn từng bước các chủ đề này.

### Phân công phần AWS

| Thành viên | Dịch vụ AWS |
|---|---|
| Hưng (em) | VPC, STS, Systems Manager |
| Kiên (trưởng nhóm) | EC2, RDS, IAM |
| Linh | CloudWatch, SNS, S3 Lifecycle |
| Gia | Glue, Athena, Budgets |

## 5. Tiến độ

Thời gian thực tập từ 17/10/2026 đến 01/01/2027. Các ngày đến 21/12 lấy từ lịch sử Git; ngày 24/12 là việc em làm trên AWS.

| Ngày | Cột mốc | Trạng thái |
|---|---|---|
| 19/11/2026 | Tài liệu kiến trúc và bộ khung dự án | Xong |
| 14/12/2026 | API danh mục, giao diện web, API quản trị | Xong |
| 15/12/2026 | Thiết lập container, CI/CD, chính sách IAM đầu tiên | Xong |
| 17/12/2026 | Pipeline, model dbt, analytics-service | Xong |
| 18/12/2026 | Bàn giao dữ liệu; gộp phần dữ liệu vào nhánh integration | Xong |
| 19/12/2026 | Thêm workflow thử đăng nhập từ GitHub vào AWS | Đã thêm; kết quả TODO |
| 21/12/2026 | Cấu hình triển khai, log và lập lịch | Nằm trên một nhánh tính năng, chưa gộp tính đến 24/12 |
| 24/12/2026 | Bật pipeline trên EC2; dbt chạy thành công trên RDS; lần chạy hằng ngày đầu tiên trên AWS | Xong, trừ bước dump |
| TODO | Nghiệm thu production | TODO |
| TODO | Mở rộng: IGDB, SteamSpy, Prefect | Chưa bắt đầu |

## 6. Ngân sách

Nguyên tắc của nhóm là chỉ dùng trong phạm vi AWS credit. Dự kiến đặt cảnh báo AWS Budgets ở mức 50% và 80%.

**Đây là ước tính, không phải hoá đơn.** Hiện chưa có hoá đơn thật. Đơn giá là giá on-demand tại Sydney trong bảng giá công khai của AWS, tra ngày 24/12/2026. Một tháng tính 730 giờ, chưa trừ credit và chưa gồm thuế.

| Hạng mục | Số lượng | Đơn giá (USD) | Mỗi tháng (USD) |
|---|---|---|---|
| EC2 `t3.small`, Linux | 730 giờ | 0,0264 / giờ | 19,27 |
| RDS PostgreSQL `db.t4g.micro`, Single-AZ | 730 giờ | 0,025 / giờ | 18,25 |
| Ổ lưu trữ RDS | 20 GB (theo kế hoạch) | 0,138 / GB | 2,76 |
| Địa chỉ IPv4 công khai | 1 địa chỉ, 730 giờ | 0,005 / giờ | 3,65 |
| **Tạm tính** | | | **43,93** |
| Ổ đĩa EC2 (gp3) | TODO: dung lượng | 0,096 / GB | TODO |
| Amazon S3 Standard | TODO: dung lượng | 0,025 / GB | TODO |
| CloudWatch, truyền dữ liệu | TODO | TODO | TODO |

**TODO:** đối chiếu với hoá đơn thật đầu tiên.

## 7. Đánh giá rủi ro

| Rủi ro | Ảnh hưởng | Cách xử lý |
|---|---|---|
| Việc thu thập số người chơi bị dừng | Không lấy lại được các giờ bị thiếu | Đã xảy ra một lần, xem bên dưới. Theo dõi các lần chạy và cảnh báo khi dữ liệu ngừng cập nhật |
| API nguồn giới hạn hoặc chặn yêu cầu | Dữ liệu trễ hoặc thiếu | Giới hạn tốc độ theo nguồn, thử lại, chỉ chạy một bộ lập lịch |
| Nguồn đổi định dạng phản hồi | Nạp lỗi hoặc sai giá trị | Giữ phản hồi gốc; kiểm tra kết quả bằng dbt |
| Chưa đủ lịch sử cho chỉ số xu hướng | Ban đầu chưa có số liệu tăng trưởng | Báo "chưa đủ dữ liệu" đến khi đủ số ngày |
| Lộ thông tin xác thực | Truy cập trái phép | Dùng thông tin xác thực tạm thời, Parameter Store, không để bí mật trong Git |
| Database truy cập được từ internet | Mất hoặc bị đánh cắp dữ liệu | Subnet riêng tư và security group chỉ cho phép ứng dụng |
| Chi phí vượt credit | Phải dừng dịch vụ | Cảnh báo ngân sách và xoá tài nguyên không dùng |
| Phiên bản client và server PostgreSQL khác nhau | Bước dump hằng ngày bị lỗi | Dùng client khớp phiên bản với RDS |
| Đối tượng khôi phục từ dump thuộc sai user database | dbt không thay được view | Sau mỗi lần khôi phục, kiểm tra chủ sở hữu của cả bảng và view |

### Hạn chế hiện tại

- **Thiếu dữ liệu người chơi.** Không có dữ liệu từ 17:08 ngày 18/12 đến 00:05 ngày 24/12/2026 (giờ Việt Nam). Steam chỉ trả về số người chơi hiện tại, nên không lấy bù được.
- **Nguồn chưa thu thập.** IGDB và SteamSpy chưa có dữ liệu.
- **Chỉ số tăng trưởng 7 ngày cần 14 ngày dữ liệu.** Tính từ lúc chạy lại ngày 24/12, đủ 14 ngày liên tục là 07/01/2027, sau khi kỳ thực tập kết thúc. Công thức chỉ xét thời gian từ lần ghi đầu tiên, nên con số có thể hiện ra từ 31/12. Khi đó nó so với một tuần thiếu phần lớn dữ liệu, nên chưa đáng tin.
- **API key nằm trong file.** Pipeline đọc key từ `.env.prod` trên máy chủ, chưa đọc thẳng từ Parameter Store.
- **Bước dump hằng ngày bị lỗi.** Ngày 24/12, bước cuối `dump_core_marts` không chạy được. Nguyên nhân chưa được xác nhận. Một khả năng là image pipeline cài `pg_dump` 16, còn server chạy PostgreSQL 18. Lỗi này không ảnh hưởng web.
- **Ngân sách là ước tính.** Em chưa đối chiếu với hoá đơn thật.

## 8. Kết quả kỳ vọng

| Kết quả kỳ vọng | Minh chứng đến hiện tại |
|---|---|
| Theo dõi 1.000 game | Lấy số người chơi mỗi giờ trên AWS từ 00:05 ngày 24/12 |
| Dữ liệu tin cậy, có kiểm thử | Lần chạy hằng ngày đầu tiên trên AWS, ngày 24/12: dbt thành công 151/151 |
| Lịch sử giá | 995/1.000 game có giá hiện tại trong bản dump ngày 18/12 |
| API phân tích | Đã xây và kiểm tra 7 endpoint trên máy cá nhân |
| Triển khai AWS an toàn | Đã dùng Session Manager và quyền tạm thời; minh chứng phần mạng TODO |
| Chỉ số xu hướng | Chưa có: cần 14 ngày dữ liệu |

**Giá trị lâu dài.** Lịch sử số người chơi càng dài càng hữu ích, và cấu trúc hiện tại có thể nhận thêm nguồn và khu vực mới.
