AWS provides raw EC2 to build compute however AWS LightSail and AWS Elastic BeanStalk make EC2 easier to use for some cases. 

In addition one can run Docker containers in ECS and Serverless functions using Lambda.

## AWS Fargate and AWS Elastic Container Service}

Amazon ECS to execute containerized jobs and requires the ECS Agent




## Amazon LightSail

Amazon LightSail "Cloud Hosting" 
Lightsail cloud platform 

Lightsail plans include a static IP address, DNS management, server monitoring, SSH terminal access (Linux/Unix), RDP access (Windows) and secure key management.

SSD-based storage.

 simple virtual private server (VPS) solution

 schedule daily snapshots of your Linux/Unix instances in Amazon Lightsail.

20 Lightsail instances, 5 static IPs, 3 DNS zones, 20 TB of attached block storage, and 5 load balancers in a Lightsail account. You can also generate up to 20 certificates during each calendar year.

Lightsail currently supports 6 Linux or Unix-like distributions – Amazon Linux, Debian, FreeBSD, OpenSUSE, and Ubuntu – and 2 Windows Server versions – 2012 R2 and 2016.

Upgrade to EC2

Managed databases

## Elastic BeanStalk

AWS Elastic Beanstalk "Platform as a Service" tool

Exactly two tiers:

- WebServer Tier
- Worker Environment Tier



- No need for deployment template 
- Auomatically handles: capacity provisioning, load balancing, auto-scaling, application health monitoring.
- Blue/Green deployment by create new environment, use swap environment URLS feature
- Allow in place upgrade of applications without replacing instances


## AWS Lambda

Serverless computing
code must be written in a “stateless” style 


-  Node.js, Python, Java, Ruby, C\#, Go and PowerShell.
- AWS Lambda stores code in Amazon S3 and encrypts it at re
- AWS Lambda function runs in its own isolated environment, with its own resources and file system view
Each receives 500MB of non-persistent disk space in its own /tmp directory.

- Few restrictions, can use concurrency, but: Inbound network connections are blocked , and for outbound connections only TCP/IP and UDP/IP sockets are supported, and ptrace (debugging) system calls are blocked. TCP port 25 traffic is also blocked as an anti-spam measure.

- Can create and modify environment variables 
- Amazon CloudWatch logs, creating a log group for each Lambda function 
- You can set your memory in 64MB increments from 128MB to 3GB.
CPU and other resources are allocated in proportion to this.
- Can be configured to run between 1 second and 15 minutes.
- Supports versioning
- Can include your own copy of a library (including the AWS SDK)



Event source

- Events are passed to a Lambda function as an event input parameter.
- Some events may be batched so multiple events may appear in a single call
(Amazon SQS, Amazon Kinesis, and Amazon DynamoDB Streams)
- Can respond to changes in an Amazon S3 bucket, DynamoDB table, Kinesis stream, SNS topic, CloudWatch alarm, Cognito, 
- To invoke a lambda directly: AWS Lambda’s invoke API
- designed to process events within milliseconds. Latency will be higher immediately after a Lambda function is created, updated, or if it has not been used recently.
- To invoke using HTTPS with RESTful API using Amazon API Gateway.
- Attempt execution three times in the event of an error condition in your code or if you exceed a service or resource limit. 




Deploy using: AWS Serverless Application Model (AWS SAM), AWS CodePipeline and AWS CodeDeploy etc 

Connect to DB using Amazon RDS Proxy.

 AWS Step Functions to coordinate a series of AWS Lambda functions in a specific order.

When enabled, Provisioned Concurrency keeps functions initialized and hyper-ready to respond in double-digit milliseconds.

