---
title: "Blog Posts"
weight: 3
chapter: false
pre: "<b>3. </b>"
---

These three posts are a team effort by OmniInbox. The second one relates most closely to my work on the frontend. I learned to check the response body because a successful request can still return an HTML page when the interface expects JSON.

### [Blog 1 – Optimizing a serverless backend for 3 million requests a month](3.1-blog1/)

Our team compared two configurations for an online store in the Singapore Region using AWS Pricing Calculator. Four changes brought the estimated monthly cost down from **USD 62.26 to USD 12.73**. The article explains why we also chose DynamoDB on-demand capacity despite a USD 0.37 increase.

### [Blog 2 – The frontend works, so why is the API returning HTML?](3.2-blog2/)

A product request returns `200 OK`, yet React fails to parse the JSON. Our team traces the response from API Gateway through CloudFront to explain why the browser receives `index.html` and how to preserve API errors when the frontend and API share a domain.

### [Blog 3 – How Amazon CloudFront reduces origin load during a game launch like GTA VI](3.3-blog3/)

If 10,000 players request the same chunk of a game while the cache is empty, how many requests reach the origin? Our team looks at traffic from the GTA VI launch and uses an AWS example to explain how CloudFront combines requests and caches data across multiple tiers to reduce the load on Amazon S3.
