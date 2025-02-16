
An AWS Virtual Private Cloud (VPC) is like ones own data-center.

```
Account -> Region -> VPC -> subnet -> Instance
```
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


- VPC has a default tenancy - Dedicated tenancy ensures all EC2 instances that are launched in a VPC run on hardware that's dedicated to a single customer. Might be a compliance requirement.



## Subnets


- Public subnet - a subnet with defaul route pointing to Internet Gateway
- A subnet is a collection of EC2 instances
- 200 subnets per VPC.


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

AllocationStrategy.  useful when your preferred instance types have changed. With Spot allocation strategy
  can gradually rebalance the distribution of Spot Instances across:

- If lowest-price:  rebalance across N lowest priced Spot pools.
- capacity-optimized,  Spot pools where there is more available Spot capacity. You can also gradually replace On-Demand Instances of a lower priority type with On-Demand Instances of a higher priority type.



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

- spin up a new instance at inService state typically less that 5 minutes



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


## EC2 Instances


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


### Amazon Machine Images (AMI)


CopyImage API to copy AMI across regions.   AMI ID will change when copied to another region.


Defaults User names for AMI
for ssh

Amazon Linux	ec2-user	
Ubuntu	ubuntu
RHEL 6.4 and later	ec2-user
Debian	admin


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

### Fast snapshot restore

When you enable fast snapshot restore for a snapshot, it takes 60 minutes per TiB to optimize the snapshot



### Input Ouput Operations per Second (IOPS)

- For new volumes no pre-warming is required (max performance available immediately)
- For volumes restored from snapshot - blocks must be pulled from S3 so initialization is required for max performance
- Transfer Acceleration -
- Snapshots occur asynchronously
- Point-in-time snapshot created immediately but status of snapshot pending until completion (hours for initial snapshots or with lots of changes)
- application consistent snapshot - flush caches to disk and stop all I/O


## Elastic Load balancer (ELB)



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

### Controller service

ELB consists of two components: the load balancers and the controller service. 

The load balancers monitor the traffic and handle requests that come in through the Internet. 

The controller service monitors the load balancers, adding and removing load balancers as needed and verifying that the load balancers are functioning properly.

### SSL

SSL termination on LB

SSL certificate will be installed at ELB and the listener port should be changed from 80 to 443 to allow the traffic to reach EC2


### Application Load balancer (ELB)}

Server Name Indication (SNI) automatically enabled when you associate more than one TLS certificate


### Network Load balancer (NLB)



### NAT Gateway

One per AZ (redundency provided within AZ)
No autoscaling
In public subnet
A managed service not an instance, so no security group

## Subnet monitoring

- VPC Flow Logs - IP headers
- VPC Mirroring - IP headers and entire payload
- AWS Inspector

