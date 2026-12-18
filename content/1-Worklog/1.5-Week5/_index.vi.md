---
title: "Worklog Tuần 5"
date: 2024-01-01
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

## Dựng khung SAM và IAM cho AgriPulse

**29/10/2026–04/11/2026**

Lịch dự kiến. Các đầu ra bên dưới là mục tiêu của tuần.

## Mục tiêu

Chuẩn bị môi trường fixture và live, kèm quyền riêng cho phần gửi email và vận hành.

## Công việc theo ngày

| Ngày dự kiến | Công việc |
| --- | --- |
| 29/10/2026 | Đối chiếu các đầu việc TV4 với nhóm, chốt Region Singapore và tên stack fixture/live. |
| 30/10/2026 | Dựng khung SAM với tham số môi trường, outputs, tags và các tài nguyên dùng chung. |
| 02/11/2026 | Lập ma trận IAM role → action → ARN cho Lambda, Scheduler, queue, log và SES. |
| 03/11/2026 | Rà soát dữ liệu mô phỏng, biến môi trường và cách kiểm tra secrets trước khi commit. |
| 04/11/2026 | Chạy validate/build, triển khai smoke stack fixture nếu có quyền AWS và lưu kết quả thực tế. |

## Đầu ra dự kiến

SAM skeleton, ma trận IAM, tham số fixture/live và bằng chứng smoke test khi thực hiện.

## Tài liệu tham khảo

- [Getting started with AWS SAM](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/serverless-getting-started.html)
- [IAM security best practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html)
- [Phân công và nghiệm thu trong Proposal AgriPulse](../../2-proposal/index.html)
