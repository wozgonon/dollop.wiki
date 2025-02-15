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

