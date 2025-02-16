
Supports blue/green deployments


-  Templates: JSON/YAML
-  Stack
-  Stack Policy (JSON) - prevents unintentional update/delete
-  DeletionPolicy - can specify Retain for some resources
-  To update stacks: 

- direct update
- create and execute change stes

- Allow in place upgrade of applications without replacing instances

-
 A stack instance refers to a stack in a specific account and region

-Customize application using JSON/YAML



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


### Change set}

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
