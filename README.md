# AWS CloudOps Dashboard – Cloud Monitoring, Automation and Security Operations

## 1. Project Overview

This project demonstrates the deployment and operational management of a web application using Amazon Web Services (AWS).

The main objective is to understand how cloud infrastructure can be monitored, automated, secured and troubleshot using AWS services and Linux administration tools.

The project includes deploying a website on an Amazon EC2 instance, configuring Amazon CloudWatch monitoring, collecting application logs, creating a Bash health-check script and performing a controlled service failure test.

## 2. Project Objectives

- Deploy and host a web application using Amazon EC2.
- Configure Nginx as the web server.
- Monitor EC2 performance using Amazon CloudWatch.
- Configure a CloudWatch alarm for high CPU utilisation.
- Collect Nginx access and error logs using the CloudWatch Agent.
- Configure an SNS notification topic for alarm notifications.
- Create a Bash script to check website availability, disk usage and Nginx service status.
- Perform controlled fault simulation and troubleshoot service issues.
- Review IAM permissions and EC2 security-group rules.
- Prepare an operational runbook for monitoring and incident response.

## 3. AWS Services and Technologies Used

| Service / Technology | Purpose |
|---|---|
| Amazon EC2 | Hosts the web application |
| Amazon CloudWatch | Infrastructure monitoring and alarms |
| CloudWatch Agent | Collects application logs |
| CloudWatch Logs | Stores Nginx logs |
| Amazon SNS | Alarm notification service |
| AWS IAM | Manages permissions and instance roles |
| AWS Systems Manager | Secure instance management, subject to connectivity verification |
| Nginx | Web server |
| Linux | Operating system and administration |
| Bash | Operational health-check automation |
| HTML and CSS | Website development |
| GitHub | Source code and project documentation |

## 4. Project Environment

- AWS Region: Europe (Ireland) – eu-west-1
- EC2 operating system: Amazon Linux
- Web server: Nginx
- Web root directory: /usr/share/nginx/html/
- CloudWatch Log Group: /week4/ec2/webserver
- CloudWatch Agent configuration: /opt/aws/amazon-cloudwatch-agent/bin/config.json

## 5. Website Deployment

A CloudOps dashboard website was developed using HTML and CSS and deployed on the EC2 instance.

The website includes the following sections:

- Home
- Monitoring
- Infrastructure
- Automation
- Security
- About Project
- Contact

The application is served through Nginx and can be accessed through the EC2 public address when the instance and web server are running.

## 6. Infrastructure Monitoring

Amazon CloudWatch is used to monitor EC2 performance.

The monitoring activities include:

- CPU utilisation
- Network traffic
- EC2 instance status checks
- High CPU utilisation alarm

A CloudWatch alarm was configured with a reported CPU threshold of 70%. The actual alarm evaluation settings and notification delivery status should be verified in the AWS Console.

## 7. Log Collection

The CloudWatch Agent was installed and configured on the EC2 instance.

The following Nginx logs are collected:

- /var/log/nginx/access.log
- /var/log/nginx/error.log

The logs are forwarded to the CloudWatch Log Group:

/week4/ec2/webserver

The log group retention configuration should be verified in the AWS Console.

## 8. Automation and Health Checks

A Bash script was created to automate basic operational checks.

Script location:

/usr/local/bin/week4-health-check.sh

The script performs the following operations:

1. Checks website availability using curl.
2. Reports disk usage using df.
3. Checks whether the Nginx service is running.
4. Attempts to restart Nginx if the service is stopped.
5. Reports success or failure.

## 9. Fault Simulation and Troubleshooting

A controlled fault simulation was performed by stopping the Nginx service in the test environment.

The purpose was to observe service failure and test the automated recovery process.

The investigation includes checking the Nginx service status, reviewing application logs, running the Bash health-check script and verifying website availability after recovery.

The final recovery result and timestamps will be documented using the actual test evidence.

## 10. Security Practices

The project considers the following security practices:

- Use IAM instance roles instead of storing AWS access keys on EC2.
- Apply least-privilege IAM permissions.
- Restrict security-group inbound access to required ports and trusted sources.
- Avoid exposing SSH access to the entire internet.
- Review application and system logs.
- Avoid publishing credentials or sensitive AWS account information.

## 11. Project Architecture

User Browser  
↓  
Amazon EC2 Instance  
↓  
Nginx Web Server  
↓  
CloudOps Dashboard Website

Monitoring and logging:

EC2 Metrics → Amazon CloudWatch → CloudWatch Alarm → Amazon SNS

Nginx Access and Error Logs → CloudWatch Agent → CloudWatch Logs

## 12. Project Outcome

The project demonstrates practical experience in AWS infrastructure operations, web server deployment, monitoring, log collection, Bash automation and basic security management.

It also provides experience in investigating service failures and documenting recovery procedures.

