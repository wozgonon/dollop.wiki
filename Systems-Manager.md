Group and view operational data for groups of resources and automate operational tasks.
Incremental roll out of changes.

## AWS Systems Manager Run Command


Run remotely and securely on managed instances (Amazon EC2 instance or on-premises machine in a hybrid environment)


-
Configure IAM roles.

For EC2 Instances: create an IAM instance profile and attach it to machines.

For on-premises servers and VMs, create an IAM service role for a hybrid environment.

-
Allowing HTTPS (port 443) outbound traffic to the Systems Manager endpoints.
-
Install a TLS certificate.
-
Register on-premises servers and VMswith Systems Manager (managed instance activation process)
-
Install SSM Agent on each managed instance.


Use aws:runPowerShellScript plugin or the AWS-RunPowerShellScript command document, with PowerShell Core,  to run PowerShell scripts on Linux instances.

```
aws ssm list-documents  \#  lists all of the documents available for your account based on IAM permissions

aws ssm list-document-versions --name "document name" \# List doc versions

# Run a command that uses an SSM document version.

aws ssm send-command --document-name "AWS-RunShellScript" --parameters commands="echo Hello",executionTimeout=3600 --instance-ids instance-ID --endpoint-url "https://us-east-2.amazonaws.com" --region "us-east-2" --document-version "\$DEFAULT, \$LATEST, or a version number"

# Send command to targets using tags
aws ssm send-command --document-name name --targets Key=tag:tag_name,Values=tag_value [...]

# Send command to targets using resource group
aws ssm send-command --document-name --targets Key=resource-groups:name,Values=resource-group-name [...]

# Send command to targets using instance ids
aws ssm send-command --document-name name --targets Key=instanceids,Values=ID1,ID2,ID3 [...]

aws ssm cancel-command --command-id "command  ID" --instance-ids "instance ID"

# Control how many servers run the command at the same time by using the max-concurrency parameter 
aws ssm send-command --document-name name --max-concurrency 10 --targets Key=tag:Environment,Values=Development [...]
aws ssm send-command --document-name name --max-concurrency 10% --targets Key=tag:Department,Values=Finance,Marketing Key=tag:ServerRole,Values=WebServer,Database [...]

#  control the execution to many of instances by setting an error limit using max-errors parameters (Stop after __ errors field)
aws ssm send-command --document-name name --max-errors 10 --targets Key=tag:Database,Values=Development [...]
aws ssm send-command --document-name name --max-errors 10% --targets Key=tag:Environment,Values=Development [...]
```



## AWS SM State Manage
## AWS SM Patch Manager

Baseline

 patch baseline defines which patches are approved for installation on your instances

can specify approved or rejected patches one by one. 

create auto-approval rules to specify that certain types of updates (for example, critical updates) should be automatically approved

rejected list overrides both the rules and the approve list.

a patch is installed on an instance only if it applies to the software on the instance, even if the patch has otherwise been approved for the instance.

Patch Complaince Dashboard

EC2 Maintenance windows

auto approval window - Auto Approval Delay: Time to wait (Days) before automatic approval)



predefined patch baselines for each of the operating systems supported by Patch Manager (you can't customize them)

AWS-AmazonLinuxDefaultPatchBaseline - Amazon Linux
AWS-DefaultPatchBaseline	 - Windows Server
etc.

custom patch baselines control over which patches are approved or rejected for your environment.




## AWS SM Distributor

Package management

## AWS SM Session Manager

Login shell

Replaces Bastion hosts.

## AWS SM Parameter Store
## AWS SM AppConfig
## AWS SM Inventory

Runs a lightweight agent on EC2 Instances or on-premises instances.

## AWS SM Config Compliance

Scan for:
 patch compilance
config inconsistencies

## AWS SM Explorer

Customizable dashboard

Displays OpsData

## AWS SM OpsCenter

OpsItem

