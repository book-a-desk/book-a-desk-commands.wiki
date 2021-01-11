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

This queue seems like a good choice since it's pretty simple to setup and quite cheap to use. We would most likely use the FIFO queue since ordering our events and guaranteeing that no duplicate messages are processed is quite important.

### Amazon MQ
[Amazon MQ](https://aws.amazon.com/amazon-mq)

Amazon MQ is a service that manages ActiveMQ and RabbitMq systems, hosting the message queues on EC2 instances. These systems are recommended when you already rely on an existing message queue system and the pricing is hourly. We should avoid Amazon MQ since we do not have an existing message queue system.


### Amazon MSK
[Amazon MSK](https://aws.amazon.com/msk/)

Amazon MSK is a managed Apache Kafka service, allowing us to deploy Kafka clusters and have Amazon manage them. The pricing is hourly plus any fees related to data storage or data transfer. Kafka seems to be better for processing streams of data. Using Amazon's suggested model, all we would need is a way to pass a message to an AWS Lambda, so it is probably overkill and too expensive for our needs.

### Overall choice

If we were to follow Amazon's suggested model, the message queue we should use is Amazon SQS. It is cheap, easy to use and would make it quite easy to scale up if we ever processed more than 300 messages/second.

## Amazon data stores

A suggestion I have heard when it comes to saving data for event sourcing is to have 2 tables per aggregate. 1 table contains the event stream and the other contains an up to date model of the data, acting as a cache for the events.

### Dynamo DB
[Dynamo DB](https://aws.amazon.com/dynamodb/)

Dynamo DB is a managed NoSQL database. Being a NoSQL database, it means we can store any events in the same table, even if they have different columns, without having to have embedded data in a column. With NoSQL comes the issue that cross-table queries can become quite expensive. If we plan on having a lot of cross-table queries, this could cause performance issues. DynamoDB can also scale automatically according to usage. DynamoDB also has both an on-demand pricing model or a provisioned pricing model. Using the on-demand pricing model, we are only charged per use, while the provisioned pricing model is cheaper is we eventually arrive at a consistent usage in production, we also get 25GB of free storage per month.

### Amazon Aurora
[Amazon Aurora](https://aws.amazon.com/rds/aurora)

Amazon Aurora is Amazon's SQL database solution. The reverse issues and strengths of NoSQL show up here. It would be quite good for cross-table queries, but we would have to store events in their own column as embedded data. This solution does not scale automatically, we would need to pay for a bigger instance if performance ever becomes an issue. With low-usage (especially during our development phase), this solution would cost more than DynamoDB, but the difference is measured in less than 1$ per month.

### Amazon S3
[Amazon S3](https://aws.amazon.com/s3)

Note: I mostly followed this [article](https://serverless.pub/s3-or-dynamodb/) when comparing DynamoDB and S3.

Amazon S3 is a solution to store documents and other unstructured data. It is better suited for processing individual items at a time and dealing with quite large items. It looks unsuited to reading a whole aggregate to build a read model.

### Overall choice

I think DynamoDB seems to be the better overall choice. It's storing of unstructured data would allow us to neatly store events compared to a SQL database, where we would need to serialize specific events in the SQL table. For early development, it will reduce costs since it is cheaper at a low usage. I also do not see many necessary cross-table queries for our application. If necessary, we could also use a mix of data storage solutions for areas where event sourcing makes less sense.

## Results of Amazon's suggestions
If we decide to follow Amazon's suggestions when it comes to Event Sourcing we would use the following technologies:
- Amazon SQS
- Amazon Lambda
- Amazon DynamoDB

A request that comes in to our backend would then follow this path
1. Request received by backend. Event forwarded to Amazon SQS
2. Amazon Lambda processes the event in the SQS and sends the data to DynamoDB. Optionally, it could use a DynamoDB transaction to also modify an up-to-date model, or use another kind of storage (such as an in-memory storage solution) to update the models
3. DynamoDB saves the data in a table
4. Reading can be done backend -> DynamoDB, through a Lambda or through an in-memory cache.

### Pros
* If we follow this solution, it could make potential future developments easy to add since our backend and storage become decoupled.
  Following this suggestion, here are some additions we could potentially make:
  * We could use Amazon Elasticache or other in-memory storage solutions to maintain an up-to-date read model of the events.
  * Adding another service that could react to new events being processed
  * Changing or adding databases becomes quite easy in terms of infrastructure, we just need to change/add the Lambda that processes the event.
* This solution becomes quite scalable since adding queues, spinning up new lambdas and scaling the database are all quite easy to do.

### Cons
* This solution is relatively complex and some part of me keeps thinking it might be overkill to start off. We are adding more potential points of failures with each component we add.
* If we kept it simpler (ie, only using the backend and DynamoDB), we can continue development quicker since we have fewer technologies to learn. Of course, a simpler approach also means that switching to a more complex model is more complicated since the backend and database become coupled.

# Other non-Amazon solutions

## EventStoreDB
EventStoreDB is an open-source database built from the ground up to deal with event storage. An advantage of this database is that writes are guaranteed since all data is known to be immutable. There are a few more nifty features (such as projections, which can find temporal correlations in events), but I'm not sure they are needed for our application. It supports many features to make the database quite reliable. 

To me it feels like a great solution if we're only looking at databases, but the major drawback of using EventStoreDB is that we will have to manage EventStoreDB ourselves. It's possible to deploy it (and possibly multiple clusters) using tools available in AWS like Docker and Kubernetes, but it would add considerably to the learning curve of deploying and using the system.

# Conclusion

I think the major decision we have to take is what kind of complexity we are willing to deal with to deploy our system. On 1 end of the complexity scale, we have the simplest deployment model of backend -> database and on the other, we have quite a complex model of backend -> SQS -> Lambda -> EventStoreDB through Kubernetes and other deployments.

My own personal opinion would be to use Backend -> SQS -> Lambda -> DynamoDB since it gives us a lot of flexiblity for the future development and reduces costs by using on-demand solutions. If we end up wanting a SQL database or if we want to try out EventStoreDB, it would make it quite easy to switch. Any further development would also be quite easy since we do not have heavy coupling in-between our components.