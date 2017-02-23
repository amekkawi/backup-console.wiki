## Receive

* Ingress of backup notifications
* Verify clientId and clientKey
   * _AWS Lambda-style:_ SES rule that invokes Lambda func, which uses "DB" component
   * _AWS EC2-style:_ TODO
* Store notification content in "Storage" component
   * _AWS Lambda-style:_ SES rule that stores in S3 and publish to "receiving" SNS topic
   * _AWS EC2-style:_ TODO
* Pass to "Queue" component for processing
   * _AWS Lambda-style:_ "receiving" SNS topic has subscription to SQS queue
   * _AWS EC2-style:_ TODO

## Email

* Facilitates clients sending e-mail
   * _AWS:_ SMTP via SNS using IAM access keys
* Receives backup notifications and forwards to "Receive" component
   * _AWS:_ SNS rule

## Storage

* Stores original backup notifications
   * _AWS:_ S3

## Queue

## Process

## DB

## Web
