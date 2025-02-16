This is a nice service for certain applications. 
It can be a pain to create and remove a machine you only need for a short time
It manages your EC2 instances for you and avoids the risk of paying for machine time you no longer need.
   A suitable use cases might be long running calculations or password cracking for red teams.


## AWS Batch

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