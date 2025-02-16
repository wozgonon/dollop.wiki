
## Cloud Watch Events

Near real-time stream of system events.

Events  - AWS resources can generate events when their state changes also can have scheduled automated actions.
Rules  - matches incoming events and routes them to targets for processing. A single rule can route to multiple targets, all of which are processed in parallel. Rules are not processed in a particular order. 
Targets - processes events. EC2 instances, Lambda functions, Kinesis streams, ECS tasks, Step Functions state machines, SNS topics, SQS queues, and built-in targets. A target receives events in JSON format.

### Events delivered via CloudTrail}

Use CloudWatch Events with services that do not emit events, by watching for events delivered via CloudTrail. 


- AWS CloudTrail trail for S3 data events



## AWS Simple Notification Service (SNS)


- Publish Subscribe
- send time-critical messages 
- message


Does not encrypt data at rest

```
aws sns create-topic     --name my-topic

aws sns add-permission -\
    -topic-arn arn:aws:sns:us-west-2:123456789012:MyTopic \
    --label Publish-Permission \
    --aws-account-id 987654321098 \
    --action-name Publish

aws sns list-topics

aws sns publish \
    --topic-arn "arn:aws:sns:us-west-2:123456789012:my-topic" \
    --message file://message.txt

aws sns subscribe \
    --topic-arn arn:aws:sns:us-west-2:123456789012:my-topic \
    --protocol email \
    --notification-endpoint my-email@example.com


aws sns confirm-subscription \
    --topic-arn arn:aws:sns:us-west-2:123456789012:my-topic \
    --token 2336412f37fb687f5d51e6e241d7700ae02f7124d8268910b858cb4db727ceeb2474bb937929d3bdd7ce5d0cce19325d036bc858d3c217426bcafa9c501a2cace93b83f1dd3797627467553dc438a8c974119496fc3eff026eaa5d14472ded6f9a5c43aec62d83ef5f49109da7176391

aws sns list-subscriptions

aws sns list-subscriptions-by-topic     --topic-arn "arn:aws:sns:us-west-2:123456789012:my-topic"


\# opted out of receiving SMS messages from the current AWS account.
aws sns check-if-phone-number-is-opted-out     --phone-number 555-555-0100

```


## AWS Simple Queuing Service (SQS)}

Limits

- KMS The AWS KMS per-account limit (100 TPS by default).
- KMS  transactions per second (TPS) 
- KMS Data key reuse period: 1 minute to 24 hours.  default 300 seconds?
- MaximumMessageSize: 1,024 bytes (1 KB), and 262,144 bytes (256 KB).  SetQueueAttributes. SQS Extended Client Library for Java allows bigger message sizes by referencing S3 object up to 2GB.
- unlimited number queues and messages in a queue
- 120,000 max in-flight messages for standard queues, 20,000 for FIFO queues.
- Queue names: alpha,hypthen, underscore, up to 80 characters - unique within account and region.
-




- Queue metadata (queue name and attributes)
- Message metadata (message ID, timestamp, and attributes)
- Per-queue metrics


Message retention period: 1 minute to 14 days, default is 4 days.
SQS queues with SSE : $300 seconds \times 100 TPS / 1 IAM user = 30,000 queues$


- Pay per use
- Point to point queue, guaranteed delivery, messages persisteded across multiple AZs.
- Security 

- HTTPS and TLS
- Enable SSE on new or existing queue with CMK (aws-managed or custom), configure KMS key policies to allow SSE.  Encrypts just body
- SQS Access Policy (Resource based policies) 
- For access on account basis, just add AddPermission(queue, Principal, actions) action for SendMessage and ReceiveMessage which generates a policy


- Standard queue - order not guaranteed, at least once delivery (duplicates possible, so applications must be idempotent)
- Polling, short or long polling (with timeout, best 1..20 seconds)
- FIFO queue - order guaranteed, exactly once processing (no duplicates), consumer must process and delete messages.

- Message groups, all in group are delivered in order (set group ID)

- Temporary queue client creates a Virtual Queue for Response messages (requet-response pattern), no cost since not a real queue no need to persist.

- One can assign a priority to a message
- Poison pills messages - received but not processed, to signal a consumer to end its work so it is no longer waiting for new inputslike 
closing a socket.
- API

- SendMessageBatch/DeleteMessageBatch - reduces costs
- AmazonSQSBufferedAsyncClient
- Supports JMS 1.1
- PurgeQueue





- Visibility Timeout - period (after one consumer has started processing the message) during message is hidden from other consumers.
- Must delete a message else it can be received multiple times.
- Delete a deleted message returns success, idempotent
- Delay queues and Message Timers: can set a DelaySeconds attributes on queue or on individual messages in Standard Queues (not FIFO)  (0 seconds to 15 minutes, default 0).   Retroactive for FIFO queues but not for Standard queues.   Might be useful for a system with Eventual Consistency semantics.

- Up to 10 meta data attributes: name, type (string, binary, number), value

- Sent timestamp

- SendMessage, ReceiveMessage, and DeleteMessage API requests 10- low 100 ms
- 3,000 messages per second with batching, or up to 300 messages per second without batching
- Anonymous sender - IP Address provided

- Cloudwatch metrics :ApproximateNumberOfMessagesDelayed,
ApproximateNumberOfMessagesVisible ,
ApproximateNumberOfMessagesNotVisible 



- SSE encrypts data at rest 




```
aws sqs create-queue --queue-name MyQueue --attributes file://create-queue.json

Input file (create-queue.json):

{
  "RedrivePolicy": "{\"deadLetterTargetArn\":\"arn:aws:sqs:us-east-1:80398EXAMPLE:MyDeadLetterQueue\",\"maxReceiveCount\":\"1000\"}",
  "MessageRetentionPeriod": "259200"
}


aws sqs purge-queue --queue-url https://sqs.us-east-1.amazonaws.com/80398EXAMPLE/MyNewQueue

aws sqs add-permission --queue-url https://sqs.us-east-1.amazonaws.com/80398EXAMPLE/MyQueue --label SendMessagesFromMyQueue --aws-account-ids 12345EXAMPLE --actions SendMessage

aws sqs list-dead-letter-source-queues --queue-url https://sqs.us-east-1.amazonaws.com/80398EXAMPLE/MyDeadLetterQueue


aws sqs send-message --queue-url https://sqs.us-east-1.amazonaws.com/80398EXAMPLE/MyQueue --message-body "Information about the largest city in Any Region." --delay-seconds 10 --message-attributes file://send-message.json

# Delivers up to ten messages to the specified queue.
aws sqs send-message-batch --queue-url https://sqs.us-east-1.amazonaws.com/80398EXAMPLE/MyQueue --entries file://send-message-batch.json

aws sqs receive-message --queue-url https://sqs.us-east-1.amazonaws.com/80398EXAMPLE/MyQueue --attribute-names All --message-attribute-names All --max-number-of-messages 10




```


### Dead letter queue

Sent to Dead letter queue - after a set number of failed processing attempts

If a message spends 1 day in the original queue before being moved to a dead-letter queue, and the retention period of the dead-letter queue is set to 4 days, the message is deleted from the dead-letter queue after 3 days. 

Always set the retention period of a dead-letter queue to be longer than the retention period of the original queue.


## Guaranteed delivery


- Use SNS for publish to multiple SQS queues
- Each SQS queue subscribes to an SNS topiuc


## Amazon MQ


- Apache ActiveMQ
- JMS, NMS, AMQP, STOMP, MQTT, and WebSocket
- Over AWS EFS
- 99.9\% for active/standby message brokers.


## Amazon Kinesis Streams

Kinesis Firehouse


- Real time process of streaming big data
- Read and replay messges to multiple Amazon Kinesis Applications
- Amazon Kinesis Client Library (KCL) - all records in a partition to the same record processor
- 99.9\% for active/standby message brokers.



Kinesis Data Streams Producers

puts data records into Amazon Kinesis data streams. For example, a web server sending log data to a Kinesis data stream is a producer. 

A consumer processes the data records from a stream

Data Retention Period 24h-168h




## Workflow and batch processing}


## AWS Simple workflow service (SWF)}

Use Step functions.
