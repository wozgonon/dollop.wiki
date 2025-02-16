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

