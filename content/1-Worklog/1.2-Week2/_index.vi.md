---
title: "Worklog Tuần 2"
date: 2024-01-01
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

## API, danh tính và dữ liệu AgriPulse

**08/10/2026–14/10/2026**

Lịch dự kiến. Các đầu ra bên dưới là mục tiêu của tuần.

## Mục tiêu

Hiểu phần web, đăng nhập, sổ cái và trigger tính giá hòa vốn để xác định điểm tích hợp của TV4.

## Công việc theo ngày

| Ngày dự kiến | Công việc |
| --- | --- |
| 08/10/2026 | Tìm hiểu CloudFront, S3 private và Origin Access Control cho giao diện tĩnh. |
| 09/10/2026 | Đọc về Cognito và JWT authorizer của API Gateway HTTP API. |
| 12/10/2026 | Đối chiếu các route public, me và coop trong AgriPulse, cùng cách xác định quyền theo hộ và HTX. |
| 13/10/2026 | Tìm hiểu khóa DynamoDB, ghi có điều kiện và transaction giữa FarmEvents với CropSeasons. |
| 14/10/2026 | Theo dấu CropSeasons Stream đến EconomicsEngine và FarmInsights, ghi lại nơi cần log hoặc alarm. |

## Đầu ra dự kiến

Ghi chú ranh giới public/private, bảng luồng API, phiên bản đầu vào và điểm tích hợp vận hành.

## Tài liệu tham khảo

- [CloudFront Origin Access Control](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html)
- [JWT authorizers for API Gateway HTTP APIs](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-jwt-authorizer.html)
- [DynamoDB transaction APIs](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/transaction-apis.html)
