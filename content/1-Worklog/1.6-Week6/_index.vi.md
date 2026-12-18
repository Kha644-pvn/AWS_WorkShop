---
title: "Worklog Tuần 6"
date: 2024-01-01
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

## Nối EventBridge, Dispatcher và hàng đợi

**05/11/2026–11/11/2026**

Lịch dự kiến. Các đầu ra bên dưới là mục tiêu của tuần.

## Mục tiêu

Nối phần tạo cảnh báo của TV1 với đường gửi của TV4 theo hợp đồng sự kiện v3.2.

## Công việc theo ngày

| Ngày dự kiến | Công việc |
| --- | --- |
| 05/11/2026 | Chốt trường cần thiết của PriceTargetCrossed với TV1, gồm khóa chống trùng và correlationId. |
| 06/11/2026 | Định nghĩa custom bus, rule, quyền gọi target và nhánh lỗi chuyển sự kiện. |
| 09/11/2026 | Cấu hình SQS FIFO với một MessageGroupId, Email DLQ và redrive policy. |
| 10/11/2026 | Thiết kế Dispatcher ghi có điều kiện DeliveryLogs và enqueue lại khi mục vẫn ở PENDING. |
| 11/11/2026 | Kiểm tra mỗi sự kiện tạo đúng message, thử enqueue lỗi và gửi lặp trên fixture. |

## Đầu ra dự kiến

Hợp đồng PriceTargetCrossed, cấu hình bus/rule, chính sách queue và ca retry có thể lặp lại.

## Tài liệu tham khảo

- [Amazon EventBridge event buses](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-event-bus.html)
- [Using Lambda with Amazon SQS](https://docs.aws.amazon.com/lambda/latest/dg/with-sqs.html)
- [Amazon SQS dead-letter queues](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-dead-letter-queues.html)
- [Phân công và nghiệm thu trong Proposal AgriPulse](../../2-proposal/index.html)
