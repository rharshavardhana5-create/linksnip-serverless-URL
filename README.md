LinkSnip README
Copy everything below the line into a file named README.md in your GitHub repo. Replace the live link placeholder with your real S3 website endpoint.
LinkSnip: Serverless URL Shortener
A mini bit.ly built on AWS, with click counting planned. Built as part of the SkillMe remote Cloud (AWS) internship.
Live demo
http://linksnip-harshavardhana.s3-website-ap-southeast-2.amazonaws.com
Note: S3 website links use http, so the browser may show a not secure warning.
Screenshot
See screenshot.png in this repo for the landing page.
Week 1: what I did
• Created an AWS account on the Free plan and enabled MFA on the root user
• Set up a zero-spend budget alert in AWS Budgets, verified by email
• Built the landing page with HTML, CSS and JavaScript: a URL input, a Shorten button, a placeholder result without page reload, and a Copy button
• Hosted the page on Amazon S3 static website hosting in region ap-southeast-2 (Sydney), with a public-read bucket policy
Architecture plan
1.  The browser loads the landing page from S3.
2.  When you click Shorten, the page calls an API (Amazon API Gateway).
3.  A Lambda function creates a random short code.
4.  A DynamoDB table stores the short code and the long URL.
5.  Visiting a short link calls a second Lambda function, which looks up the code and redirects with a 302.
Roadmap
• Week 2: Lambda and API Gateway for shorten and redirect
• Week 3: DynamoDB storage, validation, least-privilege IAM
• Week 4: click analytics, custom aliases, cleanup
Tech
HTML, CSS, JavaScript, Amazon S3 (now); AWS Lambda, API Gateway, DynamoDB (coming).
Cost
Built on the AWS Free plan with a zero-spend budget alert to avoid surprise charges.
