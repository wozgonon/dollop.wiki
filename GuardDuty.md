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



