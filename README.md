AWS Automation, Serverless and Event-Driven Application
Table of Contents
Project Overview

Architecture

AWS Services Used

Prerequisites

Project Implementation Steps

Setup Instructions

Lambda Function Workflow

API Gateway Testing

Testing and Validation

Project Screenshots

Troubleshooting Scenarios

Skills Demonstrated

Important Notes

Author

Project Overview
This project demonstrates an AWS-based automation and serverless application that processes customer CSV files using AWS services.

When a CSV file is uploaded to Amazon S3, an AWS Lambda function automatically reads and processes the file. The processing information is stored in DynamoDB, email notifications are sent using SNS, and processing messages are sent to SQS.

The project also integrates API Gateway, EventBridge Scheduler, Systems Manager, CloudWatch, and Secrets Manager.

Architecture
Main Workflow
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
AWS Services Used
AWS Service	Purpose
Amazon S3	Stores uploaded customer CSV files
AWS Lambda	Processes CSV files using Python
Amazon DynamoDB	Stores file processing information
Amazon SNS	Sends email notifications
Amazon SQS	Queues processing messages
Amazon API Gateway	Provides REST API access
Amazon EC2	Instance used for automation and maintenance
Amazon EventBridge Scheduler	Automates EC2 start and stop
AWS Systems Manager	Secure EC2 access and maintenance
Amazon CloudWatch	Monitors Lambda executions and errors
AWS Secrets Manager	Stores sensitive credentials
Prerequisites
Before starting this project, you should have:

An AWS account.

Basic knowledge of AWS services.

Basic knowledge of Python.

Understanding of IAM roles and permissions.

Knowledge of Amazon S3 and AWS Lambda.

Basic understanding of REST APIs.

A web browser to access AWS Management Console.

A GitHub account to maintain project documentation.

AWS Region: Asia Pacific (Mumbai) – ap-south-1

Project Implementation Steps
Created an S3 bucket for customer file uploads.

Configured S3 event notifications for CSV files.

Created a Lambda function using Python.

Implemented CSV file processing using Boto3 and Python CSV modules.

Stored processing information in DynamoDB.

Configured SNS email notifications.

Created an SQS queue for processing messages.

Created a REST API using API Gateway and Lambda.

Verified application records in DynamoDB.

Configured EventBridge Scheduler for EC2 start and stop operations.

Configured Systems Manager for EC2 management and maintenance.

Created CloudWatch alarms to monitor Lambda errors.

Stored application credentials using Secrets Manager.

Setup Instructions
Follow these steps to understand and reproduce the project:

Step 1: Create an S3 Bucket
Open Amazon S3 in AWS Console.

Create a bucket for customer file uploads.

Keep Block Public Access enabled.

Upload a sample CSV file.

Step 2: Configure AWS Lambda
Open AWS Lambda.

Create a Python Lambda function.

Configure the required execution role and permissions.

Add the code for CSV file processing.

Step 3: Configure S3 Event Notification
Open the S3 bucket properties.

Create an event notification.

Select object creation events.

Add .csv as the suffix filter.

Connect the notification to the Lambda function.

Step 4: Configure DynamoDB, SNS and SQS
Create a DynamoDB table named CustomerFileProcessing.

Create an SNS topic and confirm the email subscription.

Create an SQS standard queue.

Configure Lambda permissions to access these services.

Step 5: Configure API Gateway
Create a REST API.

Create a /customers resource.

Configure a POST method.

Integrate the method with the Lambda function.

Deploy the API to the dev stage.

Step 6: Configure EC2 Automation
Launch an EC2 instance.

Create EventBridge Scheduler schedules for starting and stopping the instance.

Configure the required IAM execution roles.

Step 7: Configure Systems Manager
Attach the required Systems Manager IAM role to EC2.

Verify that the instance appears as a managed node.

Use Run Command for maintenance operations.

Step 8: Configure Monitoring and Security
Create a CloudWatch alarm for Lambda errors.

Create a secret in AWS Secrets Manager.

Verify that the secret can be retrieved securely.

Lambda Function Workflow
The Lambda function performs the following operations:

Detects S3 and API Gateway events.

Extracts the S3 bucket name and CSV file name.

Reads CSV files from Amazon S3.

Parses CSV records using Python.

Counts the total number of records.

Stores processing metadata in DynamoDB.

Sends email notifications through SNS.

Sends processing messages to SQS.

Returns a JSON response.

API Gateway Testing
API Endpoint:

POST https://skh6l4va40.execute-api.ap-south-1.amazonaws.com/dev/customers
Sample Request:

{
  "file_name": "customers1367.csv",
  "bucket_name": "automation-project-customer-uploads"
}
Sample Response:

{
  "message": "CSV file processed successfully",
  "total_records": 3
}
Testing and Validation
The following activities were verified during implementation:

CSV file uploads to S3.

Automatic Lambda invocation.

CSV records processed successfully.

Processing metadata stored in DynamoDB.

SNS email notification received.

SQS messages successfully sent and retrieved.

API Gateway POST request returned HTTP 200.

EventBridge EC2 stop schedule tested.

EC2 registered as a Systems Manager managed node.

Secrets Manager secret created and retrieved.

Project Screenshots
Add your actual AWS project screenshots in this section to demonstrate the implementation.

Suggested screenshots:

S3 Bucket and Uploaded CSV File

Lambda Function and Execution Result

S3 Event Notification Configuration

DynamoDB Table and Processed Records

SNS Email Notification

SQS Queue and Messages

API Gateway POST Request and Response

EventBridge Scheduler Configuration

EC2 Instance Management

Systems Manager Managed Node

CloudWatch Alarm

Secrets Manager Configuration

You can store screenshots in a folder named screenshots inside your GitHub repository.

Example structure:

aws-serverless-automation-project/
│
├── screenshots/
│   ├── s3-bucket.png
│   ├── lambda-function.png
│   ├── dynamodb-records.png
│   ├── sns-notification.png
│   ├── sqs-queue.png
│   ├── api-gateway.png
│   ├── eventbridge.png
│   ├── systems-manager.png
│   └── cloudwatch-alarm.png
│
└── README.md
Troubleshooting Scenarios
Lambda execution failures.

S3 event notification not triggering Lambda.

DynamoDB permission issues.

SQS messages not appearing.

API Gateway HTTP 500 errors.

EventBridge schedules not triggering.

Skills Demonstrated
AWS Cloud Computing

Serverless Architecture

Python and Boto3

Amazon S3 Event Notifications

AWS Lambda

DynamoDB

SNS and SQS

API Gateway

EC2 Automation

EventBridge Scheduler

Systems Manager

CloudWatch Monitoring

IAM Permissions

Secrets Manager

Important Notes
The SQS queue receives messages from Lambda. A separate SQS consumer/worker is not implemented in this version.

Systems Manager Run Command execution and CloudWatch alarm failure testing should be verified before claiming those validation scenarios as complete.

Broad IAM permissions were used for this learning project. Production environments should follow the principle of least privilege.

Never upload actual passwords, access keys, or secret values to GitHub.

Author
Shivam Sharma

AWS | Linux | Python | Cloud Automation | DevOps

Project: AWS Automation, Serverless and Event-Driven Application

Region: Asia Pacific (Mumbai) – ap-south-1
