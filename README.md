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
6.  
7.  ## Week 2: Shorten and redirect API

- Lambda `shorten` (Python): reads `url` from the request body and returns a random 6-character code
- Lambda `redirect` (Python): reads `code` from the path and returns a 302 with a `Location` header, using a small hardcoded dictionary for now. Unknown codes return a 404
- HTTP API (API Gateway) with `POST /shorten` and `GET /{code}`, CORS enabled for the website
- The landing page calls `POST /shorten` with fetch and shows the returned short link
- Requests and errors are visible in CloudWatch Logs

### Why new codes don't redirect yet

Lambda functions don't share memory, and each invocation can run in a fresh environment. A code created by `shorten` is never seen by `redirect`, so only the hardcoded codes (`abc123`, `aws123`) redirect. Week 3 fixes this by storing links in DynamoDB.
Roadmap
## Week 3: DynamoDB storage and validation

- DynamoDB table `links` (partition key `code`, on-demand capacity) stores `code`, `longUrl` and `createdAt`
- `shorten` saves each link with `put_item`. A conditional write (`attribute_not_exists(code)`) means an existing code is never overwritten, and it retries with a new code on a clash
- `redirect` looks the code up with `get_item` and returns a 302. Unknown codes still return a 404
- Least-privilege IAM: the `shorten` role can only do `dynamodb:PutItem` and the `redirect` role can only do `dynamodb:GetItem`, both on the `links` table only
- Input validation in `shorten`: the URL must start with `http://` or `https://`, be under 2048 characters, and not point to the API itself. Otherwise it returns a 400 with a clear message, shown on the landing page
- Database errors are caught and returned as friendly 500 responses
- Any short link now works from any browser or device

• Week 4: click analytics, custom aliases, cleanup
Tech
HTML, CSS, JavaScript, Amazon S3 (now); AWS Lambda, API Gateway, DynamoDB (coming).
Cost
Built on the AWS Free plan with a zero-spend budget alert to avoid surprise charges.
