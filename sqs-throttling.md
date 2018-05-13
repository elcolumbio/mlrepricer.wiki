Good news, there is nearly no limit:

### Message throughput
Standard queues support a nearly unlimited number of transactions per second (TPS) per action.

By default, FIFO queues support up to 3,000 messages per second with batching. To request a limit increase, file a support request.

FIFO queues support up to 300 messages per second (300 send, receive, or delete operations per second) without batching.

See [aws sqs docs](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-limits.html#limits-messages)
