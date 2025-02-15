Welcome to the dollop wiki!

## Overview

This originated as my study notes for AWS Certification

## Coming to the Cloud

- As a developer I span up a instance and found my development box open to the entire Internet, this is where I realised one has to really be on top of security right from the start.
- I can use system admin, DBA, networking skills that I haven't used in years, when I started we did this ourselves, then these became specialised skills now in the cloud we can do this ourselves again.
- I can click on a box and it gets bigger, just like that, magic, without me having to order and unpack any boxes


### The cloud gives you availability

- A corrorollary of  availability is that the load is spread across multiple instances with their own memory so there is little point is caching or storing state in local memory. This has to be offloaded to some shared storage, which seemed like a lot of extra network
- Similarly running a service like a cron job on a single instance makes little sense in the Cloud because the instance can go down any time and one has the risk of running the cron job on all the instances in an auto-scaling group.  One can for instance use Lambda schedules.
- Shared cache means writing stateless servers. 

### The cloud gives you scalability


### Object storage

- Nice to see Tanenbaums bullet file server in production.   It was hard to wean myself of the notion of shared file systems on to S3 Objects or Azure Blobs.
- Really the Cloud does everything and mostly better the main trouble is that there is so much of it that one only finds there was an easy solution long after the fact.
\item

### Machines are cattle

- HTTPS handoff
- Terminating unhealthy instances.
- When a server goes wrong my inclination is to keep it so that I can log in, look at the logs and work out what went wrong.
- However this is not practical when one has 10s or 100s of of servers autoscaling.

### Distributed logging

The cloud AWS in particular provides very good distributed logging, use it.


## Costs

Internally there are no transfer charges, charges are only incurred when data leaves AWS.

### Drivers of cost

- Compute - per hour or reservation
- Storage - mostly per GB
- Outbound data transfer - more transfer less paid
- Mostly no charge for inbound data transfer (though Snowball)

### Support plans

- Free tier expires after 12 months - EC2, S3, RDS, Cloudfront
- Free tier do not expire - DynamoDB, Lambda, Glacier
- Basic plan - Free
- Developer plan - $29 per month for one user
- Business plan - $100 per month and up for unlimited number of users and access to support API
- Enterprise plan - $15,000, ... 

Use Service Level Agreement (SLA) to assess Compliance.



### Compute

- ECU - EC2 Compute Unit
- vCPU - a hyperthread of an Intel Xeon core, except for T2 and M3.medium instance types. T2 instances are Burstable 

Pricing models:


- On demand - per second billing?
- Reserved instances 75 \% for fixed period of 1-3 years
- Reserved instances  market place
- Convertible reserved instances - changable new instance types, new tenancies, and new operating system, can split/exchange reservation
- Standard Reserved Instances - 7x24 for 1 or 3 years
- Scheduled Reserved Instances - launch within reserved time windows, one-year terms at 5-10\% below On-Demand rates
- Spot
- Lambda - billed rounded to nearest 100 ms of execution time



- Dedicated host
- Dedicated

### Reserved


- EC2 Reserved instance - 1-3 years
- DynamoDB Reserved Capacity
- ElastiCache reserved nodes
- RDS Reserved instance - 1-3 yeari
- Redshift reserved nodes



## Cost optimization Tools

- AWS Simple Monthly Calculator
- AWS Cost Explorer
- AWS Trusted Advisor
- AWS Cost and usage reports
- AWS Budgets - alerts (track cost and usage by month, quarter or year)
- AWS Total Cost of ownership (TCO) - compare AWS with running on own hardware
- AWS Organizations
- Consolidated billing


Right-sizing, Elasticity, Pricing models, Storage optimization.

Cost related metrics:

- \% resource utilization
- \% instances turned off daily
- \% instances tagged
- \% EC2 instances that have undergone EC2 Right Sizing


## Limits

Know your limits.






# AWS Global Infrastructure


- Regions: one or more availability zones (AZ)
- AZ: 2 or more physical data centres.
- Physical data centre: separate facilities, cannot visit, redundant power, networking and connectivity
- Subnet: collection of EC2 instances in an AZ




## Global


## AWS shared responsibility model

AWS responsible for protecting global infrastructure
Updates to hypervisor

User responsible for configuration
Updates to OS
Security in the cloud

Maintaining physical hardware

AWS has no visibility above the hypervisor.

## Resource

ARN

```
arn:<partition>:<service>:<region>:<accountId>:<resource>
```

partition is usually aws (not in all regions)

```
arn:aws:<service>:<region>:<accountId>:<resource>
```

## Route53 - Public Domain Name Server (DNS)

Sends metrics to Cloudwatch, provides detailed (1 minute metrics) monitoring of Route53 by default

Failover
Routing

AWS Acceptable Use Policy

### Zone file

Record categories:

- [name]
- [ttl] Time to live
- [record class]  IN
- [record type]
- [record data]



Record types

- [SOA]
- [A] IPv4
- [AAAA] IPv6
- [CNAME]
redirect DNS queries to any DNS record.

can't create a CNAME record that has the same name as the hosted zone (the zone apex).

- [ALIAS]
 An AWS extension.

Route to AWS specific resource: API Gateway, Cloudfront, VPC interface endpoint, Beanstalk, ELB, AWS Global Accelerator, S3 bucket congured as a website, Another Route 53 record in the same hosted zone

If IP address of one of these changes then Route53 updates auomatically
e.g. lb1-1234.us-east-2.elb.amazonaws.com

Route 53 uses the default TTL for the resource.
Always returns an IP address v4 or v6?
Lookup is free for billing.

Can mostly create an alias record with same name as the hosted zone (the zone apex)




### Route53 Healthcheck


- Health of specified resource (EC2 Instance)
- Status of Cloudwatch Alarm
- Status of other health checks


### Route53 Routing Policy

Route 53 traffic flow provides a visual editor that helps you create complex tree to create a traffic policy.



- [Simple]
- [Failover] active-passive
- [Geolocation] use the location that DNS queries originate from - localize content
- [Geoproximity]
- [Latency]
- [Multivalued]  respond with up to 8 healthy records selected at random (or 8 if all unhealthy)
- [Weighted] based on proportions you specifiy


For geolocation, geoproximity, and latency routing, the edns-client-subnet (EDNS0) extension to DNS protocol to estimate location of users.

### Route53 Failover


- [Active-active failover]
when you want all of your resources to be available the majority of the time.

specify Failover for the routing policy

- [Active-active-passive failover]
- [Active-passive failover]
a primary resource(s) to be available the majority of the time
and secondary resource(s) to be on standby 
- [Active-Passive Failover with Weighted Records] give some records non-zero weights and others zero-weights




## Identity and Access Management (IAM)

Users, Groups, Roles, Accounts – Global

Same AWS accounts, users, groups and roles can be used in all regions

### Policies


- Identity based policies
- Resource based policies
- Permission boundaries - restricts (does not add) permissions
- SCP - for organizations - restricts (does not add) permissions
- ACL - obsolete - for cross account permissions
- Session policy - restricts (does not add) permissions


Requires explicit Allow statements:
a policy with no Allows does not allow anything.


AWS provides the following predefined keys for all AWS services that support IAM for access control:
 AWS: current time and AWS: secure transport.
IAM policy condition key to check whether the request was sent using SSL: AWS: secure transport


```
    {
      "Sid": "ConsoleAccess",
      "Action": [
        "s3:GetBucketLocation",
        "s3:ListAllMyBuckets"
      ],
      "Effect": "Allow",
      "Resource": "arn:aws:s3:::*",
      "Condition": {
        "Bool": {
          "aws:SecureTransport": "true"
        }
      }
    },
```


### Roles


### Users

### Permissions

## Key pairs

Key Pairs – Global or Regional
Amazon EC2 created key pairs are specific to the region
RSA key pair can be created and uploaded that can be used in all regions


## DynamoDB Global Tables


identical tables in multiple regions.

Replicated write capacity units (rWCU) for Global Tables

global table = collection of one or more DynamoDB tables

replica table = single DynamoDB table that is part of a global table - a global table can have one replica table per region

strongly consistent reads in regions only 

## Amazon Aurora Global Database}

Primary region writing

Secondary region reading

## Global CloudTrail

For most services, events are sent to the region where the action happened. 

For global services such as IAM, AWS STS, and Amazon CloudFront, events are delivered to any trail that has the Include global services option enabled.

## AWS Simple Token Service (STS)

use SAML Identity Providers in order to integrate IAM between AWS and on premise LDAP or federated SSO implementation.

 For example, you want to provide a way for users to copy data from their computers to a backup folder, 
in your organization. 
You build an application that users can run on their computers. 

On the back end, the application reads and writes objects in an S3 bucket but the users don't have direct access to AWS. 

application communicate with an identity provider (IdP) to authenticate the user. 

The IdP gets the user information from your LDAP which is the organization's identity store and then generates a SAML assertion that includes authentication and authorization information about that user. 

The application then uses that assertion to make a call to the AssumeRoleWithSAML API to get temporary security credentials. 

The app can then use those credentials to access a folder in the S3 bucket that's specific to the user.


- IDP - Identity Provider
- 
Federated Identity Providers (Google, Amazon, Facebook) and SAML identity providers
- 
SAML Assertions map to User Pool attributes





## WAF

## Cloudfront


```
aws cloudfront create-distribution \
    --origin-domain-name awsexamplebucket.s3.amazonaws.com \
    --default-root-object index.html

ws cloudfront update-cloud-front-origin-access-identity \
    --id E74FTE3AEXAMPLE \
    --if-match E2QWRUHEXAMPLE \
    --cloud-front-origin-access-identity-config \
        CallerReference=cli-example,Comment="Example OAI Updated"

aws cloudfront sign \
    --url https://d111111abcdef8.cloudfront.net/private-content/private-file.html \
    --key-pair-id APKAEIBAERJR2EXAMPLE \
    --private-key file://cf-signer-priv-key.pem \
    --date-less-than 2020-01-01
```


## Field level encryption

Field-Level Encryption security of sensitive data, such as credit card numbers or personally identifiable information (PII) like social security numbers.

further encrypts sensitive data in an HTTPS form using field-specific encryption keys (which you supply) before a POST request is forwarded to your origin. 

so sensitive data can only be decrypted and viewed by certain components or services in your application stack.

All these web applications use SSL/TLS encryption between the end user and CloudFront, and between CloudFront and your origin.





## Regional Security

### Hardware Security Module (HSM)

All keys held on HSMs.
Tamper proof hardware

## CloudHSM - Security

Dedicated single-tenancy HSM

automatically load balances requests

For availability and durability (additional cryptographic capacity).
Securely duplicates keys stored in any HSM to all of the other HSMs in the cluster.
Using at least two HSMs across multiple AZs is recommended 


## AWS Key Management System (KMS)

Scope of KMS keys is region-specific

Central management of encryption keys.

Runs as a separate service.


Limits

- KMS The AWS KMS per-account limit (100 TPS by default).
- KMS  transactions per second (TPS) 
- KMS Data key reuse period: 1 minute to 24 hours.  default 300 seconds?
- AWS managed keys - held on HSM , never exported
- CMK Custom Master Key - held on HSM, never exported
- Data key - can be exported


GenerateDataKey API - returns plaintext and ciphertext (encrypted using specified CMK) copies of data key

Envelope encryption - encrypt plaintext data with unique data key then encypt the data key with a KEK (Key Encryption Key).
KEK may be encrypted with another KEK or with a Master Key.
Master Key is plain text held in a tamper proof HSM.

Policies
Either AWS managed keys or CMK

### Cryptographic delete / shredding}

AWS KMS Managed Keys have no expiry

Manually disable, check for access failures then schedule for deletion of keys to make encypted data inaccessible.
For GDPR.

Manually schedule for deletion
There is no delete - one has to wait 7-30 days wait period

Cryptographic delete/shredding means deleting the encryption keys rather than deleting the encrypted data, making decryption impossible.


### Encryption at rest

Native data encryption at rest

 Encryption at rest using the AWS owned CMK


- SSE-S3 - Amazon managed keys
- SSE-KMS - custom managed keys, CMS encrypted data key stored with data in S3 Object Version 
- SSE-C - data keys provided by client in every request - not persisted by AWS
- EBS encryption at rest, CMS encrypted data key stored with data in volume
- RDS encryption at rest
- 
AWS owned CMK – Default encryption type. The key is owned by DynamoDB
- 
AWS managed CMK – key is stored in your account is managed by AWS KMS (AWS KMS charges apply).
- 
Customer managed CMK – The key is stored in your account and is created, owned, and managed by you. You have full control over the CMK (AWS KMS charges apply).
- 
DynamoDB encrypts data using 256-bit Advanced Encryption Standard (AES-256),
DynamoDB now has added support to enable you to switch encryption keys, between the AWS owned CMK and AWS managed CMK


## AWS Certificate Manager (ACM)

ACM  helps manage lifecycle of your public and private certificates



-
Certificates managed in ACM are intended to be used with SSL/TLS
-
TLS server side certificates
-
TLS client side certificates

-
ACM not currently for code signing or email encryption (sign and encrypt email (S/MIME certificates))

-
ACM use RSA keys with a 2048-bit modulus and SHA-256
-
ACM Private CA also issue/use elliptic curve (ECDSA)

-
Certificates issued through ACM are valid for 13 months.
-
Certificates issued through ACM Private CA any validity
-
ACM certificates only with specific AWS services
-
ACM Private CA with EC2 instances, containers, and own servers

-
ACM can manage renewal and deployment of SSL/TLS certificates for you.
begins the renewal process up to 60 days prior to the certificate’s expiration date.
The validity period is currently 13 months





- [CA] Certificate Authority
- [Root CA]
- [Intermediate CA]
- [CA heirarchy]
-[Trust store] Administrators construct trust stores to include only the CAs they trust, 
-[Issuing CA] issue end-entity certificates
-[end-entity certificates]
-[Certificate path validation]
-[Chain-up]  A certificate can “chain up” to a trusted root.
-[Certificate] must contain at least one domain name, may include wildcard domain name: *.example.com
-[Internationalized Domain Names (IDNs)] 
For domain names: ACM does not allow Unicode but allows ASCII-encoded.
UTF-8 encoded ASCII, including labels containing “xn—”, Punycode for domain names. ACM does not accept Unicode input (u-labels) for domain names.
-[Punycode] a representation of Unicode with the limited ASCII character subset used for Internet hostnames. 

- [Domain Validated (DV) public certificates]  for use with websites and applications that terminate SSL/TLS.
- [SSL/TLS Termination]

- [Organizational Validation (OV) certificates] ? not supported by ACM
- [Extended Validation (EV) certificates] ? not supported by ACM


ACM checks DNS Certificate Authority Authorization (CAA) records before issue

DNS validationvalidate your ownership of a domain by adding a CNAME record to your DNS configuration.

CNAME record allows ACM to renew certificates for as long as the CNAME record exists.

```
_TOKEN1.www.example.com         CNAME     _TOKEN2.acm-validations.aws - www.example.com
_TOKEN3.subdomain.example.com CNAME     _TOKEN4.acm-validations.aws -- subdomain.example.com,
_TOKEN5.example.com                 CNAME      _TOKEN6.acm-validations.aws   --  *.example.com.
```



Also Email validation

Public certificates for TLS/SSL

-
browsers trust public certificates automatically by default
-
public certificates are limited to identifying resources with public DNS names, such as www.example.com
- ACM manages the renewal and deployment of public certificates used with Amazon CloudFront, ELB and Amazon API Gateway.


Private certificates 

-
managed by private organizations
-
Private certificates identify resources within an organization, such as applications, services, devices, and users
-
not trusted by default,
an administrator must explicitly configure applications to trust private certificates.
- Delegate private certificate management to ACM
 - automatically renew and deploy private certificates with Amazon CloudFront, ELB and Amazon API Gateway. 
-
Private certificates can identify nearly anything in an organization, without disclosing the name publicly. Wiki.internal, IP address 192.168.1.1, fire-sensor-123, and user123

-
export private certificates from ACM - use with EC2 instances, containers, on-premises servers, and IoT devices.
 ACM Private CA automatically renews these certificates and sends an Amazon CloudWatch notification when the renewal is completed. client-side code can download renewed certificates and private keys and deploy them with your application. 
-
create own private keys, generate certificate signing request (CSR), issue private certificates from your ACM Private CA, and manage the keys and certificates yourself. 
You are responsible for renewing and deploying these private certificates.
-
Self-signed certificates are those which are issued without a CA - not really easy to secure
unlike Private certificates 




Imported certificates

- import third-party certificate with Amazon CloudFront, ELB or Amazon API Gateway.
- ACM does not manage the renewal process for imported certificates.
-  You are responsible for monitoring the expiration date of your imported certificates and for renewing them before they expire. 
Use the AWS Management Console to monitor the expiration dates



CA certificates


- 
A non-leaf certificate.
- 
ACM private CA can issue certificates to identify private certificate authorities
to create a private CA hierarchy, 
- 
most-trusted root CA at the top of the trust chain
-
permissive access and bulk certificate issuance for subordinate CAs lower in the chain.




- ELB
- 


### ACM Private Certificate Authority (CA)}


## AWS Cognito}


- User pools

- 


- Identity pools 

- IDP - Identity Provider
- 
Federated Identity Providers (Google, Amazon, Facebook) and SAML identity providers
- 
SAML Assertions map to User Pool attributes







## Regional Storage

## AWS Simple Storage Service (S3) Storage

Buckets created after September 30, 2020, will support only virtual hosted-style requests.

Virtual hosted style URL:

https://bucket-name.s3.Region.amazonaws.com/key name

https://my-bucket.s3.us-west-2.amazonaws.com/puppy.png

path-style URLs

https://s3.Region.amazonaws.com/bucket-name/key name

https://s3.us-west-2.amazonaws.com/mybucket/puppy.jpg


can access a bucket through an S3 access point.

https://access-point-name.s3-accesspoint.region.amazonaws.com.


### Server Access Logs

S3 has a REST API

### Access

Use:

 IAM Policies (no principal) and/or Bucket policies (principal

ACL (legacy)

Therse are taken in union, deny wins


### Buckets

A global resource

TODO give two URLs

DNS characters

Globally unique name cannot rename a bucket, cannot update the name must create a new on

### Storage class


- Standard 99.999999999 durability
- Standard-IA (SIA)
- Standard-OneZone-IA
- Glacier 99.999,999,999 \%durability,  \$0.004 per GB per month, miniumum billing 90 days, retrieval minutes to hours (minutes using using expedited retrieval)
- Glacier Deep archive 99.999,999,999 \%durability, miniumum billing 180 days, retrieval up to 12 hours, bulk option peta bytes in less than 48 hours.   \$0.00099 per gigabyte per month ,  storage cost is up to 75\% less than for S3 Glacier storage 


```
$  aws s3 cp new.mov s3://abc-videos-raw/ --storage-class DEEP_ARCHIVE
```

Charged for

- Storage class
- Storage
- Requests GET, PUT, COPY
- Amount of data transferred out of the Amazon S3 region.



Must enable bucket versioning to manage S3 lifecycle policies.

### Amazon S3 event notifications

SNS, SQS or Lambda


## AWS Elastic File System (EFS) Storage

A regional service storing data within and across multiple Availability Zones (AZs) for high availability and durability.
Amazon EC2 instances can access your file system across AZs, regions, and VPCs.
on-premises servers can access using AWS Direct Connect or AWS VPN.

Storage class

- Standard
- Infrequent Access storage class (EFS IA). 


Posix compliant
 EFS Lifecycle Management




## Regional Network

Most Amazon Web Services offer a Regional endpoint 

protocol://service-code.region-code.amazonaws.com


## AWS Virtual Private Cloud (VPC)

Scope of VPC is region, default number of VPCs per region is 5.

 The default number of subnets per VPC is 200. 




- CIDR (Primary, Secondaries), default route table, default security group
- Internet Gateway
- Network Load Balancer
- Application Load Balancer

- Elastic Network Interface (ENI)
- Subnet

- CIDR
- Route table
- Network ACL (NACL) - applied to subnets
- EC2 Instance
- Public subnet

-  default route pointing to Internet Gateway
- NAT Gateway
- NAT Instance


- Security Group - applied to instances, stateful
- Elastic IP (EIP) - 5
- Elastic Network Adapter (ENA) - per instance type, 20 Gbps, enable per instance (enaSupport), hardware to route packets to specific vCPU


-
VPC has a default tenancy -
Dedicated tenancy ensures all EC2 instances that are launched in a VPC run on hardware that's dedicated to a single customer. 
Might be a compliance requirement.



## VPC Endpoint


Enables you to privately connect your VPC to supported AWS services and VPC endpoint services powered by AWS PrivateLink without requiring an internet gateway, NAT device, VPN connection, or AWS Direct Connect connection. Instances in your VPC do not require public IP addresses to communicate with resources in the service. Traffic between your VPC and the other service does not leave the Amazon network.

virtual devices

types of VPC endpoints: interface endpoints and gateway endpoints

Interface Endpoints (Powered by AWS PrivateLink)
is an ENI with a private IP address from the IP address range of your subnet that serves as an entry point for traffic destined to a supported service


A gateway endpoint is a gateway that you specify as a target for a route in your route table for traffic destined to a supported AWS service. The following AWS services are supported: Amazon S3 DynamoDB


```
{
    "Version": "2012-10-17",
    "Statement":[{
    "Effect":"Allow",
    "Action":"ec2:*VpcEndpoint*",
    "Resource":"*"
    }
  ]
}
```


aws:sourceVpce condition is used to specify the endpoint. 



The aws:sourceVpce condition does not require an Amazon Resource Name (ARN) for the VPC endpoint resource, only the VPC endpoint ID. For

```
{
   "Version": "2012-10-17",
   "Id": "Policy1415115909152",
   "Statement": [
     {
       "Sid": "Access-to-specific-VPCE-only",
       "Principal": "*",
       "Action": "s3:*",
       "Effect": "Deny",
       "Resource": ["arn:aws:s3:::examplebucket",
                    "arn:aws:s3:::examplebucket/*"],
       "Condition": {
         "StringNotEquals": {
           "aws:sourceVpce": "vpce-1a2b3c4d"
         }
       }
     }
   ]
}
```

You can create a bucket policy that restricts access to a specific VPC by using the aws:sourceVpc condition

## EC2 security group

Scope of a security group is a region and can be assigned only to instances in the same region


## Elastic IP (EIP)

Scope of an EIP is a region and can be assigned only to instances in the same region

5

Billed only when disconnected from any instances.


## Internet Gateway (IG)

You can attach only one egress-only internet gateway to a VPC at a time


1 Internet Gateway per VPC
5 Internet Gateways per REGION.

## Route53 - Private Domain Name Server (DNS)

## Amazon EC2 Auto Scaling

Auto scaling group belongs to a region and might span AZs.
Instances balanced across AZs.

scaling strategy?

The scaling strategy tells AWS Auto Scaling how to optimize the utilization of resources in your scaling plan.
optimize for availability, for cost, or a balance of both.

Dynamic scaling creates target tracking scaling policies - adjust resource capacity in response to live changes in resource utilization.
Predictive scaling uses machine learning to analyze each resource's historical workload and regularly forecasts the future load for the next two days (think weather forecasts).

Termination policy (on scale-in):

- [Default]  
Determine which Availability Zones have the most instances, and at least one instance that is not protected from scale in.

If applicable determine instance to terminate using allocation strategy (On Demand or Spot)
Use priority order of your preferred instance types

Determine whether any of the instances use the oldest launch template or configuration:

Determine which instances are closest to the next billing hour.

Last terminate at random



- [Custom termination policies]

OldestInstance. useful when you're upgrading the instances in the Auto Scaling group to a new EC2 instance type. You can gradually replace instances of the old type with instances of the new type.

NewestInstance.  useful when you're testing a new launch configuration but don't want to keep it in production.

OldestLaunchConfiguration. useful when you're updating a group and phasing out the instances from a previous configuration.

ClosestToNextInstanceHour. helps you maximize the use of your instances that have an hourly charge.

Default. useful when you have more than one scaling policy for the group.

OldestLaunchTemplate. . With this policy, instances that use the noncurrent launch template are terminated first, followed by instances that use the oldest version of the current launch template. This policy is useful when you're updating a group and phasing out the instances from a previous configuration.

AllocationStrategy.  useful when your preferred instance types have changed. If the Spot allocation strategy is lowest-price, you can gradually rebalance the distribution of Spot Instances across your N lowest priced Spot pools. If the Spot allocation strategy is capacity-optimized, you can gradually rebalance the distribution of Spot Instances across Spot pools where there is more available Spot capacity. You can also gradually replace On-Demand Instances of a lower priority type with On-Demand Instances of a higher priority type.






- [Fleet]  application runs on Amazon EC2 instances, then you have what’s referred to as a ‘fleet’.
- [Fleet management]  automatically replaces unhealthy instances and maintains fleet at the desired capacity.

-
 When Auto Scaling detects a failed health check, it can replace the instance automatically.

-[Dynamic scaling] automatically increases or decreases capacity based on load or other metrics. 

-[EC2 Auto Scaling group (ASG) ]- collection of EC2 instances that share similar characteristics and are treated as a logical grouping for the purposes of fleet management and dynamic scaling

-[stateful instances] - EC2 instance with data on it that will be lost on termination or reboot - might use a lifecycle hook to copy elsewhere.

-[termination policy] for scaling in

-
SNS notification whenever EC2 Auto Scaling group scales

-[launch configuration] AMI, instance type,  key pair,  security group(s), block device mapping.  Immutable, cannot modify once created.

-
spin up a new instance at inService state typically less that 5 minutes



### Auto scaling policies


- scale the size of your group manually by attaching and detaching instances
- Target tracking
- When Auto Scaling detects a failed health check, it can replace the instance automatically.


A CloudWatch Alarm watches a single metric and sends a message to Auto Scaling when the metric breaches a threshold.

### Health checks


If Route53 can be connected directly to ELB then Route53 HealthCheck will use ELB healthcheck?

If using an ELB (Application or Network) use the ELB health checks else use the EC2 instance health check.

SetInstanceHealth API changes an instance's state to UNHEALTHY resulting in a termination and replacement.

 SuspendProcesses API and ResumeProcesses API to suspend and resume automatic health checks.


- 
Route53 can be connected directly to Auto scaling group or to indivudual instances and use Route53 HealthCheck.
If not connected to an ELB, then have to have a lambda that updates the Route53 Hosted Zone Resource Records on Auto-Scaling.
- 
After an instance has been marked unhealthy because of an Amazon EC2 or Elastic Load Balancing health check, it is almost immediately scheduled for replacement.
- 
Health Check Grace Period - Auto Scaling waits until the health check grace period ends before checking the health status of the instance



### Lifecycle hooks


Add lifecycle hooks to your Auto Scaling group:

- 
gives greater control over how instances launch and terminate,
to perform custom actions by pausing instances as an Auto Scaling group launches or terminates  
- 
scale-out events launching instances 

To perform an action on scale-out:
```
aws autoscaling put-lifecycle-hook --lifecycle-hook-name my-hook --auto-scaling-group-name my-asg \
  --lifecycle-transition autoscaling:EC2_INSTANCE_LAUNCHING
```

- 
scale-in events by terminating instances.

To perform an action on scale-in:
```
aws autoscaling put-lifecycle-hook --lifecycle-hook-name my-hook --auto-scaling-group-name my-asg \
  --lifecycle-transition autoscaling:EC2_INSTANCE_TERMINATING
```

- 
puts instances into a wait state (Pending:Wait or Terminating:Wait).  instance pauses.

While instance is paused, it remains in a wait state (finite period, until to 3600 seconds) until you complete the lifecycle action using the complete-lifecycle-action command or the CompleteLifecycleAction 

By default, the instance remains in a wait state for one hour, and then the Auto Scaling group continues the launch or terminate process (Pending:Proceed or Terminating:Proceed). 

```
aws autoscaling complete-lifecycle-action --lifecycle-action-result CONTINUE \
  --lifecycle-hook-name my-launch-hook --auto-scaling-group-name my-asg \
  --lifecycle-action-token bcd2f1b8-9a78-44d3-8a7a-4dd07d7cf635
```


- 
perform a custom action using one or more of the following options:

-
CloudWatch Events target to invoke a Lambda function when a lifecycle action occurs;

Define a CloudWatch Events target to invoke a Lambda function when a lifecycle action occurs.

 The Lambda function is invoked when Amazon EC2 Auto Scaling submits an event for a lifecycle action to CloudWatch Events. 

contains information about the instance that is launching or terminating

 and a token that you can use to control the lifecycle action.

-
a notification target for the lifecycle hook;

To add SNS topic as a notification target, add an SNS topic and role:
```
--notification-target-arn arn:aws:sns:region:123456789012:my-sns-topic --role-arn arn:aws:iam::123456789012:role/my-notification-role

# topic receives a test notification with the following key-value pair.
#    "Event": "autoscaling:TEST_NOTIFICATION"
```

-
a script that runs on the instance as the instance starts.
control the lifecycle action using the ID of the instance



-
Result: either ABANDON or CONTINUE.

If the instance is launching, CONTINUE indicates ASG can be put the instance into service, else 
ABANDON indicates ASG can terminate the instance.

If terminating, both ABANDON and CONTINUE allow the instance to terminate.
ABANDON stops any remaining actions, such as other lifecycle hooks,
CONTINUE allows any other lifecycle hooks to complete.

- 
health check grace period does not start until the lifecycle hook actions complete and the instance enters the InService state.








## VPC to VPC routing

### VPC peering - in a single region

Connecting two VPCs within a single region.


- only within region
- between instances
- exactly two VPC, no transitive routing
- VPC\#1 subnet route table: Destination=VPC2, Target=Paring
- VPC\#2 subnet route table: Destination=VPC1, Target=Paring


### Inter region VPC to VPC routing

Software VPN solution:


- VPN connection over the internet between two IGW
- VPN connection over the internet between an VPG in one VPC to and IGW in the other





## Regional monitoring}

## AWS GuardDuty}

Continuous monitoring of AWS accounts and workloads

Analyses continuous streams of meta data from:

-  VPC Flow log
-  AWS CloudTrail
- Route53 DNS logs



Detects threats:

- Reconnaissance 
- Instance compromise 
- Account compromise 



Instance compromise might include:

- cryptocurrency mining,
- malware using domain generation algorithms (DGA), 
- outbound denial of service activity, 
- unusually high volume of network traffic, 
- unusual network protocols, 
- outbound instance communication with a known malicious IP, 
- temporary Amazon EC2 credentials used by an external IP address, 
- data exfiltration using DNS.


Amazon GuardDuty threat intelligence is made up of IP addresses and domains known to be used by attackers supplied by AWS and third parties, cannot provide custom rules.

Security findings delivered to Console and to AWS CloudWatch Events in JSON, retained for 90 days.



- Backdoor Finding Types
- Behavior Finding  Types
-CryptoCurrency Finding Types
- PenTest Finding Types
-
Persistence Finding Types
-
Policy Finding Types
-
PrivilegeEscalation Finding Types
-
Recon Finding Types
-
ResourceConsumption Finding Types
-
Stealth Finding Types
-
Trojan Finding Types
-
Unauthorized Finding Types




## X-ray


## AWS Cloudwatch


### Cloudwatch events

### Cloudwatch alarms

Creates or updates an alarm and associates it with the specified metric, metric math expression, or anomaly detection model.

```
aws cloudwatch put-metric-alarm --alarm-name cpu-mon --alarm-description "Alarm when CPU exceeds 70 percent" --metric-name CPUUtilization --namespace AWS/EC2 --statistic Average --period 300 --threshold 70 --comparison-operator GreaterThanThreshold  --dimensions "Name=InstanceId,Value=i-12345678" --evaluation-periods 2 --alarm-actions arn:aws:sns:us-east-1:111122223333:MyTopic --unit Percent

aws cloudwatch set-alarm-state --alarm-name "myalarm" --state-value ALARM --state-reason "testing purposes"
```


### Cloudwatch metrics


- Can take up to 15 minutes to appear after creation

- 
put-metric-data: Namespace, metric, dimensions and timestamp (Only namespace is required)
- 
timestamp: 2 weeks in past to two hours into the future


```
aws cloudwatch put-metric-data --metric-name Buffers --namespace MyNameSpace --unit Bytes --value 231434333 --dimensions InstanceID=1-23456789,InstanceType=m1.small

aws cloudwatch get-metric-statistics --metric-name CPUUtilization --start-time 2014-04-08T23:18:00Z --end-time 2014-04-09T23:18:00Z --period 3600 --namespace AWS/EC2 --statistics Maximum --dimensions Name=InstanceId,Value=i-abcdef

```


following metrics can have a CloudWatch Alarm

EC2 instance status Check Failed
EC2 CPU utilization
Auto Scaling group CPU utilization

Amazon CloudWatch monitors AWS resources such as Amazon EC2 and Amazon RDS DB instances, 
also monitor custom metrics generated by a customer's applications and services.


## AWS Cloudtrail


- 
5 trails per account
- 
read and write operations
- 
data and management events
- 
data events: GET/PUT S3 Object, execute Lambda function
- 
Writes to S3
- 
Every hour can write digest files to S3 bucket with digest of S3 log object and previous S3 log object


## AWS Macie}

Uses ML to scan S3 obejcts for sensitive data:

Personally Identifiable Information (PII) - for GDPR.
Intellectual Property (IP)




```

aws cloudtrail create-trail --name Trail1 --s3-bucket-name my-bucket --is-multi-region-trail

aws cloudtrail start-logging --name Trail1

aws cloudtrail put-event-selectors --trail-name TrailName --event-selectors '[{"ReadWriteType": "All","IncludeManagementEvents": true,"DataResources": [{"Type":"AWS::S3::Object", "Values": ["arn:aws:s3:::mybucket/prefix","arn:aws:s3:::mybucket2/prefix2"]},{"Type": "AWS::Lambda::Function","Values": ["arn:aws:lambda:us-west-2:999999999999:function:hello-world-python-function"]}]}]'

aws cloudtrail list-public-keys --start-time 2016-01-01T20:30:00.000Z
aws cloudtrail validate-logs --trail-arn arn:aws:cloudtrail:us-east-1:123456789012:trail/Trail1 --start-time 20160129T19:00:00Z
```





## Regional compute

## Amazon Machine Images (AMI)


CopyImage API to copy AMI across regions.   AMI ID will change when copied to another region.


Defaults User names for AMI
for ssh

Amazon Linux	ec2-user	
Ubuntu	ubuntu
RHEL 6.4 and later	ec2-user
Debian	admin

## AWS Gateway}

TODO go through FAQ

## AWS Lambda}

Serverless computing
code must be written in a “stateless” style 


- 
 Node.js, Python, Java, Ruby, C\#, Go and PowerShell.

- 
AWS Lambda stores code in Amazon S3 and encrypts it at re

- 
AWS Lambda function runs in its own isolated environment, with its own resources and file system view
Each receives 500MB of non-persistent disk space in its own /tmp directory.

- 
Few restrictions, can use concurrency, but: Inbound network connections are blocked , and for outbound connections only TCP/IP and UDP/IP sockets are supported, and ptrace (debugging) system calls are blocked. TCP port 25 traffic is also blocked as an anti-spam measure.

- 
Can create and modify environment variables 

- 
Amazon CloudWatch logs, creating a log group for each Lambda function 
- 
You can set your memory in 64MB increments from 128MB to 3GB.
CPU and other resources are allocated in proportion to this.

- 
Can be configured to run between 1 second and 15 minutes.

- 
Supports versioning

- 
Can include your own copy of a library (including the AWS SDK)



Event source

- 
Events are passed to a Lambda function as an event input parameter.

- 
Some events may be batched so multiple events may appear in a single call
(Amazon SQS, Amazon Kinesis, and Amazon DynamoDB Streams)

- 
Can respond to changes in an Amazon S3 bucket, DynamoDB table, Kinesis stream, SNS topic, CloudWatch alarm, Cognito, 

- 
To invoke a lambda directly: AWS Lambda’s invoke API

- 
designed to process events within milliseconds. Latency will be higher immediately after a Lambda function is created, updated, or if it has not been used recently.

- 
To invoke using HTTPS with RESTful API using Amazon API Gateway.

- 
Attempt execution three times in the event of an error condition in your code or if you exceed a service or resource limit. 




Deploy using: AWS Serverless Application Model (AWS SAM), AWS CodePipeline and AWS CodeDeploy. 

Connect to DB using Amazon RDS Proxy.

 AWS Step Functions to coordinate a series of AWS Lambda functions in a specific order.

When enabled, Provisioned Concurrency keeps functions initialized and hyper-ready to respond in double-digit milliseconds.

## AWS Fargate and AWS Elastic Container Service}

Amazon ECS to execute containerized jobs and requires the ECS Agent


## Amazon LightSail }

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

## Elastic BeanStalk}

AWS Elastic Beanstalk "Platform as a Service" tool

Exactly two tiers:

- WebServer Tier
- Worker Environment Tier



- No need for deployment template 
- Auomatically handles: capacity provisioning, load balancing, auto-scaling, application health monitoring.
- Blue/Green deployment by create new environment, use swap environment URLS feature
- Allow in place upgrade of applications without replacing instances





## Availability Zone (AZ)}

## Subnets}


- Public subnet - a subnet with defaul route pointing to Internet Gateway
- A subnet is a collection of EC2 instances
- 200 subnets per VPC.


## Elastic Load balancer (ELB)}



Without cross-zone load balancing
Scope of an LB is a single subject and so specific to a single AZ, to attach to multiple subnets across multuple AZs:
does not distribute traffic across regions



-
Attach at least security group to LB and make sure it allows connections between LB and associated backend instances.
-
If attached to ASG then configure ASG to use ELB target group health checks
-
LB will stop sending to a target if the health check fails but will not terminate the target (that can be done by ASG).
-
Headers

X-Forwarded-For request header to help back end servers identify the IP address of a client when you use an HTTP or HTTPS load balancer.

X-Forwarded-Proto request header to help back end servers identify the protocol (HTTP/S) that a client used to connect to the server

X-Forwarded-Port request header to help back end servers identify the port that an HTTP or HTTPS load balancer uses to connect to the client.





```
aws elbv2 set-subnets --load-balancer-arn arn:aws:elasticloadbalancing:us-west-2:123456789012:loadbalancer/app/my-load-balancer/50dc6c495c0c9188 --subnets subnet-8360a9e7 subnet-b7d581c0
```

### Controller service}

ELB consists of two components: the load balancers and the controller service. 

The load balancers monitor the traffic and handle requests that come in through the Internet. 

The controller service monitors the load balancers, adding and removing load balancers as needed and verifying that the load balancers are functioning properly.

### SSL}

SSL termination on LB

SSL certificate will be installed at ELB and the listener port should be changed from 80 to 443 to allow the traffic to reach EC2


### Application Load balancer (ELB)}

Server Name Indication (SNI) automatically enabled when you associate more than one TLS certificate


### Network Load balancer (NLB)}



### NAT Gateway}

One per AZ (redundency provided within AZ)
No autoscaling
In public subnet
A managed service not an instance, so no security group

## Subnet monitoring}


- VPC Flow Logs - IP headers
- 
VPC Mirroring - IP headers and entire payload
- AWS Inspector



### AWS Inspector} 
(

- Network
- Host - requires agent running
- AD Connector - proxy service that connects to on premises Microsoft Active Directory 


Rules packages

- Host assessments


- [CVSS Critical Vulnerability Scoring System]

- [Common Vulnerabilities and Exposures (CVE)]  https://cve.mitre.org/
- [Center for Internet Security (CIS) Benchmarks] https://benchmarks.cisecurity.org/
- [Security Best Practices for Amazon Inspector] Linux only not on windows.  
Disable Root Login over SSH, Support SSH Version 2 Only;
Disable Password Authentication Over SSH;
Configure Password Maximum Age, Minimum Length, Complexity;
Enable ASLR (Address Space Layout Randomization );
Enable DEP (Data Execution Prevention (DEP));
Configure Permissions for System Directories


- Network assessment

- [Network Reachability]  analyze network configurations to find security vulnerabilities in EC2 instances, Amazon Inspector agent not required




## EC2 Instance - Compute}

Scope of an EC2 Instance is a subnet (if one ENI) or AZ
Default limit of 20 EC2 instances in each region

```
curl get http://169.254.169.254/latest/meta-data
```


- userData - to run custom script on start up
- instance profile


- AMI - Amazon Machine Image - can work for all instance types OS Linux, Windows etc.   

- Instance Type

- System status check - underlying hardware failure - Cloudwatch alarm - recover action (Recovered instance is identical, same instance ID, private IP, EIP, all meta-data)
- Instance status check


### Resizing an instance}

 If the root device for your instance is an instance store volume, migrate your application to a new instance with new instance type 


If the root device is EBS volume
To resize an instance, which means to change the instance type:
stop the instance and restart with required instance size (instance type?.

Releases any public IPv4 address so a new public IPv4 address. 
retains private IPv4 addresses, any Elastic IP addresses, and any IPv6 addresses.

May be issues is in an autoscaling group or placement group

resized instance usually has same number of instance store volumes as original instance. 

With instance types that support NVMe instance store volumes (which are available by default), the resized instance might have additional instance store volumes, depending on the AMI.

Can resize only if current instance type and the new instance type are compatible:
Virtualization type
AMIs with the same processor architectur
Newer instance types must be launched in a VPC
Instance types that support enhanced networking require the necessary drivers installed

NVMe: EBS volumes are exposed as NVMe block devices on Nitro-based instances. If you resize an instance from an instance type that does not support NVMe to an instance type that supports NVMe, you must first install the NVMe drivers on your instance


can change the instance type, user data, and EBS-optimization attributes of a stopped instance

can't use the AWS Management Console to modify the DeleteOnTermination, kernel, or RAM disk attributes.

### EC2 Instance Lifecycle}



```
launch -> pending -> running
 running -<> reboot 
 running -> stopping -> stopped -> (pending, terminated)
 running ->  shutting-down -> terminated
```

Running state:

-
Only billed during running state (reserved instance will be billed),
-
billed per second with one minute minimum


Impact of terminating an EC2 instance:

-
Instance store volume will be lost.
-
By default (unless explicity disabled) EBS backed volume with be deleted.
- EIP is disassociated from instance


Impact of stop/start an EC2 instance:

-
Mostly move the instance to a new host computer, may stay on the same host computer if there are no problems with it.
-
Instance store backed instances can only be Running or Deleted, they cannot be stopped.
EBS-backed instances -
those launched with EBS-based AMI where the root device data is stored on an attached EBS volume as an EBS boot partition.
-
Operating system shutdown commands always terminate an instance store-backed instance.
-
New Public IP (to avoid this attach a EIP)
-
virtual machine that was provisioned will be permanently taken away
-
No longer billed for instance usage
-
 attached bootable EBS volume will not be deleted
-
Same AWS-id 
-
Retains its private IPv4 address, so an EIP address associated with the private IPv4 address or ENI is still associated with your instance. 
-
Retains any IPv6 address.
-
New DNS name?
-
EBS backed instances start faster than instance store backed instances
So theoretically a restarting a stopped instance should be fast.
- 
Instance store data is erased
- 
RAM is erased



Hibernate (like save to disk): stopped to stopping to pending states- charged during stopping


TODO

Impact of rebooting an instance:

-
Reboot does not impact billing which starts when on instantiating an image and stops on termination.
-
An instance reboot is equivalent to an operating system reboot.
-
Mostly,  a few minutes to reboot an instance.
-
Remains on the same physical host, so keeps its public DNS name (IPv4), private IPv4 address, IPv6 address (if applicable)
-
Loses any public IP address (to avoid this attach a EIP)
-
any data on its instance store volumes (hard disk looks the same)
-
Use Amazon EC2 to reboot rather than OS reboot command, performs a hard reboot if the instance does not cleanly shut down within four minutes.
```
aws ec2 reboot-instances --instance-ids i-abcdefg1234567890
```


Rebooting an instance doesn't start a new instance billing hour, unlike stopping and restarting your instance.



### Instance profile}

IAM Role

### User data}

script


## Instance type}

Instance types names: a {\em letter}, a {\em generation number} and a {\em size}.

 The letter indicates what the instance is suited for:

-[C] Compute-optimized instances
-[D] High disk throughput
-[G] Graphics-intensive applications, GPUs
-[I] High storage instances, low latency, very high random I/O performance, high sequential read throughput and provide high IOPS
-[M] General purpose, fixed performance
-[P] General-purpose, GPU compute applications
-[R] Memory-intensive applications
-[T] General purpose, burstable performance
-[X] Large-scale, enterprise-class, in-memory applications and high-performance databases
- [Burstable] baseline level of CPU performance with the ability to burst above for applications that don’t use the full CPU often, but occasionally need a burst of performance. 


Each size has twice the vCPUs and RAM of the size before it, though not all instance types have the full range of sizes.

```
c4.large has 2 vCPU and 3.75 GB of RAM
c4.xlarge has 4 vCPU and 7.5 GB of RAM
c4.2xlarge has 8 vCPU and 15 GB of RAM
```


-[nano]
-[micro]
-[small]
-[medium]
-[large]
-[xlarge]
-[\#xlarge (where \# is a number)]


## Instance storage}


- Ephemeral
- Typically faster than EBS
- No automatic backup
- Good for scratch


## Hypervisors}

AWS has no visibility above the hypervisor.
So for instance there is no memory utilization metric as hypervisor cannot monitor memory usage since this is managed by the host OS.



- Paravirtual (PV) Virtualization
- Hardware Virtual Machine (HVM) Virtualization - can take advantage of hardware extensions on the underlying host system.  supported by all current instance types.
-
 Nitro hypervisor - lightweight that manages memory and CPU allocation and indistinguishable from bare metal for most workloads.



VMWare?

## Nitro}

Hardware and software that eliminate virtualization overhead


-
 Nitro hypervisor - lightweight that manages memory and CPU allocation and indistinguishable from bare metal for most workloads.
-
Nitro card Local NVMe storage volumes, Networking hardware support, Management, Monitoring, Security
-
Nitro security chip, integrated into the motherboard



## Elastic Block Storage (EBS) Storage}

Scope of an EBS volume is an AZ.


- Replicated within AZ



- SSD  io1 - ..50 IOPS per GB, Provisioned IOPS
- SSD  gp2 - 3 IOPS per GB
- HDD 


RAID 0 - sum of volumes and bandwidth/IOPS

Charged for

- Volume
- Snapshots - no empty blocks for snapshots smaller than volumes
- Outbound data transfer - tiered charges
- Inbound data transfer - free


To share across accounts: KMS-CMK and give other accouts access to custom CMK


Metric:
FreeStorageSpace

ReadLag:  Amount of time a Read Replica DB instances lags behind its source database

Automated backup created during backup window of DB Instance - backup retention period up to 35 days.
Can recover DB any time during backup retention period.

### Amazon Data Lifecycle Manager (DLM) for EBS Snapshots}

Automated back for EBS volumes to EBS Snapshots on S3.

Snapshot lifecycle policy - based on tags, define backup and retention schedules - no need to write custom scripts.


- 
Protect data by enforcing a regular backup schedule.
- 
Retain backups for auditors or compliance.
- 
Delete old backups.



- 
Snapshots - primary means to back up data from EBS volumes - saves space by storing deltas.
- 
Target Resource Tags
- 
Snapshot Tags - these tags are applied by DLM to snapshots: aws:dlm:lifecycle-policy-id, aws:dlm:lifecycle-schedule-name
- 
Lifecycle Policies:

- 
Resource type - VOLUME (for one EBS volume) or INSTANCE (for all volumes of an EC2 instance, a multi-volume snapshots).
- 
Target tags - associated with an EBS volume or an EC2 instance
- 
Retention - either the total count or age of snapshots.

- 
Schedule name–A name for the schedule.

- 
Run policy every n Hours–The number of hours between policy runs. The supported values are 2, 3, 4, 6, 8, 12, and 24.

- 
Starting at hh:mm UTC–The time at which the policy runs are scheduled to start. The first policy run starts within an hour after the scheduled time.

- 
Activation status - enable or not.  If disabled old snapshots are not removed even if retention period set

-
first snapshot is created by a policy within one hour after the specified start time.


100 lifecycle policies per Region, 45 tags per resource or one schedule per lifecycle policy.




```
aws dlm create-default-role
```

###  Amazon EBS Elastic Volumes}

increase / change the volume size or adjust the performance of your EBS volumes. 
If instance supports Elastic Volumes works without detaching the volume or restarting the instance. 

### Fast snapshot restore}

When you enable fast snapshot restore for a snapshot, it takes 60 minutes per TiB to optimize the snapshot



### Input Ouput Operations per Second (IOPS)}





- For new volumes no pre-warming is required (max performance available immediately)
- For volumes restored from snapshot - blocks must be pulled from S3 so initialization is required for max performance
- Transfer Acceleration -
- Snapshots occur asynchronously
- Point-in-time snapshot created immediately but status of snapshot pending until completion (hours for initial snapshots or with lots of changes)
- application consistent snapshot - flush caches to disk and stop all I/O








## Edge Computing and Hybrid Cloud}

Hybrid cloud extends on premises infrastructure to the cloud

Perhaps the first Edge Computing was Content Delivery Networks (CDN)s that largely served large media files from
locations very local to customers.   For instance there is very little point serving copies of an mp4 from Texas to people in say India when one could just serve copies from a location in India.





- AWS Snowball - Peta byte (PB)
- AWS Snowmobile
- AWS Snowball Edge - EC2, Lambda in rack mounted ruggedised box
- AWS Outpost
- AWS Greengrass - Lambda server can run locally
- AWS Private Gateway
- AD Connector - proxy service that connects to on premises Microsoft Active Directory 





## Lambda@Edge }

run code across AWS locations globally without provisioning or managing servers, responding to end users at the lowest network latency. 

## AWS Cloudfront CDN}

Cloudfront - content delivery network


- OAI - Origin Access Identifier
-  Signed-URL (c.f. S3 pre-signed URL)
- Static or dynamic websites
- Origin: Load Balancer (ALB?), S3 Bucket, Web server (on EC2 instance or on premises?)


## AWS Storage Gateway}


- Tape Gateway
- File Gateway - local cache, NFS ...
- Stored Volumes - iSCSI, store locally complete dataset at on premises datacenter - asynchronously S3 and Glacier for backups
- Cached volumes - iSCSI, caches most frequently accesses data, 32 TiB, iSCSI


## AWS Direct Connect}


- 
1 Gbps and 10 Gbps
- Dedicated lines from on-premises
- BGP
- Virtual Interface - - access on EC2 Instance in one VPC using private IP
- Multiple Virtual Interfaces (in different VPCs) can share one direct connec connection
- Bidirectional Forwarding Detection (BFD) - enable for fast detection and failover


## Network to Amazon VPC Connectivity}


- AWS Virtual Private Gateway (VPG) 
- Hardware VPN - use existing customer hardware over existing internet connections.  Static routes or BGP peering and routing policies.  Must be able to terminate IPsec and BGP.

- Customer Gateway
- Customer Gateway Device

- Software VPN - Internet Gateway Customer VPN endpoint over the internet.
- Direct Connect - dedicated network connection over private lines, 1-10Gbps.   BGP peering and routing policies.
- Direct Connect + VPN - Direct Coonect with secure IPSec VPN Connecton
- VPN CloudHub - hub and spoke for connecting multiple customer sites using an AWS VPG - BGP for exchanging routes and routing priorities. 

- Each spoke (customer site) has it's own Customer Gateway  and it's own ASN 
- No overlapping IP ranges
- Can use AWS Direct Connect




Software Remote-Access VPN - Mobile and browser users connecting to a Remove Access Server running on an EC2 Instance

### AWS Virtual Private Gateway (VPG) }

Enable automatic route propogation so no need to manually enter VPN routes into route tables.

```
aws ec2 enable-vgw-route-propagation --route-table-id rtb-22574640 --gateway-id vgw-9a4cacf3
```

### Border Gateway Protocol (BGP)}


- BGP
- BGP Prefix - advertise routes
- Autonomous System


### Virtual Private Network (VPN)}


- VPN IPSec - tunnel
- VPN IPSec - transport
- VPN SSH - portal
- VPN SSH - tunnel









# Services/Development}





## Payments}

 Amazon DevPay and Amazon FPS both leverage the Amazon Payments infrastructure to process payments from customers. 

Amazon FPS 

 Amazon Flexible Payments Service (Amazon FPS), developers can accept payments on websites. 

Amazon DevPay is a simple-to-use online billing and account management service that makes it easy for businesses to sell applications that are built in, or run on top of, Amazon Web Services. 





## Database and caches}


- Own instance - can run an instance of a database
- RDS - 99.95\% availablity
- Redshift - column based
- ElastiCache
- DynamoDB 99.99\% availablity



## AWS Relational Database Service (RDS)}

Sends metrics to Cloudwatch, provides detailed (1 minute metrics) monitoring of every active database instance by default



- MySQL
- MariaDB
- Postgres
- Aurora - 9 read replicas can simulate MySQL or Postgres



- Microsoft SQL Server
- Oracle - BYOL


Check:
Proportion of a read replica to a primary DB
no effect on other read replicas
existing replication stops
read replica becomes a stand alone DB instance

### Deployments}



Read replicas

-
Multi-AZ deployments (Aurora)
Aurora: asynchronous replication
Aurora: all instances are active
purpose HA,
Span at least 2 AZ
Automatic failover to read replica (Aurora) when a problem is detected.

Can create an Aurora Replica of a source PostgreSQL DB instance.

-
Multi-AZ deployments (Non-Aurora)
- synchronous stand by,
Non-Aurora: synchronous replication;
Non-Aurora: only the primary instance is active; 
purpose HA,
Span at least 2 AZ
Automatic failover to standby (non-Aurora) when a problem is detected
-
Multi-Region deployments, purpose DR,
Asynchronous replication
All regions are accessible and can be used for reads
Each region can have a Multi-AZ deployment
- 
Read replicas - asynchronous
purpose Scalability,
Asynchronous replication


## Subnet groups}

Changing the DB subnet group of a DB instance

An existing DB Subnet group can be updated to add more subnets for existing Availability Zones.

Removing subnets from an existing DB subnet group can cause unavailability.

Updating an existing DB subnet group of a deployed DB instance is not currently allowed.
Explicitly changing the DB Subnet group of a deployed DB instance is not currently allowed.



## Manual backups/snapshots}

DB instance must be in the AVAILABLE




-
Automated backups and automated snapshots don't occur while a copy is executing in the same region for the same DB instance.
-
up to 100 manual snapshots per region

-
Creating DB snapshot on a Single-AZ DB instance results in a brief I/O suspension.

seconds to minutes, depending on the size and class of your DB instance. 

-

Multi-AZ DB instances are not affected by this I/O suspension since the backup is taken on the standby.



```
aws rds create-db-snapshot \
    --db-instance-identifier mydbinstance \
    --db-snapshot-identifier mydbsnapshot 
```

## Automated snapshots}

A full snapshot of your database instance is taken every day during the specified backup window

 and incremental snapshots are taken every 5 minutes??? Is this true


These backups include entire database instance not the individual databases.

 The automated backups can be taken when the database instance is in ACTIVE state only.

Long Term Retention
RDS automated backups only provide a 35-day retention period, create manual snapshots if you want to keep the database backups longer.

Cross-Region Backup
Automated backup allows you to recover a database in the same AWS region as the database. 

DR
to automatically recover your database in another AWS region, you need to use manual snapshots. 
copied to the other region, where it can then be restored.


Surviving Database Deletion

terminate a database, the RDS console prompts you to take a snapshot. 
In case of human error or breach, a snapshot might not be generated. 

If an RDS database instance is accidentally terminated and a manual snapshot wasn’t taken prior, the entire database and backup will be deleted because the automated backup data is part of the database transaction logs. 


RDS Automatic Backup Settings: take automated backups, daily backup window, weekly mainentence window

### Sharing snapshots}

Add IDs for the AWS accounts that are authorized to restore the manual snapshot.

```
aws rds modify-db-snapshot-attribute \ 
--db-snapshot-identifier manual-snapshot1 \ 
--attribute-name restore \ 
--values-to-add '["111122223333","444455556666"]'  

aws rds modify-db-snapshot-attribute \ 
--db-snapshot-identifier manual-snapshot1 \ 
--attribute-name restore \ 
--values-to-remove '["444455556666 "]' 
```

share DB snapshots that have been encrypted "at rest" 
Share the AWS Key Management Service (AWS KMS) encryption key that was used to encrypt the snapshot with any accounts that you want to be able to access the snapshot.


can copy automated or manual DB snapshots. After you copy a snapshot, the copy is a manual snapshot.


You can have up to five snapshot copy requests in progress to a single destination region per account.

A cross-region snapshot copy can take hours to complete.

```
aws rds copy-db-snapshot \
    --source-db-snapshot-identifier mysql-instance1-snapshot-20130805 \
    --target-db-snapshot-identifier mydbsnapshotcopy \
    --copy-tags
```


### Encryption at rest}

To enable encryption at rest for an existing unencrypted DB instance:

create a snapshot of your DB instance
create an encrypted copy of that snapshot. 

restore a DB instance from the encrypted snapshot so you have an encrypted copy of your original DB instance.

### DB Instance class}


- Standard - not EBS optimized, top out at 10,000 Mbps disk throughput
- Memory optimized - EBS optimized, dedicated bandwidth for EBS storage
- Burstable - Burst capable for dev, test, non-production


### RDS Backtrack for Amazon Aurora with MySQL compatibility}

Enable Backtrack feature 

Backtrack "rewind" clusters to a specific point in time (POT), without using backups. 

Currently supported only by Aurora MySQL 5.6 database engine.

Target backtrack window - say 24 hours in order to backtrack to any point in last 24 hours.  Up to 72 hours.  DOes not work for cross region replication.

Actual backtrack window might be smaller, depends on change records (database changes).



### InnoDB storage engine}

Auto backup



Aria is a storage engine for the MariaDB and MySQ

### MySQL and MariaDB}


- Page size 16 KB (8KB for others)
- Storage engine: InnoDB - MySQL can use MyISAM and MariaDB can use XtraDB


### Postgres}


- Page size 8 KB 
- Storage engine: PostgresSQL (not InnoDB)


### Aurora}


- Up to 9 read replicas
-  can simulate MySQL or Postgres
- virtualized storage layer
- Own storage engine (not InnoDB)


Aurora cluster volume - shared by all replicas in an AZ (so they don't need their own storage)

### Aurora serverless}

MySQL/Aurora

automatically start up, shut down, scale

## Redshift}

Based on Postgres SQL
Column store

ODBC/JDBC

Compression encoder - optionally per column

Node types:

- Leader Node - just one at a time, coordinates compute nodes
- Dense compute node - <= 326 TB  SSD
- Dense storage node - <= 2 PB Magnetic
- Node Slice -
Compute nodes are partitioned into Slices,
each with a share of memory and disk and workload


Sort key - Table data stored on disk in sorted order 

Distribution style/strategy:

- ALL - compute nodes have all data
- EVEN - data distributed evenly across compute nodes (default)
- KEY - data distributed across compute nodes by key


COPY command loads data in parallel from S3 and other data sources

```
COPY <file> -> Redshift
```

WLM - workload management - queues prioritize queries

snapshots - restore to new cluster

### Security}

KMS - encryption at rest and in transit - require\_ssl parameter

Cluster management
Cluster connectivity
Database access

### Amazon Redshift Spectrum}

SQL against exabytes of unstructured data without loading

## ElastiCache}

### Memcached}

Does not support HA configuration

In memory 

key value store

auto node replacement and node discovery

### Redis}

Support HA configuration

Sophisticated

fast 200-600 micro second access

replication and persistence

ElastiCache Redis Cluster managed as stateful entity with failover.

## DynamoDB}

table is collection of items, items are collections of attributes.
max item size is 400 KB

Burst Capacity 300 seconds of unused read and write capcity (peak load of 5 minutes over normal expected load)

Adaptive capcity - peak demand on a single partition - r/w hot partitions without being throttled provied total provisioned capacity for table is not exceeded..   Additional RCUs allocated to hot partitions. (will be throttled 5-30 minutes before adaptice capacity kicks in).  enabled by default


Provisioned capacity

- One write capacity unit (WCU) provides up to one write per second 1K in size, enough for 2.5 million writes per month \$0.47 per WCU
- 
One read capacity unit (RCU) provides up to two reads persecond, enough for 5.2 million reads per month \$0.09 per RCU

For items up to 4 KB in size, one RCU can perform two eventually consistent read requests per second
For items up to 4 KB in size, one RCU can perform one strongly consistent read requests per second

For 25 strongly consistent reads of 15KB each
15 KB is 4 chunks of 4KB
25*4= 100 RCU

For 25 eventually consistent reads of 15KB each
15 KB is 4 chunks of 4KB
25*4*2= 50 RCU

For 100 writes of 512bytes each
Each 512kb write uses up 1KB
So 1*100= 100 WCU


-
Replicated write capacity units (rWCU) for Global Tables


Pay per use

- 
Indexed data storage DynamoDB charges an hourly rate per GB of disk space that your table consumes. \$0.25 per GB.  SSD backed



- Table
- Partition
- Primary key
- Partition key
- Sort key
- Secondary Global index - different partition key and sort key, created at any time
- Secondary local index - same partition key, different sort key, created when table is created
- Global  Secondary index
-  
 DynamoDB Accelerator (DAX)  - managed, highly available, in-memory cache for DynamoDB , to 10x performance improvement from milliseconds to microseconds.
-  streams - CRUD stream record before and after
-  ??




- Does not encrypt data at rest - Does not provide SSE, for encryption of data at rest use client side encryption


## DynamoDB Accelerator (DAX)}

in memory cache

## DynamoDB Local}

### Query request}

Query operation finds items based on primary key values. 

query any table or secondary index that has a composite primary key (a partition key and a sort key).

```
aws dynamodb query \
    --table-name MusicCollection \
    --projection-expression "SongTitle" \
    --key-condition-expression "Artist = :v1" \
    --expression-attribute-values file://expression-attributes.json

\# Contents of expression-attributes.json:

{
    ":v1": {"S": "No One You Know"}
}
```

### Scan request}

By default, the scan operation processes data sequentially. 

DynamoDB returns data to the application in 1MB  increments
and an application performs additional scan operations to retrieve the next 1MB of data.


```
aws dynamodb scan \
    --table-name MusicCollection \
    --filter-expression "Artist = :a" \
    --projection-expression "#ST, #AT" \
    --expression-attribute-names file://expression-attribute-names.json \
    --expression-attribute-values file://expression-attribute-values.json


\# Contents of expression-attribute-names.json:
{
    "#ST": "SongTitle",
    "#AT":"AlbumTitle"
}

\# Contents of expression-attribute-values.json:

{
    ":a": {"S": "No One You Know"}
}
```


### Item level access control}

Fine Grained Access Control (FGAC) gives a DynamoDB table owner a high degree of control over data in the table. Specifically, the table owner can indicate who (caller) can access which items or attributes of the table and perform what actions.
By using FGAC, it is possible for a developer to achieve item level access control.



With FGAC, an application requests a security token that authorizes the application to access only specific items in a specific DynamoDB table. 

With this token, the end user application agent can make requests to DynamoDB directly. 

Upon receiving request, DynamoDB uses IAM to authenticate request and determine the capabilities allowed for the user (incl. API-level permissions through IAM service integration).
By using Per-Client Embedded Token, it is possible for a developer to achieve item level access control.


There is no additional charge for using FGAC. You only pay for the provisioned throughput and storage associated with the DynamoDB table.


Amazon API Gateway as a proxy for DynamoDB
By using proxy, it is not possible for a developer to achieve item level access control.



### Local secondary index}

 A local secondary index lets you query over a single partition, as specified by the hash key value in the query. 

A global secondary index lets you query over the entire table, across all partitions.


The key of a local secondary index consists of a hash key and a range key.
For each hash key, the total size of all indexed items must be 10 GB or less.

When you query a local secondary index, you can choose either eventual consistency or strong consistency.


## Amazon Neptune}

Graph DB

edges vertitices each with attributes

read replicas

POT

S3 backeup continuous

AZ replication



## Amazon DocumentDB}

 (with MongoDB compatibility) 


## AWS Database Migration Service (DMS)}


-
Migrate databases to AWS 
-
Source database remains fully operational during migration
-
homogeneous migrations such as Oracle to Oracle
-
heterogeneous migrations between different database platforms, such as Oracle or Microsoft SQL Server to Amazon Aurora. 
-
you can continuously replicate data with high availability and consolidate databases into a petabyte-scale data warehouse by streaming data to Amazon Redshift and Amazon S3


## AWS Schema Conversion Tool (SCT)}





## Events, queuing, streaming}

## Cloud Watch Events }

Near real-time stream of system events.

Events  - AWS resources can generate events when their state changes also can have scheduled automated actions.
Rules  - matches incoming events and routes them to targets for processing. A single rule can route to multiple targets, all of which are processed in parallel. Rules are not processed in a particular order. 
Targets - processes events. EC2 instances, Lambda functions, Kinesis streams, ECS tasks, Step Functions state machines, SNS topics, SQS queues, and built-in targets. A target receives events in JSON format.

### Events delivered via CloudTrail}

Use CloudWatch Events with services that do not emit events, by watching for events delivered via CloudTrail. 


- AWS CloudTrail trail for S3 data events



## AWS Simple Notification Service (SNS)}


- Publish Subscribe
- send time-critical messages 
- message


Does not encrypt data at rest

```
aws sns create-topic     --name my-topic

aws sns add-permission -\
    -topic-arn arn:aws:sns:us-west-2:123456789012:MyTopic \
    --label Publish-Permission \
    --aws-account-id 987654321098 \
    --action-name Publish

aws sns list-topics

aws sns publish \
    --topic-arn "arn:aws:sns:us-west-2:123456789012:my-topic" \
    --message file://message.txt

aws sns subscribe \
    --topic-arn arn:aws:sns:us-west-2:123456789012:my-topic \
    --protocol email \
    --notification-endpoint my-email@example.com


aws sns confirm-subscription \
    --topic-arn arn:aws:sns:us-west-2:123456789012:my-topic \
    --token 2336412f37fb687f5d51e6e241d7700ae02f7124d8268910b858cb4db727ceeb2474bb937929d3bdd7ce5d0cce19325d036bc858d3c217426bcafa9c501a2cace93b83f1dd3797627467553dc438a8c974119496fc3eff026eaa5d14472ded6f9a5c43aec62d83ef5f49109da7176391

aws sns list-subscriptions

aws sns list-subscriptions-by-topic     --topic-arn "arn:aws:sns:us-west-2:123456789012:my-topic"


\# opted out of receiving SMS messages from the current AWS account.
aws sns check-if-phone-number-is-opted-out     --phone-number 555-555-0100

```


## AWS Simple Queuing Service (SQS)}

Limits

- KMS The AWS KMS per-account limit (100 TPS by default).
- KMS  transactions per second (TPS) 
- KMS Data key reuse period: 1 minute to 24 hours.  default 300 seconds?
- MaximumMessageSize: 1,024 bytes (1 KB), and 262,144 bytes (256 KB).  SetQueueAttributes. SQS Extended Client Library for Java allows bigger message sizes by referencing S3 object up to 2GB.
- unlimited number queues and messages in a queue
- 120,000 max in-flight messages for standard queues, 20,000 for FIFO queues.
- Queue names: alpha,hypthen, underscore, up to 80 characters - unique within account and region.
-




- Queue metadata (queue name and attributes)
- Message metadata (message ID, timestamp, and attributes)
- Per-queue metrics


Message retention period: 1 minute to 14 days, default is 4 days.
SQS queues with SSE : $300 seconds \times 100 TPS / 1 IAM user = 30,000 queues$


- Pay per use
- Point to point queue, guaranteed delivery, messages persisteded across multiple AZs.
- Security 

- HTTPS and TLS
- Enable SSE on new or existing queue with CMK (aws-managed or custom), configure KMS key policies to allow SSE.  Encrypts just body
- SQS Access Policy (Resource based policies) 
- For access on account basis, just add AddPermission(queue, Principal, actions) action for SendMessage and ReceiveMessage which generates a policy


- Standard queue - order not guaranteed, at least once delivery (duplicates possible, so applications must be idempotent)
- Polling, short or long polling (with timeout, best 1..20 seconds)
- FIFO queue - order guaranteed, exactly once processing (no duplicates), consumer must process and delete messages.

- Message groups, all in group are delivered in order (set group ID)

- Temporary queue client creates a Virtual Queue for Response messages (requet-response pattern), no cost since not a real queue no need to persist.

- One can assign a priority to a message
- Poison pills messages - received but not processed, to signal a consumer to end its work so it is no longer waiting for new inputslike 
closing a socket.
- API

- SendMessageBatch/DeleteMessageBatch - reduces costs
- AmazonSQSBufferedAsyncClient
- Supports JMS 1.1
- PurgeQueue





- Visibility Timeout - period (after one consumer has started processing the message) during message is hidden from other consumers.
- Must delete a message else it can be received multiple times.
- Delete a deleted message returns success, idempotent
- Delay queues and Message Timers: can set a DelaySeconds attributes on queue or on individual messages in Standard Queues (not FIFO)  (0 seconds to 15 minutes, default 0).   Retroactive for FIFO queues but not for Standard queues.   Might be useful for a system with Eventual Consistency semantics.

- Up to 10 meta data attributes: name, type (string, binary, number), value

- Sent timestamp

- SendMessage, ReceiveMessage, and DeleteMessage API requests 10- low 100 ms
- 3,000 messages per second with batching, or up to 300 messages per second without batching
- Anonymous sender - IP Address provided

- Cloudwatch metrics :ApproximateNumberOfMessagesDelayed,
ApproximateNumberOfMessagesVisible ,
ApproximateNumberOfMessagesNotVisible 



- SSE encrypts data at rest 




```
aws sqs create-queue --queue-name MyQueue --attributes file://create-queue.json

Input file (create-queue.json):

{
  "RedrivePolicy": "{\"deadLetterTargetArn\":\"arn:aws:sqs:us-east-1:80398EXAMPLE:MyDeadLetterQueue\",\"maxReceiveCount\":\"1000\"}",
  "MessageRetentionPeriod": "259200"
}


aws sqs purge-queue --queue-url https://sqs.us-east-1.amazonaws.com/80398EXAMPLE/MyNewQueue

aws sqs add-permission --queue-url https://sqs.us-east-1.amazonaws.com/80398EXAMPLE/MyQueue --label SendMessagesFromMyQueue --aws-account-ids 12345EXAMPLE --actions SendMessage

aws sqs list-dead-letter-source-queues --queue-url https://sqs.us-east-1.amazonaws.com/80398EXAMPLE/MyDeadLetterQueue


aws sqs send-message --queue-url https://sqs.us-east-1.amazonaws.com/80398EXAMPLE/MyQueue --message-body "Information about the largest city in Any Region." --delay-seconds 10 --message-attributes file://send-message.json

# Delivers up to ten messages to the specified queue.
aws sqs send-message-batch --queue-url https://sqs.us-east-1.amazonaws.com/80398EXAMPLE/MyQueue --entries file://send-message-batch.json

aws sqs receive-message --queue-url https://sqs.us-east-1.amazonaws.com/80398EXAMPLE/MyQueue --attribute-names All --message-attribute-names All --max-number-of-messages 10




```


### Dead letter queue}

Sent to Dead letter queue - after a set number of failed processing attempts

If a message spends 1 day in the original queue before being moved to a dead-letter queue, and the retention period of the dead-letter queue is set to 4 days, the message is deleted from the dead-letter queue after 3 days. 

Always set the retention period of a dead-letter queue to be longer than the retention period of the original queue.


## Guaranteed delivery}


- Use SNS for publish to multiple SQS queues
- Each SQS queue subscribes to an SNS topiuc


## Amazon MQ}


- Apache ActiveMQ
- JMS, NMS, AMQP, STOMP, MQTT, and WebSocket
- Over AWS EFS
- 99.9\% for active/standby message brokers.


## Amazon Kinesis Streams}

Kinesis Firehouse


- Real time process of streaming big data
- Read and replay messges to multiple Amazon Kinesis Applications
- Amazon Kinesis Client Library (KCL) - all records in a partition to the same record processor
- 99.9\% for active/standby message brokers.



Kinesis Data Streams Producers

puts data records into Amazon Kinesis data streams. For example, a web server sending log data to a Kinesis data stream is a producer. 

A consumer processes the data records from a stream

Data Retention Period 24h-168h




## Workflow and batch processing}


## AWS Simple workflow service (SWF)}

Use Step functions.

## AWS Batch}

Run hundreds of thousands of batch computing jobs on EC2 and EC2 Spot.

Jobs specify their memory requirements and number of vCPUs.  \% of on demand pricing one is willing to pay (rest is Spot)
specify number and type of accelerators.

min, max and desired vCPUS

Specify volume and specific resource requirements for sumbitted batch jobs. 

dynamically provisions the optimal quantity and type of compute resources (e.g., CPU or memory optimized instances) based on the volume and specific resource specified.

AWS Batch Compute Resource is an EC2 instance.

Compute Environments:

Managed Compute Environments which are provisioned and managed by AWS

Unmanaged Compute Environments managed by customers - provide a mechanism to leverage specialized resources such as Dedicated Hosts, larger storage configurations, and Amazon EFS.

Amazon ECS to execute containerized jobs and therefore requires the ECS Agent


no need to install and manage batch computing software or server clusters

```
{
"containerProperties": {
  "vcpus": 1,
  "image": "nvidia/cuda:9.0-base",
  "memory": 2048,
  "resourceRequirements" : [
    {
     "type" : "GPU",
     "value" : "1"
   }
]
```

## AWS Data Pipeline}


- 
At specified intervals, moves data between different AWS and on-premises compute and storage services, as well as on-premises 
- 
regularly access your data where it’s stored, transform and process it at scale
- 
efficiently transfer the results to Amazon S3, Amazon RDS, Amazon DynamoDB, and Amazon EMR etc,



## AWS Step functions}





## DevOps}


- CloudFormation
- OpsWork
- CodeCommit
- CodeBuild
- CodeDeploy
- CodePipeline
- 


## Console}

user name and password

MFA: hardware (Gemalto), Virtual MFA (Google), SMS message


## Command line interface (CLI)}

```
$ aws help
$ aws ec2 help
$ aws iot help
```


Input to CLI commands using JSON formatted files
```
--cli-input-json 
```

To filter output of CLI commands
```
-- query
```


```
$ aws configure

~/.aws/credentials
\%UserProfile\%\\.aws\\credentials

[default]
aws_access_key_id=AKIAIOSFODNN7EXAMPLE
aws_secret_access_key=wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY

~/.aws/config
[default]
region=us-west-2
output=json

```


key pairs

ssh-add ?

### Boto}

Boto (boto3) AWS SDK for Python
Waiter - for short wait while launching instances or creating other AWS resources


## CloudFormation}

Supports blue/green deployments


-  Templates: JSON/YAML
-  Stack
-  Stack Policy (JSON) - prevents unintentional update/delete
-  DeletionPolicy - can specify Retain for some resources
-  To update stacks: 

- direct update
- create and execute change stes

- Allow in place upgrade of applications without replacing instances

-
 A stack instance refers to a stack in a specific account and region

-
Customize application using JSON/YAML



```
aws cloudformation create-stack --stack-name myteststack \
   --template-body file://sampletemplate.json \
   --parameters ParameterKey=KeyPairName,ParameterValue=TestKey ParameterKey=SubnetIDs,ParameterValue=SubnetID1\\,SubnetID2
```

### CloudFormation Template}

```
{
  "AWSTemplateFormatVersion" : "version date",

  "Description" : "JSON string",

  "Metadata" : {
    template metadata
  },

  "Parameters" : {
    -- refer to parameters from the Resources and Outputs sections

    set of parameters
  },

  "Mappings" : {
    -- conditional parameters?
    -- Use Fn::FindInMap intrinsic function in the Resources and Outputs sections.

    set of mappings
  },

  "Conditions" : {
    set of conditions
  },

  "Transform" : {
  -- for serverless/lambda
   -- AWS SAM syntax to declare resources
   -- also AWS::Include transforms

    set of transforms
  },

  "Resources" : {
    -- only required section
    set of resources
  },

  "Outputs" : {
    -- values that are returned whenever you view your stack's properties
     --- aws cloudformation describe-stacks

    set of outputs
  }
}
```

```
aws cloudformation validate-template --template-body file://sampletemplate.json
```



### Stacks}

A list of any of the stacks you have created or have deleted up to 90 days ago.
list-stacks returns summary information about any of the running or deleted stacks (up to 90 days), including the name, stack identifier, template, and status.
filter results by stack status, CREATE\_COMPLETE and DELETE\_COMPLETE. 

```

aws cloudformation list-stacks --stack-status-filter CREATE_COMPLETE

aws cloudformation describe-stacks --stack-name myteststack
```


### Change set}

```
aws cloudformation create-change-set \
    --stack-name my-application \
    --change-set-name my-change-set \
    --template-body file://template.yaml \
    --capabilities CAPABILITY_IAM


aws cloudformation update-stack-set \
    --stack-set-name my-stack-set \
    --use-previous-template \
    --tags Key=Owner,Value=IT


aws cloudformation execute-change-set \
    --change-set-name my-change-set \
    --stack-name my-stack
```


### Package}

Packages the local artifacts (local paths) that your AWS CloudFormation template references. 
uploads local artifacts to an S3 bucket:  source code for an AWS Lambda function or a Swagger file for an AWS API Gateway REST API
Returns a copy of template, replacing references to local artifacts with the S3 location where the command uploaded the artifacts

```
aws cloudformation package --template-file /path_to_template/template.json --s3-bucket bucket-name --output-template-file packaged-template.js
```


## AWS Serverless Application Model (AWS SAM)}


```
\$ sam init   \#Step 1 - Download a sample application


\$ #Step 2 - Build your application
\$ cd sam-app
\$ sam build

\#Step 3 - Deploy your application
\$ sam deploy --guided


sam local start-api
curl http://127.0.0.1:3000/hello

One off invocation:
sam local invoke "HelloWorldFunction" -e events/event.json

...

aws cloudformation delete-stack --stack-name aws-sam-getting-started --region region
```


If your application created a HTTP endpoint, the Outputs generated by sam deploy also show you the endpoint URL for your test application. You can use curl to send a request to your application using that endpoint URL. For example:

```
curl https://<restapiid>.execute-api.us-east-1.amazonaws.com/Prod/hello/
```

## OpsWorks}



-
Customize application using JSON/YAML
-
server configuration as code
-
How servers  configured, managed, deployed
-
Supports blue/green deployments



-  Chef
-  Puppet



OpsWork Stack configure life cycle event - on all instances whenever a any single instance goes on or off line.

## CodeCommit}


- 


## CodeBuild}


- 


## CodeDeploy}


- 
Supports blue/green deployments


## CodePipeline}


- 







# Management}




## Disaster recovery}


-
Recovery Point Objectives (RPOs)
-
Recovery Time Objectives (RTOs)

-
Disaster Recovery Plan (DRP)

-
Multi-site active-active Disaster Recovery  method  RPO=0,  RTO=0


-
Backup restore Disaster Recovery  - bare minimum Disaster Recovery  

-
Pilot light Disaster Recovery scenario a minimal version of an environment is always running in the cloud. 
(analogy with gas heater)

-
Warm standby Disaster Recovery  method  RPO=0,  RTO= ... n > 0 ...  , scaled down version , extends pilot light 

-
CloudEndure for Disaster Recovery:
sub-second Recovery Point Objectives (RPOs).
Recovery Time Objectives (RTOs) of minutes








## AWS Config}

Tracks how AWS Resources are configured at a given point in time.

Configuration Snapshot (POT) -> Audit Report for Auditors


Resource configuration

- To see the impact of changes
- Configuration at a Point in Time (POT)
- EBS Volume - Create TS, Attached TS, Detached TS ...
- Users - permissions TS ...


Configuration Recorder

Does not record the Principal who made changes just a configuration item with timestamp.

Configuration item

- Point in Time (POT) timestamp
- Resource type
- ARN
- Time of Creation (TOC) timestamp
- Cannot be manually deleted can keep from 30 days to 7 years, the defaul is 7 years)






## AWS Trusted Advisor}


- security groups for unrestricted port access 0.0.0.0/0
- root account for MFA enabled
- Service limits - Usage more than 80\% of service limit






## AWS System Manager}

Group and view operational data for groups of resources and automate operational tasks.
Incremental roll out of changes.

## AWS Systems Manager Run Command}


Run remotely and securely on managed instances (Amazon EC2 instance or on-premises machine in ahybrid environment)


-
Configure IAM roles.

For EC2 Instances: create an IAM instance profile and attach it to machines.

For on-premises servers and VMs, create an IAM service role for a hybrid environment.

-
Allowing HTTPS (port 443) outbound traffic to the Systems Manager endpoints.
-
Install a TLS certificate.
-
Register on-premises servers and VMswith Systems Manager (managed instance activation process)
-
Install SSM Agent on each managed instance.


Use aws:runPowerShellScript plugin or the AWS-RunPowerShellScript command document, with PowerShell Core,  to run PowerShell scripts on Linux instances.

```
aws ssm list-documents  \#  lists all of the documents available for your account based on IAM permissions

aws ssm list-document-versions --name "document name" \# List doc versions

# run a command that uses an SSM document version.

aws ssm send-command --document-name "AWS-RunShellScript" --parameters commands="echo Hello",executionTimeout=3600 --instance-ids instance-ID --endpoint-url "https://us-east-2.amazonaws.com" --region "us-east-2" --document-version "\$DEFAULT, \$LATEST, or a version number"

# Send command to targets using tags
aws ssm send-command --document-name name --targets Key=tag:tag_name,Values=tag_value [...]

# Send command to targets using resource group
aws ssm send-command --document-name --targets Key=resource-groups:name,Values=resource-group-name [...]

# Send command to targets using instance ids
aws ssm send-command --document-name name --targets Key=instanceids,Values=ID1,ID2,ID3 [...]

aws ssm cancel-command --command-id "command  ID" --instance-ids "instance ID"

# Control how many servers run the command at the same time by using the max-concurrency parameter 
aws ssm send-command --document-name name --max-concurrency 10 --targets Key=tag:Environment,Values=Development [...]
aws ssm send-command --document-name name --max-concurrency 10% --targets Key=tag:Department,Values=Finance,Marketing Key=tag:ServerRole,Values=WebServer,Database [...]

#  control the execution to many of instances by setting an error limit using max-errors parameters (Stop after __ errors field)
aws ssm send-command --document-name name --max-errors 10 --targets Key=tag:Database,Values=Development [...]
aws ssm send-command --document-name name --max-errors 10% --targets Key=tag:Environment,Values=Development [...]
```



## AWS SM State Manage}
## AWS SM Patch Manager}

Baseline

 patch baseline defines which patches are approved for installation on your instances

can specify approved or rejected patches one by one. 

create auto-approval rules to specify that certain types of updates (for example, critical updates) should be automatically approved

rejected list overrides both the rules and the approve list.

a patch is installed on an instance only if it applies to the software on the instance, even if the patch has otherwise been approved for the instance.

Patch Complaince Dashboard

EC2 Maintenance windows

auto approval window - Auto Approval Delay: Time to wait (Days) before automatic approval)



predefined patch baselines for each of the operating systems supported by Patch Manager (you can't customize them)

AWS-AmazonLinuxDefaultPatchBaseline - Amazon Linux
AWS-DefaultPatchBaseline	 - Windows Server
etc.

custom patch baselines control over which patches are approved or rejected for your environment.




## AWS SM Distributor}

Package management

## AWS SM Session Manager}

Login shell

Replaces Bastion hosts.

## AWS SM Parameter Store}
## AWS SM AppConfig}
## AWS SM Inventory }

Runs a lightweight agent on EC2 Instances or on-premises instances.

## AWS SM Config Compliance}

Scan for:
 patch compilance
config inconsistencies

## AWS SM Explorer}

Customizable dashboard

Displays OpsData

## AWS SM OpsCenter}

OpsItem





## Pen test}

OT includes ICS.  ICS includes PLC, SCADA and DPC.
PLC, SCADA and DPC overlap.

Operational Technology (OT) refers to computing systems that are used to manage industrial operations as opposed to administrative operations. Operational systems include production line management, mining operations control, oil and gas monitoring etc.

Industrial control systems (ICS) is a major segment within the operational technology sector. It comprises systems that are used to monitor and control industrial processes. This could be mine site conveyor belts, oil refinery cracking towers, power consumption on electricity grids or alarms from building information systems. ICSs are typically mission-critical applications with a high-availability requirement.

Most ICSs fall into either a continuous process control system, typically managed via programmable logic controllers (PLCs), or discrete process control systems (DPC), that might use a PLC or some other batch process control device.


Remote terminal units (RTUs)

Most ICSs fall into either a continuous process control system, typically managed via programmable logic controllers (PLCs), or discrete process control systems (DPC), that might use a PLC or some other batch process control device.

Industrial control systems (ICS) are often managed via a Supervisory Control and Data Acquisition (SCADA) systems that provides a graphical user interface for operators to easily observe the status of a system, receive any alarms indicating out-of-band operation, or to enter system adjustments to manage the process under control.

Supervisory Control and Data Acquisition (SCADA) systems display the process under control and provide access to control functions. A typical configuration is shown in Figure 1 - Typical SCADA Configuration Figure 1.

Supervisory control and data acquisition is a control system architecture comprising computers, networked data communications and graphical user interfaces for high-level process supervisory management,


## Q-in-Q tunneling}

In Q-in-Q tunneling, as a packet travels from a customer VLAN (C-VLAN) to a service provider's VLAN, a customer-specific 802.1Q tag is added to the packet. 

The additional tag is used to segregate traffic into service-provider-defined service VLANs (S-VLANs). 

The original customer 802.1Q tag of the packet remains and is transmitted transparently, passing through the service provider's network. 

As the packet leaves the S-VLAN in the downstream direction, the extra 802.1Q tag is removed.

Using Q-in-Q tunneling, providers can segregate or bundle customer traffic into fewer VLANs or different VLANs by adding another layer of 802.1Q tag

Metroplitan Area LANS






## Glossary}


- [iSCSI]
- [POT] point in time 
- 
- 
- [Advanced Configuration and Power Interface (ACPI)]
OS to discover, configure computer hardware components, to perform power management by (for example) putting unused components to sleep, and to perform status monitoring.
ACPI shutdown is a signal sent to the OS by an ACPI compliant chipset, e.g. when you push the PCs power button. 








