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

