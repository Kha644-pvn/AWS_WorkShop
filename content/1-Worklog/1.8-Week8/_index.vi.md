---
title: "Worklog Tuần 8"
date: 2024-01-01
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

## Kiểm thử lỗi, chống trùng và phục hồi

**19/11/2026–25/11/2026**

Lịch dự kiến. Các đầu ra bên dưới là mục tiêu của tuần.

## Mục tiêu

Kiểm tra hành vi của hai DLQ và điều kiện phục hồi an toàn.

## Công việc theo ngày

| Ngày dự kiến | Công việc |
| --- | --- |
| 19/11/2026 | Lập ca kiểm thử gửi lặp cùng triggerKey và ca lỗi giữa ghi PENDING với enqueue. |
| 20/11/2026 | Mô phỏng lỗi Notifier để kiểm tra redrive sang Email DLQ và điều kiện chạy lại. |
| 23/11/2026 | Mô phỏng worker mất trạng thái khi đang SENDING, kiểm tra UNKNOWN và cách đối soát trước khi gửi lại. |
| 24/11/2026 | Phối hợp TV3 diễn tập lỗi EconomicsEngine, tra Ops DLQ và xác minh quy trình recompute_all. |
| 25/11/2026 | Phối hợp TV1 chạy thử replay_price, kiểm tra điều kiện chống trùng và bỏ qua cảnh báo đã quá hạn. |

## Đầu ra dự kiến

Ma trận lỗi và kết quả thực tế, kèm runbook tách riêng Ops DLQ và Email DLQ.

## Tài liệu tham khảo

- [Lambda failure handling for DynamoDB Streams](https://docs.aws.amazon.com/lambda/latest/dg/services-dynamodb-errors.html)
- [Amazon SQS dead-letter queues](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-dead-letter-queues.html)
- [Using Lambda with Amazon SQS](https://docs.aws.amazon.com/lambda/latest/dg/with-sqs.html)
- [Phân công và nghiệm thu trong Proposal AgriPulse](../../2-proposal/index.html)
