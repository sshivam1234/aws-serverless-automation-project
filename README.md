# AWS Automation, Serverless and Event-Driven Application

A hands-on AWS project demonstrating serverless computing, event-driven architecture, automated CSV processing, cloud automation, monitoring, and security.

---

## Table of Contents

- [Project Overview](#project-overview)
- [Architecture](#architecture)
- [AWS Services Used](#aws-services-used)
- [Prerequisites](#prerequisites)
- [Project Implementation Steps](#project-implementation-steps)
- [Setup Instructions](#setup-instructions)
- [Lambda Function Workflow](#lambda-function-workflow)
- [API Gateway Testing](#api-gateway-testing)
- [Testing and Validation](#testing-and-validation)
- [Project Screenshots](#project-screenshots)
- [Troubleshooting Scenarios](#troubleshooting-scenarios)
- [Skills Demonstrated](#skills-demonstrated)
- [Important Notes](#important-notes)
- [Author](#author)

---

## Project Overview

This project demonstrates an AWS-based automation and serverless application that processes customer CSV files using AWS services.

When a CSV file is uploaded to Amazon S3, an AWS Lambda function automatically reads and processes the file. The processing information is stored in DynamoDB, email notifications are sent using SNS, and processing messages are sent to SQS.

The project also integrates API Gateway, EventBridge Scheduler, Systems Manager, CloudWatch, and Secrets Manager.

## Architecture

### Main Workflow

```text
                 CSV File Upload
                        |
                        v
                  Amazon S3
                        |
                  S3 Event Trigger
                        |
                        v
                   AWS Lambda
                  (CSV Processing)
                        |
          +-------------+-------------+
          |             |             |
          v             v             v
      DynamoDB         SNS           SQS
    (Store Data)  (Email Alert)  (Message Queue)


          API Gateway
               |
               v
          AWS Lambda
        (API Processing)


       EventBridge Scheduler
               |
               v
              EC2
         (Start / Stop)


    Systems Manager ---> EC2
    CloudWatch -------> Lambda Monitoring
    Secrets Manager --> Credential Storage
```

## AWS Services Used

| AWS Service | Purpose |
|---|---|
| Amazon S3 | Stores uploaded customer CSV files |
| AWS Lambda | Processes CSV files using Python |
| Amazon DynamoDB | Stores file processing information |
| Amazon SNS | Sends email notifications |
| Amazon SQS | Queues processing messages |
| Amazon API Gateway | Provides REST API access |
| Amazon EC2 | Instance used for automation and maintenance |
| Amazon EventBridge Scheduler | Automates EC2 start and stop |
| AWS Systems Manager | Secure EC2 access and maintenance |
| Amazon CloudWatch | Monitors Lambda executions and errors |
| AWS Secrets Manager | Stores sensitive credentials |

## Prerequisites

Before starting this project, you should have:

- An AWS account.
- Basic knowledge of AWS services.
- Basic knowledge of Python.
- Understanding of IAM roles and permissions.
- Knowledge of Amazon S3 and AWS Lambda.
- Basic understanding of REST APIs.
- A GitHub account.

**AWS Region:** Asia Pacific (Mumbai) – `ap-south-1`

## Project Implementation Steps

1. Created an S3 bucket for customer file uploads.
2. Configured S3 event notifications for CSV files.
3. Created a Lambda function using Python.
4. Implemented CSV file processing using Boto3 and Python CSV modules.
5. Stored processing information in DynamoDB.
6. Configured SNS email notifications.
7. Created an SQS queue for processing messages.
8. Created a REST API using API Gateway and Lambda.
9. Verified application records in DynamoDB.
10. Configured EventBridge Scheduler for EC2 start and stop operations.
11. Configured Systems Manager for EC2 management and maintenance.
12. Created CloudWatch alarms to monitor Lambda errors.
13. Stored application credentials using Secrets Manager.

## Setup Instructions

### Step 1: Create an S3 Bucket

- Open Amazon S3 in AWS Console.
- Create a bucket for customer file uploads.
- Keep Block Public Access enabled.
- Upload a sample CSV file.

### Step 2: Configure AWS Lambda

- Open AWS Lambda.
- Create a Python Lambda function.
- Configure the required execution role and permissions.
- Add the code for CSV file processing.

### Step 3: Configure S3 Event Notification

- Open the S3 bucket properties.
- Create an event notification.
- Select object creation events.
- Add `.csv` as the suffix filter.
- Connect the notification to the Lambda function.

### Step 4: Configure DynamoDB, SNS and SQS

- Create a DynamoDB table named `CustomerFileProcessing`.
- Create an SNS topic and confirm the email subscription.
- Create an SQS standard queue.
- Configure Lambda permissions to access these services.

### Step 5: Configure API Gateway

- Create a REST API.
- Create a `/customers` resource.
- Configure a POST method.
- Integrate the method with the Lambda function.
- Deploy the API to the `dev` stage.

### Step 6: Configure EC2 Automation

- Launch an EC2 instance.
- Create EventBridge Scheduler schedules for starting and stopping the instance.
- Configure the required IAM execution roles.

### Step 7: Configure Systems Manager

- Attach the required Systems Manager IAM role to EC2.
- Verify that the instance appears as a managed node.
- Use Run Command for maintenance operations.

### Step 8: Configure Monitoring and Security

- Create a CloudWatch alarm for Lambda errors.
- Create a secret in AWS Secrets Manager.
- Verify that the secret can be retrieved securely.

## Lambda Function Workflow

The Lambda function performs the following operations:

- Detects S3 and API Gateway events.
- Extracts the S3 bucket name and CSV file name.
- Reads CSV files from Amazon S3.
- Parses CSV records using Python.
- Counts the total number of records.
- Stores processing metadata in DynamoDB.
- Sends email notifications through SNS.
- Sends processing messages to SQS.
- Returns a JSON response.

## API Gateway Testing

### API Endpoint

```http
POST https://skh6l4va40.execute-api.ap-south-1.amazonaws.com/dev/customers
```

### Sample Request

```json
{
  "file_name": "customers1367.csv",
  "bucket_name": "automation-project-customer-uploads"
}
```

### Sample Response

```json
{
  "message": "CSV file processed successfully",
  "total_records": 3
}
```

## Testing and Validation

The following activities were verified during implementation:

- CSV file uploaded to S3.
- Automatic Lambda invocation.
- CSV records processed successfully.
- Processing metadata stored in DynamoDB.
- SNS email notification received.
- SQS messages successfully sent and retrieved.
- API Gateway POST request returned HTTP 200.
- EventBridge EC2 stop schedule tested.
- EC2 registered as a Systems Manager managed node.
- Secrets Manager secret created and retrieved.

## Project Screenshots

Add actual AWS project screenshots in this section.

### Suggested Screenshots

1. S3 Bucket and Uploaded CSV File
2. Lambda Function and Execution Result
3. S3 Event Notification Configuration
4. DynamoDB Table and Processed Records
5. SNS Email Notification
6. SQS Queue and Messages
7. API Gateway POST Request and Response
8. EventBridge Scheduler Configuration
9. EC2 Instance Management
10. Systems Manager Managed Node
11. CloudWatch Alarm
12. Secrets Manager Configuration

### Screenshots Folder Structure

```text
### Actual Project Screenshots

#### 1. S3 Bucket
![S3 Bucket](screenshots/s3-bucket.png)

#### 2. Lambda Function
![Lambda Function](screenshots/lambda-function.png)

#### 3. S3 Event Notification
![S3 Event Notification](screenshots/s3-event-notification.png)

#### 4. DynamoDB Records
![DynamoDB Records](screenshots/dynamodb-records.png)

#### 5. SNS Notification
![SNS Notification](screenshots/sns-notification.png)

#### 6. SQS Queue
![SQS Queue](screenshots/sqs-queue.png)

#### 7. API Gateway
![API Gateway](screenshots/api-gateway.png)

#### 8. EventBridge Scheduler
![EventBridge Scheduler](screenshots/eventbridge.png)

#### 9. EC2 Instance
![EC2 Instance](screenshots/ec2-instance.png)

#### 10. Systems Manager
![Systems Manager](screenshots/systems-manager.png)

#### 11. CloudWatch Alarm
![CloudWatch Alarm](screenshots/cloudwatch-alarm.png)

#### 12. Secrets Manager
![Secrets Manager](screenshots/secrets-manager.png)


```

## Troubleshooting Scenarios

- Lambda execution failures.
- S3 event notification not triggering Lambda.
- DynamoDB permission issues.
- SQS messages not appearing.
- API Gateway HTTP 500 errors.
- EventBridge schedules not triggering.

## Skills Demonstrated

- AWS Cloud Computing
- Serverless Architecture
- Python and Boto3
- Amazon S3 Event Notifications
- AWS Lambda
- Amazon DynamoDB
- Amazon SNS and SQS
- Amazon API Gateway
- EC2 Automation
- EventBridge Scheduler
- AWS Systems Manager
- CloudWatch Monitoring
- IAM Permissions
- AWS Secrets Manager

## Important Notes

- The SQS queue receives messages from Lambda. A separate SQS consumer/worker is not implemented in this version.
- Systems Manager Run Command execution and CloudWatch alarm failure testing should be verified before claiming those validation scenarios as complete.
- Broad IAM permissions were used for this learning project. Production environments should follow the principle of least privilege.
- Never upload actual passwords, access keys, or secret values to GitHub.

## Author

**Shivam Sharma**

AWS | Linux | Python | Cloud Automation | DevOps

---

**Project:** AWS Automation, Serverless and Event-Driven Application

**Region:** Asia Pacific (Mumbai) – `ap-south-1`
