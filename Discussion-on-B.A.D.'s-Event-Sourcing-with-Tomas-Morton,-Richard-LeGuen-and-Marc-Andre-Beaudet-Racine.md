After writing [the analysis of Event Sourcing in B.A.D.](https://github.com/book-a-desk/book-a-desk-commands/wiki/Analysis-of-the-possible-persistence-solutions-for-Event-Sourcing-in-AWS), I've had a discussion with Tomas Morton, Richard LeGuen and Marc-Andre Beaudet-Racine about their experience of AWS and implementing Event Sourcing in AWS. Here are the conclusions that we have arrived to.

# Criticisms of the analysis

## Ordering of the components
[Reminder of the suggested architecture by Amazon](https://docs.aws.amazon.com/whitepapers/latest/modern-application-development-on-aws/event-sourcing.html)

I re-read Amazon's suggestions and I think I misunderstood what they were suggesting. In the end, the components need to be re-ordered for it to make more sense. In my propose solution, the SQS (or Kafka, or Kinesis) would act as a buffer in-between the API and the database. It is questionable as if this would provide any benefit. If we used it as a way to pass the event to other systems, there could potentially be issues where the event would not get saved to the DB, but would still be propagated, resulting in many inconsistencies.

The order should then become:
Backend -> DataStore -> Event Log -> potentially other services

## SQS

SQS might not be the best choice for an Event Log. You would need to create a new queue for every service that wants to listen in on events and then publish on multiple other queues. It would make the architecture quite a little bit more complex.

# Agreements

## DynamoDB
DynamoDB is a good choice as a database to store events in the EventSourcing model. A cool feature of DynamoDB is DynamoDB streams where every new event added can be put onto a stream and then fed back through the system using the EventLog. Alternatively, the backend can push the event on the EventLog when the event has been added in the Database.

# Re-architecture results

In my opinion, the final solution for the architecture for persistence should be quite simple:

Backend <-> DynamoDB

We currently do not have a use-case where we would publish the events through Kafka or another event log system. I think we should push the decisions of which EventLog to use or how to contact it (either using DynamoDB streams, AWS Lambda or contacting the EventLog directly) to when we find the use-case for it.

# Possible future developments

## Adding an EventLog
As mentioned in the re-architecture, we could use an EventLog to publish events to other services that might be interested in them. We could use DynamoDB streams and an AWS Lambda or sending the data to the service from the backend after writing data to DynamoDB.

## Changing the read model
Currently, the UI will contact the backend API to get the read model. We could however use this architecture:

UI -> API Gateway -> AWS Lambda -> DynamoDB

And not need the backend to be involved in reads, since no business logic is required.

# Concerns
## Coupling with Amazon services
By choosing DynamoDB (and then potentially Amazon Kinesis), we are tightly coupling our services with Amazon's. This coupling allows us to benefit from their managed services, but it would make it harder to change to another cloud provider in the future. The main goal of B.A.D. is learning, however so using AWS specific services improves our knowledge of AWS. A solution to this might be to use non-Amazon specific technologies (like EventStoreDB, or another NoSQL database like DocumentDB or MongoDB). Using these technologies can increase the complexity of managing our solution though, since we have to manage a lot more. The solutions can also be quite pricey. Here's a good comparison of the different NoSQL databases available with AWS:

[Comparison](https://medium.com/@caseygibson_42696/difference-between-aws-dynamodb-vs-aws-documentdb-vs-mongodb-9cb026a94767)

## AWS Lambda's .NET support
.NET is definitely Microsoft's and Azure's thing. There is support for .NET in Lambda's, but there can be some issues when running them. One problem that has been encountered is that it takes multiple seconds for a Lambda to run at first run-time. If we were to use AWS Lambda's, it might best to use other, better supported languages like Javascript or Python.

## AWS Lambda's testability
Lambda's, even when they run on Docker, can have issues when running locally compared to running on AWS. This can make developing and testing the Lambda harder (especially in e-2-e tests)

## Event Sourcing might be overkill
B.A.D. is such a small application. Using Event Sourcing might be quite overkill and eventually run into increased monetary and maintenance costs. However, since B.A.D. is first and foremost a way for us to learn, these costs can be excused