---
title: "Worklog Tuần 10"
date: 2024-01-01
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

## Dự toán AWS cho 100 và 300 hộ

**03/12/2026–09/12/2026**

Lịch dự kiến. Các đầu ra bên dưới là mục tiêu của tuần.

## Mục tiêu

Lập hai kịch bản chi phí AgriPulse v3.2 tại Singapore dựa trên giả định có thể rà soát.

## Công việc theo ngày

| Ngày dự kiến | Công việc |
| --- | --- |
| 03/12/2026 | Chốt giả định cho 100 và 300 hộ: request API, lượt Lambda, lượt cập nhật Stream và lượng email. |
| 04/12/2026 | Tính đầu vào cho dữ liệu DynamoDB, lưu trữ S3, SQS polling và CloudWatch logs/alarms. |
| 07/12/2026 | Nhập từng kịch bản vào AWS Pricing Calculator và ghi rõ Region, tháng tính, Free Tier nếu có. |
| 08/12/2026 | Xuất CSV riêng cho v3.2 và tách giả định ngoài AWS khỏi chi phí tài nguyên cloud. |
| 09/12/2026 | Rà soát ngưỡng AWS Budgets 5 USD/tháng và cảnh báo 50%/100% cho lab theo proposal. |

## Đầu ra dự kiến

Hai bản dự toán, bảng giả định và tệp xuất Calculator khi hoàn tất tính.

## Tài liệu tham khảo

- [AWS Pricing Calculator](https://docs.aws.amazon.com/pricing-calculator/latest/userguide/getting-started.html)
- [Monitoring costs with AWS Budgets](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-managing-costs.html)
- [Amazon SES sandbox and production access](https://docs.aws.amazon.com/ses/latest/dg/request-production-access.html)
- [Phân công và nghiệm thu trong Proposal AgriPulse](../../2-proposal/index.html)
