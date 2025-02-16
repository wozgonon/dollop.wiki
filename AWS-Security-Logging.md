AWS provides a number of Security Tools that produce logs for monitoring by a SIEM.
AWS tools are rather black box, one just enables them and the names and APIs have been stable for years (compare with Microsoft 365/Azure Security Tools).


## AWS GuardDuty

Continuous monitoring of AWS accounts and workloads. Analyses continuous streams of meta data from:

- VPC Flow log
- AWS CloudTrail
- Route53 DNS logs


Amazon GuardDuty threat intelligence is made up of IP addresses and domains known to be used by attackers supplied by AWS and third parties, cannot provide custom rules.

## Detects threats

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


## Finding types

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


Configuration Recorder

Does not record the Principal who made changes just a configuration item with timestamp.

Configuration item

- Point in Time (POT) timestamp
- Resource type
- ARN
- Time of Creation (TOC) timestamp
- Cannot be manually deleted can keep from 30 days to 7 years, the defaul is 7 years)


## AWS Trusted Advisor


- security groups for unrestricted port access 0.0.0.0/0
- root account for MFA enabled
- Service limits - Usage more than 80\% of service limit


