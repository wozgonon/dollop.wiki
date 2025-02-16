
- Sends metrics to Cloudwatch, provides detailed (1 minute metrics) monitoring of Route53 by default

-Failover/Routing
-AWS Acceptable Use Policy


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
- [CNAME] redirect DNS queries to any DNS record.  can't create a CNAME record that has the same name as the hosted zone (the zone apex).
- [ALIAS] An AWS extension. Can mostly create an alias record with same name as the hosted zone (the zone apex)


Route to AWS specific resource: API Gateway, Cloudfront, VPC interface endpoint, Beanstalk, ELB, AWS Global Accelerator, S3 bucket congured as a website, Another Route 53 record in the same hosted zone

If IP address of one of these changes then Route53 updates auomatically
e.g. lb1-1234.us-east-2.elb.amazonaws.com

Route 53 uses the default TTL for the resource.
Always returns an IP address v4 or v6?
Lookup is free for billing.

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

 
- [Active-active failover]when you want all of your resources to be available the majority of the time.

specify Failover for the routing policy

- [Active-active-passive failover]
- [Active-passive failover] a primary resource(s) to be available the majority of the time and secondary resource(s) to be on standby 
- [Active-Passive Failover with Weighted Records] give some records non-zero weights and others zero-weights




