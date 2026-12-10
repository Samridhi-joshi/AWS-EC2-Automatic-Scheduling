# AWS EC2 Automatic Start and Stop Scheduling

## Project Overview

This project demonstrates how to automate the starting and stopping of an Amazon EC2 instance using AWS EventBridge Scheduler.

The objective is to automatically start an EC2 instance every morning at 9:00 AM and stop it every evening at 7:00 PM (IST), without requiring manual intervention.

## AWS Services Used

- Amazon EC2 – Virtual server.
- Amazon EventBridge Scheduler – Automates scheduled actions.
- AWS IAM – Manages permissions and access control.

## Architecture

EventBridge Scheduler triggers two scheduled actions:

1. Morning Schedule: Starts the EC2 instance at 9:00 AM.
2. Evening Schedule: Stops the EC2 instance at 7:00 PM.

Both schedules use an IAM execution role to access the EC2 StartInstances and StopInstances APIs.

## EC2 Instance Details

- Instance ID: `i-07e816178b36ec0b3`
- AWS Region: `us-east-1`
- Time Zone: `Asia/Kolkata`

## IAM Configuration

### IAM Policy

Policy Name: `EC2-Automation-Policy`

Permissions:
- `ec2:StartInstances`
- `ec2:StopInstances`

The policy restricts these permissions to the configured EC2 instance.

### IAM Execution Role

Role Name: `EC2-Scheduler-Execution-Role`

Trusted service:

`scheduler.amazonaws.com`

This role allows EventBridge Scheduler to assume the role and perform the permitted EC2 actions.

## EventBridge Scheduler Configuration

### 1. Morning Start Schedule

- Schedule Name: `EC2-Morning-Start`
- Schedule Type: Recurring
- Cron Expression: `cron(0 9 * * ? *)`
- Time Zone: `Asia/Kolkata`
- Target API: EC2 StartInstances
- Status: Enabled

### 2. Evening Stop Schedule

- Schedule Name: `EC2-Evening-Stop`
- Schedule Type: Recurring
- Cron Expression: `cron(0 19 * * ? *)`
- Time Zone: `Asia/Kolkata`
- Target API: EC2 StopInstances
- Status: Enabled

## Execution Flow

| Time | Action | Expected EC2 State |
|---|---|---|
| 9:00 AM | StartInstances | Running |
| 7:00 PM | StopInstances | Stopped |

## Screenshots

Screenshots of the AWS configuration and implementation are available in the `screenshots` folder.

## Implementation Status

- [x] EC2 instance created
- [x] IAM policy created
- [x] IAM execution role created
- [x] Morning start schedule created
- [x] Evening stop schedule created
- [x] Both schedules enabled
- [ ] Verify successful automatic execution at the next scheduled times

## Conclusion

AWS EventBridge Scheduler provides an automated way to manage EC2 instance operating hours. This implementation reduces the need for manual instance management and helps avoid unnecessary compute charges outside scheduled working hours.

**Note:** EBS storage and other applicable resources may continue to incur charges while the EC2 instance is stopped.
