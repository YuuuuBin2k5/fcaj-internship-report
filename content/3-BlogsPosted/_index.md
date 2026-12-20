---
title: "Blog Posts"
weight: 3
chapter: false
pre: "<b>3. </b>"
---

Our OmniInbox team worked together on the first three posts. The second relates most closely to my frontend work. It taught me to inspect the response body because even an HTTP `200` response can contain HTML when the app expects JSON.

In the fourth post, I connect Dương Trung Nam’s email example to the way OmniInbox handles message retries.

### [Blog 1 – Optimizing a serverless backend for 3 million requests a month](3.1-blog1/)

Our team compared two configurations for an online store in the Singapore Region using AWS Pricing Calculator. Four changes brought the estimated monthly cost down from **USD 62.26 to USD 12.73**. The article explains why we also chose DynamoDB on-demand capacity despite a USD 0.37 increase.

### [Blog 2 – The frontend works, so why is the API returning HTML?](3.2-blog2/)

A product request returns `200 OK`, yet React fails to parse the JSON. Our team traces the response from API Gateway through CloudFront to explain why the browser receives `index.html` and how to preserve API errors when the frontend and API share a domain.

### [Blog 3 – How Amazon CloudFront reduces origin load during a game launch like GTA VI](3.3-blog3/)

If 10,000 players request the same chunk of a game while the cache is empty, how many requests reach the origin? Our team looks at traffic from the GTA VI launch and uses an AWS example to explain how CloudFront combines requests and caches data across multiple tiers to reduce the load on Amazon S3.

### [Blog 4 – Moving recurring jobs from crontab on EC2 to EventBridge Scheduler and AWS Lambda](3.4-blog4/)

What happens to a scheduled email when an application scales from one EC2 instance to three? Trung Nam’s example helped me understand why scheduling and duplicate prevention need separate checks.
