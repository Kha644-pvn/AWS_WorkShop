---
title: "Worklog Tuần 4"
date: 2024-01-01
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

## SES, CloudWatch và kiểm soát chi phí

**22/10/2026–28/10/2026**

Lịch dự kiến. Các đầu ra bên dưới là mục tiêu của tuần.

## Mục tiêu

Tìm hiểu điều kiện gửi email thử, cách chẩn đoán lỗi và nguyên tắc dự toán cho lab.

## Công việc theo ngày

| Ngày dự kiến | Công việc |
| --- | --- |
| 22/10/2026 | Đọc giới hạn SES Sandbox theo Region và cách xác minh địa chỉ gửi, nhận. |
| 23/10/2026 | Tìm hiểu mailbox simulator và phân biệt SES chấp nhận yêu cầu với email tới hộp thư. |
| 26/10/2026 | Tìm hiểu CloudWatch Logs, metrics và alarms cho Lambda, SQS và luồng gửi email. |
| 27/10/2026 | Tìm hiểu SNS email, thao tác xác nhận subscription và cách lần theo correlationId trong log. |
| 28/10/2026 | Tập liệt kê đơn vị tính phí cho Lambda, DynamoDB, SQS, SES, CloudWatch và các tài nguyên liên quan. |

## Đầu ra dự kiến

Checklist xác minh SES, bảng metric cần quan sát và danh sách dữ liệu đầu vào cho dự toán.

## Tài liệu tham khảo

- [Amazon SES sandbox and production access](https://docs.aws.amazon.com/ses/latest/dg/request-production-access.html)
- [Amazon CloudWatch alarms](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch_Alarms.html)
- [Monitoring costs with AWS Budgets](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-managing-costs.html)
- [AWS Pricing Calculator](https://docs.aws.amazon.com/pricing-calculator/latest/userguide/getting-started.html)
