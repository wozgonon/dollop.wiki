
## AWS IAM ‐ Identity and Access Management

A Global service, the same AWS accounts, users, groups and roles can be used in all regions



### Policies


- Identity based policies
- Resource based policies
- Permission boundaries - restricts (does not add) permissions
- SCP - for organizations - restricts (does not add) permissions
- ACL - obsolete - for cross account permissions
- Session policy - restricts (does not add) permissions


Requires explicit Allow statements: a policy with no Allows does not allow anything.


AWS provides the following predefined keys for all AWS services that support IAM for access control:
 AWS: current time and AWS: secure transport.
IAM policy condition key to check whether the request was sent using SSL: AWS: secure transport


```
    {
      "Sid": "ConsoleAccess",
      "Action": [
        "s3:GetBucketLocation",
        "s3:ListAllMyBuckets"
      ],
      "Effect": "Allow",
      "Resource": "arn:aws:s3:::*",
      "Condition": {
        "Bool": {
          "aws:SecureTransport": "true"
        }
      }
    },
```


### Roles


### Users

### Permissions

## Key pairs

Key Pairs – Global or Regional
Amazon EC2 created key pairs are specific to the region
RSA key pair can be created and uploaded that can be used in all regions




## AWS Simple Token Service (STS)

use SAML Identity Providers in order to integrate IAM between AWS and on premise LDAP or federated SSO implementation.

 For example, you want to provide a way for users to copy data from their computers to a backup folder, 
in your organization. 
You build an application that users can run on their computers. 

On the back end, the application reads and writes objects in an S3 bucket but the users don't have direct access to AWS. 

application communicate with an identity provider (IdP) to authenticate the user. 

The IdP gets the user information from your LDAP which is the organization's identity store and then generates a SAML assertion that includes authentication and authorization information about that user. 

The application then uses that assertion to make a call to the AssumeRoleWithSAML API to get temporary security credentials. 

The app can then use those credentials to access a folder in the S3 bucket that's specific to the user.


- IDP - Identity Provider
- Federated Identity Providers (Google, Amazon, Facebook) and SAML identity providers
- SAML Assertions map to User Pool attributes


