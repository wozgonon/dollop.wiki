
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



