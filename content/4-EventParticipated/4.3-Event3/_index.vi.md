---
title: "Event 3"
date: 2026-12-12
weight: 2
chapter: false
pre: " <b> 4.3. </b> "
---

# Cloud Mastery 1

**Tên sự kiện:** Cloud Mastery 1

**Thời gian:** 9:00 ngày 12/12/2026

**Địa điểm:** Tầng 26, tòa nhà Bitexco, số 02 đường Hải Triều, phường Sài Gòn, thành phố Hồ Chí Minh

**Vai trò trong sự kiện:** Người tham gia

## Mục đích sự kiện

Cung cấp góc nhìn thực tế từ doanh nghiệp (ở mức độ kiến thức chuyên sâu AWS 300+ đến 400), giúp sinh viên thấy rõ sự khác biệt giữa việc chạy bài lab/đồ án nhỏ trên môi trường đơn lẻ với bài toán vận hành hạ tầng quy mô lớn, bảo mật cao như thương mại điện tử hay ngân hàng.

Trang bị tư duy nền tảng và các từ khóa kỹ thuật cốt lõi (CloudOps, DevSecOps, Platform Engineering, Chaos Engineering, Multi-Account Networking, High Availability) để sinh viên làm hành trang ứng tuyển và thích nghi khi bước vào doanh nghiệp.

## Danh sách diễn giả

Duy Khánh, Phúc Khang, Nguyễn Văn Duy Khiêm, Anh Hiếu

## Nội dung nổi bật

### Session 1 – From Secure Code to Safe Release

- Tổng quan về CloudOps: quản lý chi phí, hạ tầng (IaC/template), phân quyền (IAM), quản trị tuân thủ (Governance với SCP, AWS Config, tag bắt buộc), giám sát, bảo mật và mạng.
- Bảo mật sớm theo mô hình Shift Left Security (24:25): sử dụng Snyk (23:08) để quét lỗ hổng mã nguồn tĩnh (SQL injection, prompt injection), kiểm tra CVE trong thư viện/dependency và gợi ý bản vá, quét container base image và cấu hình IaC (như phát hiện ACL public read).
- Các chiến lược deploy an toàn (27:02): phân tích rủi ro của Big Bang và so sánh Rolling (chậm khi deploy/rollback), Blue/Green (chuyển traffic và rollback nhanh nhưng tốn gấp đôi hạ tầng), Canary (triển khai cuốn chiếu theo tỷ lệ 1% → 5% → 10% → 25% → 50% → 100%).
- Tách bạch Deploy và Release (32:52): sử dụng Feature Flag với LaunchDarkly để bật/tắt tính năng tức thì hoặc mở giới hạn theo nhóm người dùng, giúp rollback nhanh mà không cần deploy lại.

### Session 2 – Từ CloudOps truyền thống đến CloudOps tự động hóa: Build – Break – Heal

- Đặt bài toán qua ví dụ công ty CloudMart (50 Dev, 10 Test, 5 CloudOps Engineer, 20 microservices): nếu làm thủ công qua ticket, riêng việc tạo môi trường đã ngốn 150/200 giờ công mỗi tuần của đội CloudOps.
- Build – Standardize (49:24): Áp dụng Platform Engineering với Internal Developer Platform (Backstage) theo tư duy "Infrastructure is a product, not a ticket", tạo Golden Path (code mẫu, Dockerfile, Terraform, GitHub Actions dùng OIDC, ECS Fargate, ECR) đi kèm Guardrails (IAM, tag). Kết hợp Ephemeral Environments (52:58) tự tạo môi trường riêng cho mỗi Pull Request và tự terraform destroy khi đóng PR (có job dọn theo TTL).
- Break – Prove (55:28): Áp dụng Chaos Engineering với quy trình 4 bước (Steady state → Hypothesis → Inject fault → Observe) trên AWS Fault Injection Service (FIS) để chủ động gây lỗi có kiểm soát, giới hạn Blast Radius và đặt nút dừng khẩn cấp qua CloudWatch.
- Heal – Automate (01:01:45): Vòng lặp tự chữa lành 4 bước: Detect (CloudWatch Alarm theo dõi tỷ lệ lỗi) → Decide (EventBridge + Step Functions rẽ nhánh) → Act (Lambda/SSM Automation rollback ECS task definition hoặc chờ người duyệt nếu rủi ro cao) → Verify (đo lại tỷ lệ lỗi sau rollback).
- Hướng tới tương lai (01:09:44): Phân biệt 3 cấp độ Automation → AIOps → Agentic Ops (AI Agent chạy vòng lặp thu thập log/metric, dùng RAG tra cứu runbook nội bộ, đề xuất xử lý dưới giới hạn quyền IAM, luôn có con người duyệt hành động rủi ro và ghi nhật ký).

### Session 3 – Kết nối VPC đa tài khoản trong doanh nghiệp & Use case Ngân hàng

- Lý do tách nhiều AWS Account (Mobile app, Payment, Fraud, Lending, Data) để tuân thủ compliance và cô lập phạm vi ảnh hưởng; ôn lại VPC, CIDR, Subnet, Route Table, Security Group, NACL (lưu ý AWS giữ 5 IP mỗi subnet).
- VPC Peering (01:24:33): Kết nối riêng tư qua mạng AWS. Diễn giả cũng đề cập đến khả năng mã hóa lưu lượng trên phần cứng AWS Nitro trong các cấu hình được hỗ trợ. Tuy nhiên không có tính chất bắc cầu (non-transitive), không dùng chung được NAT/VPN qua peering, dễ phát sinh chi phí cross-AZ và khó quản lý khi số VPC tăng (10 VPC cần 45 peering, 20 VPC cần 190 peering).
- AWS Transit Gateway (TGW) (01:36:00): Đóng vai trò hub trung chuyển (ví dụ được trình bày từ 3 VPC trở lên, với giới hạn 5.000 attachment), chia sẻ giữa các account trong Organization qua AWS RAM. Hỗ trợ tách Route Table (Dev/Prod) bằng Association & Propagation, gom Egress VPC (NAT Gateway + Firewall tập trung), kết nối on-premise (Core Banking) qua Site-to-Site VPN hoặc Direct Connect, và kiểm tra gói tin tập trung qua Inspection VPC với Gateway Load Balancer (lưu ý bật Appliance Mode để tránh bất đối xứng luồng đi/về làm rớt gói tin). So sánh chi phí vận hành giữa Peering và TGW (ví dụ 10 VPC dùng TGW tốn khoảng $541/tháng nhưng quản trị tập trung hơn nhiều so với 45 peering).

### Session 4 – High Availability (HA) trong doanh nghiệp

- Trò chơi mở đầu "Sống hay Sập" với 4 kịch bản Multi-AZ chỉ ra các lỗi kinh điển: dùng chung NAT Gateway ở một AZ, cấu hình Health Check kiểm tra nhầm xuống Database làm ASG thay thế nhầm toàn bộ instance.
- Phân biệt 3 mức sự cố: tắt 1 instance → mất cả AZ → Gray failure ("lỗi xám") (health check vẫn báo xanh nhưng hệ thống thực tế đã sập hoặc treo).
- Các chỉ số thiết kế HA (02:08:08): tính độ sẵn sàng nối tiếp vs song song (5 thành phần độc lập, mỗi thành phần đạt 99,9%, khi mắc nối tiếp cho độ sẵn sàng khoảng 99,5%, tương đương gần 44 giờ gián đoạn mỗi năm), RTO, RPO, SLO/Error Budget, công thức Availability dựa trên MTBF và MTTR.

## Những gì học được

- Hiểu rõ sự khác biệt giữa Deploy (đưa mã nguồn mới lên hạ tầng) và Release (mở tính năng cho người dùng cuối), cùng cách dùng Feature Flag để giảm thiểu rủi ro khi ra mắt tính năng.
- Tiếp cận tư duy Shift Left Security và cách tích hợp quét bảo mật tự động (code, thư viện, container, IaC) ngay từ khâu viết code và CI/CD.
- Nắm được lộ trình hiện đại hóa vận hành Cloud: xem hạ tầng là sản phẩm tự phục vụ cho developer (Platform Engineering), chủ động kiểm chứng độ bền hệ thống (Chaos Engineering) và tự động hóa phát hiện – phản ứng – xác minh (Self-healing / Agentic Ops có kiểm soát).
- Phân biệt rõ khi nào nên dùng VPC Peering (ít VPC, kết nối điểm-điểm) và khi nào nên cân nhắc Transit Gateway (hệ thống đa tài khoản quy mô lớn, cần phân tách môi trường, kiểm soát tập trung qua Inspection/Egress VPC và kết nối Hybrid Cloud).
- Hiểu rằng thiết kế High Availability không chỉ là vẽ thêm một AZ trên sơ đồ mà phải tính toán kỹ Static Stability, tránh điểm phụ thuộc ẩn (single point of failure ở NAT/DB/Health Check), phân biệt Data Plane với Control Plane và nhận diện "lỗi xám".

## Ứng dụng vào công việc

- Tích hợp bảo mật vào quy trình CI/CD: Đưa công cụ quét như Snyk (hoặc tương đương) vào GitHub Actions/pipeline để chặn sớm lỗ hổng thư viện (CVE), cấu hình sai IaC trước khi merge code.
- Chuẩn hóa triển khai & phát hành: Thay thế cách deploy đè trực tiếp (Big Bang) bằng Blue/Green hoặc Canary kết hợp Feature Flag khi làm sản phẩm có người dùng thật, giúp dễ dàng tắt tính năng lỗi hoặc rollback nhanh.
- Xây dựng môi trường phát triển linh hoạt: Áp dụng Terraform và Ephemeral Environments theo từng Pull Request để tránh xung đột khi nhiều thành viên cùng test trên một môi trường staging chung, đồng thời cài đặt TTL dọn tài nguyên để tránh lãng phí chi phí Cloud.
- Thiết kế mạng & phân tách tài khoản bài bản: Khi xây dựng hệ thống nhiều dịch vụ hoặc cho doanh nghiệp, quy hoạch dải CIDR ngay từ đầu để không trùng lặp; áp dụng mô hình Multi-Account kết hợp Transit Gateway, Egress VPC và Inspection VPC (bật Appliance Mode nếu dùng Gateway Load Balancer với firewall).
- Rà soát lại kiến trúc HA và giám sát: Cấu hình CloudWatch Alarm theo tỷ lệ lỗi thay vì số lỗi tuyệt đối; kiểm tra lại ALB Health Check (chỉ chấp nhận mã 200 hợp lệ thay vì dải 200–499, không trỏ health check phụ thuộc thẳng vào DB chậm) và áp dụng dự phòng tải theo nguyên tắc Static Stability.

## Trải nghiệm tại sự kiện

Tham gia buổi workshop Cloud Mastery 1 mang lại cảm giác rất gần gũi nhưng cũng đầy "choáng ngợp" tích cực bởi lượng kiến thức thực chiến dày đặc, đi thẳng vào những bài toán mà sinh viên ít khi thấy trong các bài lab thông thường.

Không khí hội trường khá sôi nổi và cởi mở nhờ cách dẫn dắt tự nhiên của các anh diễn giả từ FCAJ và doanh nghiệp: liên tục có câu hỏi trắc nghiệm giơ tay, những ví dụ ẩn dụ dễ nhớ (như ở chung phòng trọ vs thuê tầng riêng trong tòa nhà khi nói về multi-account, hay xây lan can trên cầu để nói về Guardrails), và đặc biệt là phần trò chơi "Sống hay Sập" giơ tay trái/phải của anh Hiếu khiến cả khán phòng phải suy nghĩ và tranh luận liên tục về từng bẫy kiến trúc.

Dù buổi chia sẻ kéo dài gần 3 tiếng đến hơn 11 giờ trưa với những chủ đề khá nặng ở mức 300–400 (có lúc khán giả hơi trầm trước các công thức tính độ sẵn sàng hay kiến trúc ngân hàng), các diễn giả vẫn giữ được nhịp tương tác và nhắc nhở rất thực tế rằng sinh viên chưa cần thuộc hết ngay mà hãy ghi lại các keyword làm kim chỉ nam cho chặng đường đi làm sắp tới.

Điểm nhấn thú vị nhất khép lại sự kiện là màn Quiz đánh Boss tự chế của team: hơn 100 bạn cùng quét QR vào phòng, hồi hộp phối hợp "đồng lòng" trả lời 19 câu hỏi để hạ con boss cuối và vỡ òa khi vinh danh top 5 lên nhận nón, sticker AWS — tạo nên một cái kết vừa vui vẻ vừa gắn kết cho buổi workshop.

## Một số hình ảnh khi tham gia sự kiện

![Ảnh check-in tại workshop Cloud Mastery 1](../../../images/4-EventParticipated/cloud-mastery/check-in.jpg)

![Phần trình bày Build, Break, Heal](../../../images/4-EventParticipated/cloud-mastery/build-break-heal.jpg)

![Phần trình bày From Secure Code to Safe Release](../../../images/4-EventParticipated/cloud-mastery/secure-code-safe-release.jpg)
