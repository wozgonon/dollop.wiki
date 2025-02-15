

### Hardware Security Module (HSM)

All keys held on HSMs.
Tamper proof hardware

## CloudHSM - Security

Dedicated single-tenancy HSM

automatically load balances requests

For availability and durability (additional cryptographic capacity).
Securely duplicates keys stored in any HSM to all of the other HSMs in the cluster.
Using at least two HSMs across multiple AZs is recommended 


## AWS Key Management System (KMS)

Scope of KMS keys is region-specific

Central management of encryption keys.

Runs as a separate service.


Limits

- KMS The AWS KMS per-account limit (100 TPS by default).
- KMS  transactions per second (TPS) 
- KMS Data key reuse period: 1 minute to 24 hours.  default 300 seconds?
- AWS managed keys - held on HSM , never exported
- CMK Custom Master Key - held on HSM, never exported
- Data key - can be exported


GenerateDataKey API - returns plaintext and ciphertext (encrypted using specified CMK) copies of data key

Envelope encryption - encrypt plaintext data with unique data key then encypt the data key with a KEK (Key Encryption Key).
KEK may be encrypted with another KEK or with a Master Key.
Master Key is plain text held in a tamper proof HSM.

Policies
Either AWS managed keys or CMK

### Cryptographic delete / shredding

AWS KMS Managed Keys have no expiry

Manually disable, check for access failures then schedule for deletion of keys to make encypted data inaccessible.
For GDPR.

Manually schedule for deletion
There is no delete - one has to wait 7-30 days wait period

Cryptographic delete/shredding means deleting the encryption keys rather than deleting the encrypted data, making decryption impossible.


### Encryption at rest

Native data encryption at rest

 Encryption at rest using the AWS owned CMK


- SSE-S3 - Amazon managed keys
- SSE-KMS - custom managed keys, CMS encrypted data key stored with data in S3 Object Version 
- SSE-C - data keys provided by client in every request - not persisted by AWS
- EBS encryption at rest, CMS encrypted data key stored with data in volume
- RDS encryption at rest
- 
AWS owned CMK – Default encryption type. The key is owned by DynamoDB
- 
AWS managed CMK – key is stored in your account is managed by AWS KMS (AWS KMS charges apply).
- 
Customer managed CMK – The key is stored in your account and is created, owned, and managed by you. You have full control over the CMK (AWS KMS charges apply).
- 
DynamoDB encrypts data using 256-bit Advanced Encryption Standard (AES-256),
DynamoDB now has added support to enable you to switch encryption keys, between the AWS owned CMK and AWS managed CMK


## AWS Certificate Manager (ACM)

ACM  helps manage lifecycle of your public and private certificates



-
Certificates managed in ACM are intended to be used with SSL/TLS
-
TLS server side certificates
-
TLS client side certificates

-
ACM not currently for code signing or email encryption (sign and encrypt email (S/MIME certificates))

-
ACM use RSA keys with a 2048-bit modulus and SHA-256
-
ACM Private CA also issue/use elliptic curve (ECDSA)

-
Certificates issued through ACM are valid for 13 months.
-
Certificates issued through ACM Private CA any validity
-
ACM certificates only with specific AWS services
-
ACM Private CA with EC2 instances, containers, and own servers

-
ACM can manage renewal and deployment of SSL/TLS certificates for you.
begins the renewal process up to 60 days prior to the certificate’s expiration date.
The validity period is currently 13 months





- [CA] Certificate Authority
- [Root CA]
- [Intermediate CA]
- [CA heirarchy]
-[Trust store] Administrators construct trust stores to include only the CAs they trust, 
-[Issuing CA] issue end-entity certificates
-[end-entity certificates]
-[Certificate path validation]
-[Chain-up]  A certificate can “chain up” to a trusted root.
-[Certificate] must contain at least one domain name, may include wildcard domain name: *.example.com
-[Internationalized Domain Names (IDNs)] 
For domain names: ACM does not allow Unicode but allows ASCII-encoded.
UTF-8 encoded ASCII, including labels containing “xn—”, Punycode for domain names. ACM does not accept Unicode input (u-labels) for domain names.
-[Punycode] a representation of Unicode with the limited ASCII character subset used for Internet hostnames. 

- [Domain Validated (DV) public certificates]  for use with websites and applications that terminate SSL/TLS.
- [SSL/TLS Termination]

- [Organizational Validation (OV) certificates] ? not supported by ACM
- [Extended Validation (EV) certificates] ? not supported by ACM


ACM checks DNS Certificate Authority Authorization (CAA) records before issue

DNS validationvalidate your ownership of a domain by adding a CNAME record to your DNS configuration.

CNAME record allows ACM to renew certificates for as long as the CNAME record exists.

```
_TOKEN1.www.example.com         CNAME     _TOKEN2.acm-validations.aws - www.example.com
_TOKEN3.subdomain.example.com CNAME     _TOKEN4.acm-validations.aws -- subdomain.example.com,
_TOKEN5.example.com                 CNAME      _TOKEN6.acm-validations.aws   --  *.example.com.
```



Also Email validation

Public certificates for TLS/SSL

-
browsers trust public certificates automatically by default
-
public certificates are limited to identifying resources with public DNS names, such as www.example.com
- ACM manages the renewal and deployment of public certificates used with Amazon CloudFront, ELB and Amazon API Gateway.


Private certificates 

-
managed by private organizations
-
Private certificates identify resources within an organization, such as applications, services, devices, and users
-
not trusted by default,
an administrator must explicitly configure applications to trust private certificates.
- Delegate private certificate management to ACM
 - automatically renew and deploy private certificates with Amazon CloudFront, ELB and Amazon API Gateway. 
-
Private certificates can identify nearly anything in an organization, without disclosing the name publicly. Wiki.internal, IP address 192.168.1.1, fire-sensor-123, and user123

-
export private certificates from ACM - use with EC2 instances, containers, on-premises servers, and IoT devices.
 ACM Private CA automatically renews these certificates and sends an Amazon CloudWatch notification when the renewal is completed. client-side code can download renewed certificates and private keys and deploy them with your application. 
-
create own private keys, generate certificate signing request (CSR), issue private certificates from your ACM Private CA, and manage the keys and certificates yourself. 
You are responsible for renewing and deploying these private certificates.
-
Self-signed certificates are those which are issued without a CA - not really easy to secure
unlike Private certificates 




Imported certificates

- import third-party certificate with Amazon CloudFront, ELB or Amazon API Gateway.
- ACM does not manage the renewal process for imported certificates.
-  You are responsible for monitoring the expiration date of your imported certificates and for renewing them before they expire. 
Use the AWS Management Console to monitor the expiration dates



CA certificates


- 
A non-leaf certificate.
- 
ACM private CA can issue certificates to identify private certificate authorities
to create a private CA hierarchy, 
- 
most-trusted root CA at the top of the trust chain
-
permissive access and bulk certificate issuance for subordinate CAs lower in the chain.




- ELB
- 


### ACM Private Certificate Authority (CA)


## AWS Cognito


- User pools

- 


- Identity pools 

- IDP - Identity Provider
- 
Federated Identity Providers (Google, Amazon, Facebook) and SAML identity providers
- 
SAML Assertions map to User Pool attributes





