AWS provides CodeCommit for Git Repos while CodeBuild, CodeDeploy and CodePipeline provide CI/CD.
If one has github, gitlab, bitbucket, jenkins etc then there is little value.

OpsWorks provides Chef and Puppet.
Cloudformation, CDK and SDK all allow one to build cloud infrastructure using code.


### Performance

Contrary to the famous directive that premature optimization is the root of all evil,
I find for CI/CD one should start with optimization because they get slow very quickly indeed.

The slower the pipeline the slower the whole development process.  One can spend most of ones working day just waiting.

- One pipeline I had was 45 minutes long but had singleton resources and so only one dev could run it at a time.
- The worst was a 12 hour pipeline to build an AMI which meant each simple round of debugging and testing could take weeks.

I tend to put as much of the pipeline as possible into a Dockerfile, especially installation of packages.  This way I can test on my laptop, no time is wasted installing packages and the pipeline won't break because it a package manager or other server is not available.

### Infrastructure as code

Rather than physically configuring servers and networks one can write a program
to put together virtual servers, networks and other resources.  Such a program is referred to as Infrastructure as code (IaC).

This is often in the form of a JSON/YAML file as used by terraform, AWS CloudFormation or Azure ARM Templates/bicep.  Such files can be inflexible because they are not full programming languages.  AWS CDK provides IaC with Python.  Indeed, a script that creates infrastructure using the AWS CLI or a program that does it with the SDK is also IaC.

- server configuration as code
- How servers  configured, managed, deployed
- Supports blue/green deployments


### Boto

Boto (boto3) AWS SDK for Python
Waiter - for short wait while launching instances or creating other AWS resources
The CDK sits on top of Boto.



## Git Repo and CI/CD

AWS provides CodeCommit for Git Repos while CodeBuild, CodeDeploy and CodePipeline provide CI/CD.
If one has github, gitlab, bitbucket, jenkins etc then there is little value.

## OpsWorks

-  Chef
-  Puppet

OpsWork Stack configure life cycle event - on all instances whenever a any single instance goes on or off line.

## Cloudformation

-  Templates: JSON/YAML
-  Stack
-  Stack Policy (JSON) - prevents unintentional update/delete
-  DeletionPolicy - can specify Retain for some resources
-  To update stacks: 

- direct update
- create and execute change stes
- Allow in place upgrade of applications without replacing instances
- A stack instance refers to a stack in a specific account and region
- Customize application using JSON/YAML



```
aws cloudformation create-stack --stack-name myteststack \
   --template-body file://sampletemplate.json \
   --parameters ParameterKey=KeyPairName,ParameterValue=TestKey ParameterKey=SubnetIDs,ParameterValue=SubnetID1\\,SubnetID2
```

### CloudFormation Template

```
{
  "AWSTemplateFormatVersion" : "version date",

  "Description" : "JSON string",

  "Metadata" : {
    template metadata
  },

  "Parameters" : {
    -- refer to parameters from the Resources and Outputs sections

    set of parameters
  },

  "Mappings" : {
    -- conditional parameters?
    -- Use Fn::FindInMap intrinsic function in the Resources and Outputs sections.

    set of mappings
  },

  "Conditions" : {
    set of conditions
  },

  "Transform" : {
  -- for serverless/lambda
   -- AWS SAM syntax to declare resources
   -- also AWS::Include transforms

    set of transforms
  },

  "Resources" : {
    -- only required section
    set of resources
  },

  "Outputs" : {
    -- values that are returned whenever you view your stack's properties
     --- aws cloudformation describe-stacks

    set of outputs
  }
}
```

```
aws cloudformation validate-template --template-body file://sampletemplate.json
```



### Stacks


A list of any of the stacks you have created or have deleted up to 90 days ago.
list-stacks returns summary information about any of the running or deleted stacks (up to 90 days), including the name, stack identifier, template, and status.
filter results by stack status, CREATE\_COMPLETE and DELETE\_COMPLETE. 

```

aws cloudformation list-stacks --stack-status-filter CREATE_COMPLETE

aws cloudformation describe-stacks --stack-name myteststack
```


### Change set

```
aws cloudformation create-change-set \
    --stack-name my-application \
    --change-set-name my-change-set \
    --template-body file://template.yaml \
    --capabilities CAPABILITY_IAM


aws cloudformation update-stack-set \
    --stack-set-name my-stack-set \
    --use-previous-template \
    --tags Key=Owner,Value=IT


aws cloudformation execute-change-set \
    --change-set-name my-change-set \
    --stack-name my-stack
```


### Package

Packages the local artifacts (local paths) that your AWS CloudFormation template references. 
uploads local artifacts to an S3 bucket:  source code for an AWS Lambda function or a Swagger file for an AWS API Gateway REST API
Returns a copy of template, replacing references to local artifacts with the S3 location where the command uploaded the artifacts

```
aws cloudformation package --template-file /path_to_template/template.json --s3-bucket bucket-name --output-template-file packaged-template.js
```


## AWS Serverless Application Model (AWS SAM)


```
\$ sam init   \#Step 1 - Download a sample application


\$ #Step 2 - Build your application
\$ cd sam-app
\$ sam build

\#Step 3 - Deploy your application
\$ sam deploy --guided


sam local start-api
curl http://127.0.0.1:3000/hello

One off invocation:
sam local invoke "HelloWorldFunction" -e events/event.json

...

aws cloudformation delete-stack --stack-name aws-sam-getting-started --region region
```


If your application created a HTTP endpoint, the Outputs generated by sam deploy also show you the endpoint URL for your test application. You can use curl to send a request to your application using that endpoint URL. For example:

```
curl https://<restapiid>.execute-api.us-east-1.amazonaws.com/Prod/hello/
```