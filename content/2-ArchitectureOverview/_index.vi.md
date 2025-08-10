---
title : "Tổng quan về dự án"
date: 2025-08-03
weight : 2 
chapter : false
pre : " <b> 2. </b> "
---

{{% notice info %}}
Bạn cần đăng ký 1 Tài khoản Stripe và cài đặt PayloadCMS..
{{% /notice %}}

1. Frontend: Next.js + shadcn/ui và Deploy trên Vercel
2. Backend: Payload CMS quản lý đơn hàng, người dùng, sản phẩm
3. Payment: Stripe thực hiện thanh toán
4. Tích hợp AWS
   + S3 bucket: Lưu trữ hình ảnh đã tải lên
   + EventBridge: Nhận webhook từ Stripe
   + Lambda: Theo dõi các đơn hàng thành công
   + IAM: Truy cập phi tập trung giữa các dịch vụ

![VPC](/images/architecture_overview.png)