This is an analysis of the different models available for Event Sourcing in AWS. In this document, we are going to analyze the different methods of implementing Event Sourcing in AWS to find the ones that might be the most suitable for book-a-desk. We want a solution that is easy to implement and that has low operating costs.

We are first going to look at Amazon's recommendations for using Event Sourcing in AWS before looking at other possible implementations.

# Amazon's suggestions

Here's a link to Amazon's suggestions for implementing Event Sourcing in AWS:
[Amazon's suggestions](https://docs.aws.amazon.com/whitepapers/latest/modern-application-development-on-aws/event-sourcing.html)

The typical pattern they recommend is to use some kind of message queue. Using a AWS Lambda that subscribes to the message queue, the event is then  saved to the data store. This would enable any component to react to events as they arrive and it removes any burden of writing data in the backend.

## Amazon's suggested message queues

### Amazon Kinesis
[Amazon Kinesis](https://aws.amazon.com/kinesis/)

Amazon Kinesis is a service that is built for ingesting large amounts of different kinds of data (video, analytics, data streams) and reacting to the influx of data. Pricing for this service is charged on an hourly basis using shards that can ingest 1000 records/sec or 1MB/sec. It is most likely overkill for our use-case and not useful for what we want to attempt. I do not think Amazon Kinesis is a good message queue for our needs.

### Amazon Simple Queue Service
[Amazon Simple Queue Service](https://aws.amazon.com/sqs/)

Amazon Simple Queue Service is a simple message queue. It can send, store and receive messages at any volume in-between software components. They have 2 types of queues, a maximum throughput queue and a FIFO queue. With the maximum throughput queue, ordering is not respected and messages could be potentially be delivered more than once. In the FIFO queue, messages are guaranteed to stay ordered and be processed only once, but the throughput is much lower (around 300 operations per second). The pricing for this service is quite generous, we get 1 million request/month for free and any additional million requests are charged at 0.50$ per million requests.

This queue seems like a good choice since it's pretty simple to setup and quite cheap to use.

### Amazon MQ
[Amazon MQ](https://aws.amazon.com/amazon-mq)