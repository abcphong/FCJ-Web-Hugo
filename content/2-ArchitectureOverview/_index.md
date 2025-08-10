---
title : "Architecture Overview "
date: 2025-08-03
weight : 2
chapter : false
pre : " <b> 2. </b> "
---

{{% notice info %}}
You need to register 1 Stripe Account and install PayloadCMS.
{{% /notice %}}
1. Frontend: Next.js + shadcn/ui and Deploy on Vercel
2. Backend: Payload CMS manage orders, users, products
3. Payment: Stripe execute payment
4. AWS Integration
    + S3 bucket: Store uploaded images
    + EventBridge: Receive webhook from Stripe
    + Lambda: Keep track successful order
    + IAM: decentrialized access between service

![Overview](/images/architecture_overview.png)