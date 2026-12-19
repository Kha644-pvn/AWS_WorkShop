---
title: "Event 1"
date: 2026-11-14
weight: 1
chapter: false
pre: " <b> 4.1. </b> "
---

# Cloud Mastery

**Tên sự kiện:** Cloud Mastery

**Thời gian:** 9:00 ngày 14/11/2026

**Địa điểm:** Tầng 26, tòa nhà Bitexco, số 02 đường Hải Triều, phường Sài Gòn, thành phố Hồ Chí Minh

**Vai trò trong sự kiện:** Người tham dự

[Xem 3 ảnh sự kiện](#một-số-hình-ảnh-khi-tham-gia-sự-kiện)

## Mục đích sự kiện

Buổi chia sẻ giúp tôi hình dung những gì cần chuẩn bị để đưa một AI agent từ bản thử nghiệm vào vận hành. Nội dung đi từ môi trường chạy trên AWS đến cách giới hạn quyền, chọn dữ liệu đầu vào và theo dõi từng bước xử lý.

## Danh sách diễn giả

Phúc Khang, Duy Khánh cùng một số anh chị diễn giả khác.

## Nội dung nổi bật

- Nền tảng chạy agent. AgentCore Runtime đảm nhiệm việc chạy và mở rộng agent, cách ly từng phiên bằng microVM và hỗ trợ tác vụ kéo dài cũng như giao tiếp giữa các agent qua A2A. AgentCore Memory giữ thông tin cần dùng trong phiên và lưu lại những dữ kiện, tùy chọn hoặc bản tóm tắt có ích cho các phiên sau.
- Quyền từ người dùng đến công cụ. AgentCore Gateway đưa các API, hàm AWS Lambda và máy chủ MCP vào danh sách công cụ của agent. Gateway kiểm tra danh tính ở chiều vào, còn AgentCore Identity hỗ trợ việc cấp thông tin xác thực ở chiều ra. Điểm tôi chú ý là mỗi lần gọi cần tuân theo quyền của người dùng hiện tại và giới hạn của công cụ đích.
- Chuẩn bị ngữ cảnh cho từng yêu cầu. Agent có thể kết hợp thông tin trong phiên với bộ nhớ dài hạn và dữ liệu truy xuất từ Knowledge Bases. Chọn các đoạn liên quan trước khi gửi cho mô hình giúp giữ câu trả lời sát yêu cầu, đồng thời hạn chế độ trễ và số token.
- Điều phối bằng Strands. Phần này minh họa cách tổ chức vòng lặp giữa mô hình và công cụ, đặt điều kiện cho các thao tác, xử lý lỗi và đưa con người vào bước duyệt khi cần.
- Theo dõi quá trình vận hành. AgentCore Observability thu thập dấu vết thực thi, nhật ký và chỉ số. Qua OpenTelemetry, Amazon CloudWatch và AWS X-Ray, nhóm vận hành có thể lần theo một yêu cầu để xem công cụ nào được gọi, bước nào chậm và lỗi phát sinh ở đâu.

## Những gì học được

- Khi thiết kế agent, tôi có thể tách phần xử lý nghiệp vụ khỏi các trách nhiệm vận hành như chạy phiên, lưu bộ nhớ và theo dõi lỗi.
- Tôi cần xác định quyền tối thiểu của từng người dùng và kiểm tra quyền tại lớp Gateway, Identity cũng như dịch vụ đích. JWT và OAuth hỗ trợ xác thực và ủy quyền trong luồng này.
- Tôi sẽ giữ trạng thái phiên và phần ghi nhớ dài hạn ở những nơi phù hợp. Với thao tác nhạy cảm, tôi có thể yêu cầu xác nhận của con người và dùng trace để tìm nguyên nhân nếu luồng xử lý gặp lỗi.

## Ứng dụng vào công việc

Với dự án FCAJ Hackathon System, tôi đề xuất bắt đầu từ một luồng AI cụ thể. Trước hết, nhóm có thể xác định vai trò nào được gọi từng công cụ và xem dữ liệu nào. Sau đó, nhóm có thể giới hạn ngữ cảnh theo yêu cầu và gắn mã theo dõi xuyên suốt các bước để biết lỗi xảy ra ở bước truy xuất, gọi mô hình hay thực thi công cụ. Đây là hướng áp dụng dự kiến cho dự án.

## Một số hình ảnh khi tham gia sự kiện

![Sơ đồ kiến trúc AWS trên màn hình trình chiếu](../../../images/4-EventParticipated/cloud-mastery-event-1/aws-architecture.jpg)

![Phần trình bày về phân quyền trong AgentCore Gateway](../../../images/4-EventParticipated/cloud-mastery-event-1/agentcore-gateway.jpg)

![Ảnh check-in tại sự kiện Cloud Mastery](../../../images/4-EventParticipated/cloud-mastery-event-1/check-in.jpg)
