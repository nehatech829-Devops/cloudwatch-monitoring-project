# AWS CloudWatch Monitoring and Alerting Project

## Project Overview
This project demonstrates an end-to-end monitoring and alerting solution on AWS using Amazon CloudWatch. A containerized Flask application is deployed on Amazon ECS Fargate behind an Application Load Balancer (ALB).

CloudWatch monitors application metrics and logs, while an alarm sends email notifications through Amazon SNS when HTTP 5XX errors exceed the configured threshold.

## Architecture

**Application Flow:**

User → Application Load Balancer → ECS Fargate → Flask Application

**Monitoring Flow:**

Flask Application → CloudWatch Logs → CloudWatch Alarm → Amazon SNS → Email Notification

## Technologies Used
- AWS ECS Fargate
- Amazon ECR
- Amazon CloudWatch
- Amazon SNS
- Application Load Balancer (ALB)
- Docker
- Python Flask
- AWS CLI
- Git and GitHub

## Project Implementation

### 1. Flask Application
- Developed a Flask application with `/`, `/health`, and `/error` endpoints.
- Configured the `/error` endpoint to generate HTTP 500 errors for monitoring tests.

### 2. Docker and Amazon ECR
- Created a Dockerfile to containerize the Flask application.
- Built the Docker image and pushed it to Amazon ECR.

### 3. ECS Fargate Deployment
- Created an ECS cluster and task definition.
- Deployed the application using an ECS Fargate service.
- Configured an Application Load Balancer to route traffic to the application.

### 4. CloudWatch Monitoring
- Created a CloudWatch dashboard to monitor:
  - ALB Request Count
  - HTTP Target 5XX Errors
  - Target Response Time
  - ECS CPU Utilization
- Created a CloudWatch Log Group to collect application logs.
- Used CloudWatch Logs Insights to analyze application errors.

### 5. CloudWatch Alarm and SNS Notification
- Created an alarm named `High-HTTP-5XX-Errors`.
- Configured the alarm to trigger when HTTP 5XX errors exceed 5.
- Integrated Amazon SNS to send email notifications.
- Tested the alarm by generating application errors and successfully received an email notification.

## Testing
- Accessed the Flask application through the ALB.
- Tested the health endpoint.
- Generated intentional HTTP 500 errors.
- Verified error logs in CloudWatch.
- Confirmed that the CloudWatch alarm triggered an SNS email notification.

## Learning Outcomes
- Learned how to deploy containerized applications using ECS Fargate.
- Gained practical experience with Docker and Amazon ECR.
- Learned how to monitor AWS resources using CloudWatch.
- Practiced log analysis using CloudWatch Logs Insights.
- Implemented automated alerting using CloudWatch Alarms and SNS.
- Understood how monitoring helps identify application issues.

## Project Cleanup
After completing the project demonstration, the project-specific AWS resources were cleaned up to avoid unnecessary ongoing charges.

## Author
**Neha Nair**

