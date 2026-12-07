# AWS Concepts Quick Reference (Easy English)

## 1. Cloud Basics & Global Setup (1–8)

### 1. What is AWS and Cloud Computing?

AWS (Amazon Web Services) lets you rent computers, storage, and databases over the internet instead of buying physical hardware. You only pay for what you use, just like an electricity bill.

**Example:** Starting a website server on AWS in 2 minutes instead of buying a physical computer and keeping it running in your office.

### 2. What are Regions, Availability Zones (AZs), and Edge Locations?

* **Region:** A physical area in the world where AWS has data centers (e.g., Mumbai `ap-south-1`, N. Virginia `us-east-1`).

* **Availability Zone (AZ):** One or more separate data centers inside a Region with their own power and internet. If one AZ fails, others keep working.

* **Edge Location:** Small local cache centers around the world that deliver videos and websites faster to nearby users.

**Example:** Running your app in two Mumbai AZs keeps it safe from power cuts, while an Edge Location in Delhi loads images faster for local users.

### 3. What is the Shared Responsibility Model?

Security is shared between AWS and you:

* **AWS protects the cloud:** Physical buildings, hardware, servers, and network cables.

* **You protect what you put in the cloud:** Your data, passwords, firewall rules, and software updates.

**Example:** AWS locks the physical building where your S3 files live, while you make sure your S3 bucket is not accidentally set to "Public".

### 4. IaaS vs. PaaS vs. SaaS?

* **IaaS (Infrastructure):** You rent raw servers and manage the OS yourself (e.g., EC2).

* **PaaS (Platform):** You just upload your code; AWS manages the servers and updates (e.g., Elastic Beanstalk, Lambda).

* **SaaS (Software):** Ready-to-use software in your browser (e.g., Amazon WorkSpaces, Gmail).

### 5. What is AWS CloudTrail?

CloudTrail is like a security camera for your AWS account. It records who logged in, what they changed, when they did it, and from which IP address.

**Example:** Checking CloudTrail logs to find out which team member deleted a database yesterday.

### 6. What is AWS CloudWatch?

CloudWatch is a health monitor for your AWS resources. It tracks CPU usage, memory, and app logs, and sends alerts if something goes wrong.

**Example:** Sending an email alert or adding more servers automatically when CPU usage stays above 80% for 5 minutes.

### 7. What is Cost Explorer and AWS Budgets?

* **Cost Explorer:** Shows charts of how much money you spent on each AWS service and predicts future bills.

* **AWS Budgets:** Lets you set a spending limit and warns you before you cross it.

**Example:** Setting a $\$20$ monthly budget so AWS emails you when your bill reaches $\$16$ (80%).

### 8. What are Resource Tags?

Tags are simple `Key:Value` labels you stick onto AWS resources to stay organized and track costs by project or team.

**Example:** Adding `Project:ShoppingApp` and `Env:Testing` to your servers to see how much the testing environment costs each month.

## 2. Security & Permissions — IAM (9–16)

### 9. What is AWS IAM (Identity and Access Management)?

IAM controls **who** can log into your AWS account and **what** they are allowed to do.

**Example:** Allowing an intern to view server logs, while blocking them from deleting databases.

### 10. IAM User vs. IAM Group vs. IAM Role?

* **IAM User:** An account for one person or app with a username/password or access keys.

* **IAM Group:** A folder of IAM Users who share the same permissions (e.g., "Developers" group).

* **IAM Role:** A temporary badge that an AWS service (like EC2 or Lambda) wears to access other AWS services safely without hardcoding passwords.

**Example:** Giving an EC2 server an IAM Role so it can save photos to S3 without storing secret keys in the code.

### 11. How do IAM Policies work?

An IAM Policy is a small JSON permission rule that says **Allow** or **Deny** for specific actions. By default, everything is blocked; an explicit **Deny** always wins over an **Allow**.

```
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": ["s3:GetObject", "s3:PutObject"],
      "Resource": "arn:aws:s3:::my-app-uploads/*"
    }
  ]
}

```

### 12. What is Least Privilege and Root User Safety?

**Least Privilege** means giving people only the exact permissions they need to do their job—nothing extra. For the main **Root User** (created when you first opened the account), turn on MFA (2-step login), delete its access keys, and never use it for daily work.

**Example:** Giving a script permission to read one specific S3 folder instead of giving it full access to all S3 buckets.

### 13. What is AWS KMS (Key Management Service)?

KMS creates and safely stores encryption keys used to lock your data at rest so hackers cannot read it even if they steal a hard drive.

**Example:** Turning on KMS encryption on your database so customer records are stored in scrambled, unreadable form on disk.

### 14. Secrets Manager vs. Parameter Store?

* **Parameter Store:** Good for storing regular app settings (like website URLs or feature flags) cheaply.

* **Secrets Manager:** Built for sensitive passwords and API keys, and can **automatically change (rotate)** your database password every 30 days.

**Example:** Keeping `APP_MODE=production` in Parameter Store and your live database password in Secrets Manager.

### 15. What are AWS WAF and AWS Shield?

* **AWS WAF (Web Application Firewall):** Blocks common web attacks like SQL injection, bad bots, and spam traffic hitting your website.

* **AWS Shield:** Protects your website from DDoS attacks (when hackers flood your site with fake traffic to crash it). Basic protection is free and automatic.

### 16. What is AWS Organizations and SCPs?

AWS Organizations lets a company manage multiple AWS accounts under one main bill. **SCPs (Service Control Policies)** set strict company-wide limits that no account can break.

**Example:** Using an SCP to block developers from launching expensive GPU servers in a practice account.

## 3. Networking & Content Delivery (17–25)

### 17. What is Amazon VPC (Virtual Private Cloud)?

A VPC is your own private, isolated network inside AWS. You choose its IP address range and divide it into smaller sections called subnets.

**Example:** Creating a VPC with IP range `10.0.0.0/16` to keep your company's servers separated from everyone else on AWS.

### 18. Public Subnet vs. Private Subnet?

* **Public Subnet:** Connected directly to the internet. Used for things users visit directly, like load balancers.

* **Private Subnet:** Hidden from the public internet. Used for backend servers and databases to keep them safe from hackers.

**Example:** Putting your web front-end in a Public Subnet and your customer database in a Private Subnet.

### 19. Internet Gateway (IGW) vs. NAT Gateway?

* **Internet Gateway:** The front door that lets Public Subnets talk to the internet both ways (in and out).

* **NAT Gateway:** A one-way exit door that lets servers in a **Private Subnet** go out to the internet (to download software updates) while blocking strangers from coming in.

### 20. Security Groups vs. Network ACLs (NACLs)?

* **Security Group:** A virtual firewall wrapped around a **server**. If you allow traffic in, the reply goes out automatically (**stateful**). Only has "Allow" rules.

* **Network ACL (NACL):** A firewall wrapped around an entire **subnet**. You must allow both incoming and outgoing traffic separately (**stateless**), and you can explicitly block bad IPs.

**Example:** Using a Security Group to allow web traffic on port `443` to your server, and a NACL to block a specific hacker's IP address.

### 21. VPC Peering vs. AWS Transit Gateway?

* **VPC Peering:** A private bridge connecting **two** VPCs directly together.

* **Transit Gateway:** A central hub that connects **dozens or hundreds** of VPCs and office networks together cleanly, like spokes on a wheel.

### 22. What are VPC Endpoints?

VPC Endpoints connect your private servers to AWS services (like S3 or DynamoDB) over AWS's private internal wires—meaning your data never touches the public internet and you save money on NAT Gateway fees.

**Example:** Letting a private EC2 server download backups from S3 privately without going through the internet.

### 23. What is Amazon Route 53?

Route 53 is AWS's domain name (DNS) service that turns human website names (`example.com`) into server IP addresses, and routes users smartly:

* **Simple:** Sends everyone to one server.

* **Weighted:** Sends 90% of users to the old app and 10% to a new version for testing.

* **Latency:** Sends users to the closest, fastest AWS Region.

* **Failover:** Automatically switches to a backup server if the main one crashes.

### 24. What is Amazon CloudFront?

CloudFront is a global content delivery network (CDN) that saves copies of your images, videos, and web pages at Edge Locations worldwide so users load your site fast from anywhere.

**Example:** A user in India loads a video cached in Mumbai instead of waiting for it to travel all the way from a server in New York.

### 25. Site-to-Site VPN vs. AWS Direct Connect?

* **Site-to-Site VPN:** An encrypted private tunnel between your office and AWS over the regular public internet (quick and cheap to set up).

* **AWS Direct Connect:** A dedicated private physical fiber cable laid between your office and AWS for super-fast, stable speeds.

## 4. Servers, Containers & Serverless (26–34)

### 26. What is Amazon EC2 and its Pricing Options?

EC2 gives you virtual computers (servers) in the cloud. You can pay for them in different ways:

* **On-Demand:** Pay by the second/hour with zero commitment; stop anytime.

* **Savings Plans / Reserved:** Commit for 1 or 3 years to get up to 72% off for steady workloads.

* **Spot Instances:** Rent unused AWS servers at up to 90% off, though AWS can take them back with a 2-minute warning—great for background batch jobs.

### 27. What is an AMI and EC2 User Data?

* **AMI (Amazon Machine Image):** A saved snapshot/template of a server (OS + installed apps) used to launch exact copies in seconds.

* **User Data:** A startup script that runs automatically the very first time an EC2 server turns on.

**Example:** Using a User Data script to automatically install Nginx and start your website when a new server boots up.

### 28. Elastic Load Balancing (ALB vs. NLB)?

A Load Balancer sits in front of your servers and spreads incoming user traffic evenly across healthy servers:

* **Application Load Balancer (ALB):** Smart web traffic router—can send `/login` requests to one group of servers and `/shop` requests to another.

* **Network Load Balancer (NLB):** Ultra-fast raw traffic router built to handle millions of connections per second with tiny delay.

### 29. What is an Auto Scaling Group (ASG)?

An Auto Scaling Group automatically adds more EC2 servers when user traffic spikes, removes extra servers when traffic drops to save money, and replaces any crashed server.

**Example:** Scaling from 2 servers at night up to 8 servers during a daytime flash sale automatically.

### 30. What is AWS Lambda?

Lambda lets you run small pieces of code without managing any servers at all. Your code sleeps when nobody uses it (costing $\$0$) and wakes up instantly when triggered, running up to 15 minutes per task.

**Example:** Running a Python Lambda function automatically every time a user uploads a profile picture to resize it.

### 31. What is a Lambda Cold Start and how do you reduce it?

When a Lambda function hasn't been used for a while, AWS needs a fraction of a second to prepare a fresh container and load your code—this tiny delay is a **cold start**. You can reduce it by keeping your code small, opening database connections outside the main handler function, or turning on **Provisioned Concurrency**.

### 32. Amazon ECS vs. Amazon EKS vs. AWS Fargate?

* **ECS:** AWS's own easy-to-use tool for running Docker containers.

* **EKS:** Managed **Kubernetes** on AWS for teams already using Kubernetes.

* **Fargate:** A serverless way to run containers on ECS or EKS so you never have to manage or patch the underlying EC2 servers.

### 33. What is AWS Elastic Beanstalk?

Elastic Beanstalk is the easiest way to host a web app: you simply upload your code zip file, and AWS automatically sets up the EC2 servers, load balancer, auto-scaling, and monitoring for you.

### 34. What is Amazon API Gateway?

API Gateway acts as the secure front door for your backend APIs. It handles login checks, blocks abusive users with rate limits, and forwards requests to Lambda or EC2.

**Example:** Creating `api.myapp.com/orders` with API Gateway that limits each user to 50 requests per second.

## 5. Storage & Databases (35–43)

### 35. What is Amazon S3 and its Storage Classes?

S3 is unlimited cloud storage for files (images, videos, backups, CSVs) built so your files almost never get lost (99.999999999% durability). Common storage tiers:

* **S3 Standard:** Fast, everyday file access.

* **S3 Intelligent-Tiering:** Automatically moves files between cheaper and faster tiers based on how often you open them.

* **S3 Standard-IA:** Cheaper storage for files you rarely open, with a small fee when you download them.

* **S3 Glacier / Deep Archive:** Super-cheap long-term vault storage for old records (takes minutes to hours to retrieve).

### 36. S3 Versioning, Lifecycle Rules, and Pre-Signed URLs?

* **Versioning:** Keeps old copies of a file whenever you overwrite or delete it, so you can undo mistakes.

* **Lifecycle Rules:** Automatically moves old files to cheaper Glacier storage or deletes temporary files after 30 days.

* **Pre-Signed URL:** A temporary secret link that lets a user download or upload one private file for a few minutes without making your bucket public.

### 37. Amazon EBS vs. Amazon EFS vs. Instance Store?

* **EBS (Elastic Block Store):** A virtual hard drive attached to **one** EC2 server. Your data stays safe even if you restart the server.

* **EFS (Elastic File System):** A shared network folder that **hundreds of servers** can read and write to at the same time.

* **Instance Store:** Super-fast temporary scratch space built inside the host computer—if you stop the server, everything on it is erased.

### 38. What is Amazon RDS, Multi-AZ, and Read Replicas?

RDS sets up, patches, and backs up relational SQL databases (PostgreSQL, MySQL, SQL Server) for you:

* **Multi-AZ:** Keeps an exact live standby copy in another Availability Zone. If the main database crashes, AWS switches to the standby automatically.

* **Read Replicas:** Extra read-only copies of your database that share heavy read traffic so your main database stays fast.

### 39. What is Amazon Aurora?

Aurora is AWS's super-fast cloud version of MySQL and PostgreSQL. It is up to $3\times$ to $5\times$ faster than standard databases, grows storage automatically up to 128 TB, and keeps 6 copies of your data across 3 Availability Zones.

### 40. What is Amazon DynamoDB?

DynamoDB is a serverless NoSQL key-value/document database that stays fast (under 10 milliseconds) whether you have 100 users or 100 million users, with zero servers to manage.

**Example:** Storing shopping carts or game leaderboards looked up instantly by `user_id`.

### 41. When should you choose RDS vs. DynamoDB?

* **Choose RDS** when your data has many relationships, needs complex SQL joins, and requires strict multi-step transactions (like banking apps).

* **Choose DynamoDB** when you need massive scale, simple key-based lookups, and predictable speed without managing servers (like user sessions or IoT sensor logs).

### 42. What is Amazon ElastiCache (Redis vs. Memcached)?

ElastiCache stores frequently requested data in ultra-fast RAM memory so your app doesn't have to ask the slower disk database every single time:

* **Redis (Valkey):** Feature-rich in-memory store supporting leaderboards, chat queues, backups, and automatic failover.

* **Memcached:** Simple, lightweight memory cache for basic key-value lookups.

### 43. What is Amazon Redshift?

Redshift is a cloud **data warehouse** designed to run heavy analytical reports across terabytes or petabytes of historical business data very quickly.

**Example:** Analyzing 5 years of company sales trends for a management dashboard.

## 6. Messaging, Automation & Best Practices (44–50)

### 44. Amazon SQS vs. Amazon SNS?

* **SQS (Queue):** A waiting line for messages. One app drops a task in the queue, and a worker app picks it up when ready so nothing gets lost during traffic spikes.

* **SNS (Pub/Sub):** A megaphone that broadcasts one message immediately to many subscribers (emails, SMS, Lambda functions, or multiple SQS queues) at once.

**Example:** When a customer places an order, SNS announces "New Order!" to three SQS queues at once: one for Billing, one for Packing, and one for Email Receipts.

### 45. What is Amazon EventBridge?

EventBridge is a smart event router that watches for changes across your AWS account or apps and triggers the right action automatically (including scheduled cron jobs).

**Example:** Running a cleanup Lambda every night at 2:00 AM, or sending a Slack alert whenever a payment fails.

### 46. What is AWS Step Functions?

Step Functions lets you draw a visual flowchart (workflow) that connects multiple Lambda functions and AWS services in order, with automatic retries if any step fails.

**Example:** A checkout workflow: Step 1 Check Stock → Step 2 Charge Card → Step 3 Ship Order (or cancel stock if payment fails).

### 47. CloudFormation vs. AWS CDK?

Both let you build your AWS infrastructure using code instead of clicking buttons manually:

* **CloudFormation:** You write YAML or JSON template files describing the servers, networks, and databases you want.

* **AWS CDK:** You write normal code in Python, TypeScript, or Java, and AWS converts it into CloudFormation for you.

### 48. What are AWS CI/CD Tools (CodeBuild, CodeDeploy, CodePipeline)?

* **CodeBuild:** Compiles your code and runs automated tests.

* **CodeDeploy:** Safely pushes your new app version onto servers without downtime.

* **CodePipeline:** Connects everything together so every time you push code to GitHub, it automatically builds, tests, and deploys.

### 49. What are the 6 Pillars of the AWS Well-Architected Framework?

AWS's checklist for building great cloud systems:

1. **Operational Excellence:** Automate tasks and monitor everything smoothly.

2. **Security:** Protect data, use least privilege, and encrypt secrets.

3. **Reliability:** Recover quickly from failures using multiple AZs and backups.

4. **Performance Efficiency:** Pick the right server sizes, caching, and serverless tools.

5. **Cost Optimization:** Turn off unused resources and use Spot or Savings Plans.

6. **Sustainability:** Use fewer compute resources to reduce energy waste.

### 50. Disaster Recovery (DR): What are RPO, RTO, and the 4 DR Strategies?

* **RPO (Recovery Point Objective):** How much data you can afford to lose (e.g., max 5 minutes of data).

* **RTO (Recovery Time Objective):** How quickly your app must come back online after a disaster (e.g., within 15 minutes).

Four common backup plans (from cheapest/slowest to fastest/priciest):

1. **Backup & Restore:** Restore from daily S3 backups (takes hours, lowest cost).

2. **Pilot Light:** Keep a small copy of the database running and turn on servers only during an emergency (takes tens of minutes).

3. **Warm Standby:** Keep a small version of the whole app running all the time and scale it up during an emergency (takes minutes).

4. **Multi-Site Active-Active:** Run full-size apps in two Regions at the exact same time (zero downtime, highest cost).