---
title: "Worklog Tuần 7"
date: 2024-01-01
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

## Gửi email qua Notifier và SES Sandbox

**12/11/2026–18/11/2026**

Lịch dự kiến. Các đầu ra bên dưới là mục tiêu của tuần.

## Mục tiêu

Hoàn thiện đường gửi thử và đối soát các trạng thái của DeliveryLogs.

## Công việc theo ngày

| Ngày dự kiến | Công việc |
| --- | --- |
| 12/11/2026 | Xác minh danh tính SES và người nhận thử đã đồng ý trong đúng Region. |
| 13/11/2026 | Gắn FIFO làm event source cho Notifier, cấu hình batch size, timeout, visibility timeout và nhịp gửi. |
| 16/11/2026 | Kiểm lại opt-in và độ mới, dùng ghi có điều kiện khi chuyển PENDING sang SENDING. |
| 17/11/2026 | Ghi ACCEPTED cùng SES MessageId, phân biệt lỗi tạm thời, FAILED, SKIPPED và UNKNOWN. |
| 18/11/2026 | Thử luồng vượt mục tiêu bằng hộp thư đã xác minh hoặc SES simulator, lưu log và trạng thái nhận thư thật khi có. |

## Đầu ra dự kiến

Cấu hình SES/Notifier, bảng trạng thái DeliveryLogs và bằng chứng gửi thử khi chạy.

## Tài liệu tham khảo

- [Amazon SES sandbox and production access](https://docs.aws.amazon.com/ses/latest/dg/request-production-access.html)
- [Amazon SES mailbox simulator](https://docs.aws.amazon.com/ses/latest/dg/send-an-email-from-console.html)
- [Using Lambda with Amazon SQS](https://docs.aws.amazon.com/lambda/latest/dg/with-sqs.html)
- [Phân công và nghiệm thu trong Proposal AgriPulse](../../2-proposal/index.html)
