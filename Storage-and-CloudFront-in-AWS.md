

## AWS Simple Storage Service (S3) Storage

Buckets created after September 30, 2020, will support only virtual hosted-style requests.

Virtual hosted style URL:

https://bucket-name.s3.Region.amazonaws.com/key name

https://my-bucket.s3.us-west-2.amazonaws.com/puppy.png

path-style URLs

https://s3.Region.amazonaws.com/bucket-name/key name

https://s3.us-west-2.amazonaws.com/mybucket/puppy.jpg


can access a bucket through an S3 access point.

https://access-point-name.s3-accesspoint.region.amazonaws.com.


### Server Access Logs

S3 has a REST API

### Access

Use:

 IAM Policies (no principal) and/or Bucket policies (principal

ACL (legacy)

Therse are taken in union, deny wins


### Buckets

A global resource

TODO give two URLs

DNS characters

Globally unique name cannot rename a bucket, cannot update the name must create a new on

### Storage class


- Standard 99.999999999 durability
- Standard-IA (SIA)
- Standard-OneZone-IA
- Glacier 99.999,999,999 \%durability,  \$0.004 per GB per month, miniumum billing 90 days, retrieval minutes to hours (minutes using using expedited retrieval)
- Glacier Deep archive 99.999,999,999 \%durability, miniumum billing 180 days, retrieval up to 12 hours, bulk option peta bytes in less than 48 hours.   \$0.00099 per gigabyte per month ,  storage cost is up to 75\% less than for S3 Glacier storage 


```
$  aws s3 cp new.mov s3://abc-videos-raw/ --storage-class DEEP_ARCHIVE
```

Charged for

- Storage class
- Storage
- Requests GET, PUT, COPY
- Amount of data transferred out of the Amazon S3 region.



Must enable bucket versioning to manage S3 lifecycle policies.

### Amazon S3 event notifications

SNS, SQS or Lambda


## AWS Elastic File System (EFS) Storage

A regional service storing data within and across multiple Availability Zones (AZs) for high availability and durability.
Amazon EC2 instances can access your file system across AZs, regions, and VPCs.
on-premises servers can access using AWS Direct Connect or AWS VPN.

Storage class

- Standard
- Infrequent Access storage class (EFS IA). 


Posix compliant
 EFS Lifecycle Management



## Cloudfront


```
aws cloudfront create-distribution \
    --origin-domain-name awsexamplebucket.s3.amazonaws.com \
    --default-root-object index.html

ws cloudfront update-cloud-front-origin-access-identity \
    --id E74FTE3AEXAMPLE \
    --if-match E2QWRUHEXAMPLE \
    --cloud-front-origin-access-identity-config \
        CallerReference=cli-example,Comment="Example OAI Updated"

aws cloudfront sign \
    --url https://d111111abcdef8.cloudfront.net/private-content/private-file.html \
    --key-pair-id APKAEIBAERJR2EXAMPLE \
    --private-key file://cf-signer-priv-key.pem \
    --date-less-than 2020-01-01
```


### Field level encryption

Field-Level Encryption security of sensitive data, such as credit card numbers or personally identifiable information (PII) like social security numbers.

further encrypts sensitive data in an HTTPS form using field-specific encryption keys (which you supply) before a POST request is forwarded to your origin. 

so sensitive data can only be decrypted and viewed by certain components or services in your application stack.

All these web applications use SSL/TLS encryption between the end user and CloudFront, and between CloudFront and your origin.


