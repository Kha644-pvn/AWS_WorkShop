---
title: "Worklog Tuần 3"
date: 2024-01-01
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

## EventBridge, SQS và xử lý lỗi

**15/10/2026–21/10/2026**

Lịch dự kiến. Các đầu ra bên dưới là mục tiêu của tuần.

## Mục tiêu

Phân biệt bus, Scheduler, DynamoDB Streams và hàng đợi trong kiến trúc dự án.

## Công việc theo ngày

| Ngày dự kiến | Công việc |
| --- | --- |
| 15/10/2026 | Tìm hiểu EventBridge bus, event pattern và target cho sự kiện PriceTargetCrossed. |
| 16/10/2026 | Tìm hiểu Scheduler và cách tách lỗi chuyển sự kiện khỏi lỗi Lambda xử lý bất đồng bộ. |
| 19/10/2026 | So sánh SQS Standard và FIFO, xem MessageGroupId, visibility timeout và retention. |
| 20/10/2026 | Đọc cách Lambda poll SQS và cách thiết lập redrive cho message lỗi lặp. |
| 21/10/2026 | Lập bảng phân biệt Ops DLQ và Email DLQ, gồm nguồn lỗi và cách phát lại phù hợp. |

## Đầu ra dự kiến

Sơ đồ các tầng retry và bảng lựa chọn cách khôi phục cho từng nguồn lỗi.

## Tài liệu tham khảo

- [Amazon EventBridge event buses](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-event-bus.html)
- [EventBridge Scheduler schedule types](https://docs.aws.amazon.com/scheduler/latest/UserGuide/schedule-types.html)
- [Using Lambda with Amazon SQS](https://docs.aws.amazon.com/lambda/latest/dg/with-sqs.html)
- [Lambda failure handling for DynamoDB Streams](https://docs.aws.amazon.com/lambda/latest/dg/services-dynamodb-errors.html)
