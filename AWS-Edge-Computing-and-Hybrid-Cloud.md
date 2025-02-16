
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





## Lambda@Edge

run code across AWS locations globally without provisioning or managing servers, responding to end users at the lowest network latency. 

## AWS Cloudfront CDN

Cloudfront - content delivery network


- OAI - Origin Access Identifier
-  Signed-URL (c.f. S3 pre-signed URL)
- Static or dynamic websites
- Origin: Load Balancer (ALB?), S3 Bucket, Web server (on EC2 instance or on premises?)


## AWS Storage Gateway


- Tape Gateway
- File Gateway - local cache, NFS ...
- Stored Volumes - iSCSI, store locally complete dataset at on premises datacenter - asynchronously S3 and Glacier for backups
- Cached volumes - iSCSI, caches most frequently accesses data, 32 TiB, iSCSI


## AWS Direct Connect


- 1 Gbps and 10 Gbps
- Dedicated lines from on-premises
- BGP
- Virtual Interface - - access on EC2 Instance in one VPC using private IP
- Multiple Virtual Interfaces (in different VPCs) can share one direct connec connection
- Bidirectional Forwarding Detection (BFD) - enable for fast detection and failover

- uses 802.1Q VLANs to connect to Amazon VPC using private IP addresses

### Q-in-Q tunneling

In Q-in-Q tunneling, as a packet travels from a customer VLAN (C-VLAN) to a service provider's VLAN, a customer-specific 802.1Q tag is added to the packet. 

The additional tag is used to segregate traffic into service-provider-defined service VLANs (S-VLANs). 

The original customer 802.1Q tag of the packet remains and is transmitted transparently, passing through the service provider's network. 

As the packet leaves the S-VLAN in the downstream direction, the extra 802.1Q tag is removed.

Using Q-in-Q tunneling, providers can segregate or bundle customer traffic into fewer VLANs or different VLANs by adding another layer of 802.1Q tag

Metroplitan Area LANS

## Network to Amazon VPC Connectivity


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

### AWS Virtual Private Gateway (VPG)

Enable automatic route propogation so no need to manually enter VPN routes into route tables.

```
aws ec2 enable-vgw-route-propagation --route-table-id rtb-22574640 --gateway-id vgw-9a4cacf3
```

### Border Gateway Protocol (BGP)


- BGP
- BGP Prefix - advertise routes
- Autonomous System


### Virtual Private Network (VPN)


- VPN IPSec - tunnel
- VPN IPSec - transport
- VPN SSH - portal
- VPN SSH - tunnel


