AWS provides a number of Security Tools that produce logs for monitoring by a SIEM.
AWS tools are rather black box, one just enables them and the names and APIs have been stable for years (compare with Microsoft 365/Azure Security Tools).


## AWS GuardDuty

Continuous monitoring of AWS accounts and workloads. Analyses continuous streams of meta data from:

- VPC Flow log
- AWS CloudTrail
- Route53 DNS logs


Amazon GuardDuty threat intelligence is made up of IP addresses and domains known to be used by attackers supplied by AWS and third parties, cannot provide custom rules.

### Detects threats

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


### Finding types

Security findings delivered to Console and to AWS CloudWatch Events in JSON, retained for 90 days.

- Backdoor Finding Types
- Behavior Finding  Types
- CryptoCurrency Finding Types
- PenTest Finding Types
- Persistence Finding Types
- Policy Finding Types
- PrivilegeEscalation Finding Types
- Recon Finding Types
- ResourceConsumption Finding Types
- Stealth Finding Types
- Trojan Finding Types
- Unauthorized Finding Types



## AWS Config

Tracks how AWS Resources are configured at a given point in time.

- Configuration Snapshot (POT) -> Audit Report for Auditors


Resource configuration

- To see the impact of changes
- Configuration at a Point in Time (POT)
- EBS Volume - Create TS, Attached TS, Detached TS ...
- Users - permissions TS ...


### Configuration Recorder

Does not record the Principal who made changes just a configuration item with timestamp.

Configuration item

- Point in Time (POT) timestamp
- Resource type
- ARN
- Time of Creation (TOC) timestamp
- Cannot be manually deleted can keep from 30 days to 7 years, the defaul is 7 years)


## AWS Cloudtrail


- 5 trails per account
- read and write operations
- data and management events
- data events: GET/PUT S3 Object, execute Lambda function
- Writes to S3
- Every hour can write digest files to S3 bucket with digest of S3 log object and previous S3 log object


```
aws cloudtrail create-trail --name Trail1 --s3-bucket-name my-bucket --is-multi-region-trail

aws cloudtrail start-logging --name Trail1

aws cloudtrail put-event-selectors --trail-name TrailName --event-selectors '[{"ReadWriteType": "All","IncludeManagementEvents": true,"DataResources": [{"Type":"AWS::S3::Object", "Values": ["arn:aws:s3:::mybucket/prefix","arn:aws:s3:::mybucket2/prefix2"]},{"Type": "AWS::Lambda::Function","Values": ["arn:aws:lambda:us-west-2:999999999999:function:hello-world-python-function"]}]}]'

aws cloudtrail list-public-keys --start-time 2016-01-01T20:30:00.000Z
aws cloudtrail validate-logs --trail-arn arn:aws:cloudtrail:us-east-1:123456789012:trail/Trail1 --start-time 20160129T19:00:00Z
```


### Global CloudTrail

For most services, events are sent to the region where the action happened. 

For global services such as IAM, AWS STS, and Amazon CloudFront, events are delivered to any trail that has the Include global services option enabled.


## AWS Trusted Advisor


- security groups for unrestricted port access 0.0.0.0/0
- root account for MFA enabled
- Service limits - Usage more than 80\% of service limit


## AWS Inspector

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



## AWS Macie

Uses ML to scan S3 obejcts for sensitive data:

- Personally Identifiable Information (PII) - for GDPR.
- Intellectual Property (IP)



