---
title: "Worklog Tuần 9"
date: 2024-01-01
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

## CloudWatch, SNS và runbook vận hành

**26/11/2026–02/12/2026**

Lịch dự kiến. Các đầu ra bên dưới là mục tiêu của tuần.

## Mục tiêu

Gắn cảnh báo có người nhận và ghi được bằng chứng từ log đến email SNS.

## Công việc theo ngày

| Ngày dự kiến | Công việc |
| --- | --- |
| 26/11/2026 | Định nghĩa log JSON theo correlationId và loại bỏ email, token, dữ liệu riêng của hộ khỏi log. |
| 27/11/2026 | Đặt alarm độ sâu Ops DLQ, Email DLQ và tuổi message cũ nhất của queue gửi. |
| 30/11/2026 | Đặt alarm lỗi EconomicsEngine/AlertEvaluator và trạng thái gửi FAILED/UNKNOWN theo đề xuất. |
| 01/12/2026 | Nối alarms với SNS, xác nhận subscription và ghi người nhận, bước xử lý đầu tiên cho từng alarm. |
| 02/12/2026 | Chạy diễn tập trên fixture có kiểm soát, lưu log, metric, trạng thái ALARM và thông báo SNS khi có. |

## Đầu ra dự kiến

Danh sách 5 alarm, runbook và minh chứng vận hành có thể đối chiếu theo correlationId.

## Tài liệu tham khảo

- [Amazon CloudWatch alarms](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch_Alarms.html)
- [Amazon SNS email subscribers](https://docs.aws.amazon.com/sns/latest/dg/sns-email-notifications.html)
- [Phân công và nghiệm thu trong Proposal AgriPulse](../../2-proposal/index.html)
