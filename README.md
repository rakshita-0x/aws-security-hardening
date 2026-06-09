# AWS Security Hardening

## Project Overview
Configured native AWS security services to monitor, log, and detect threats 
in an AWS environment. This project demonstrates real-world cloud security 
practices used by security teams in production environments.

##  Tools & Technologies Used
- **Amazon GuardDuty** — AI-powered threat detection
- **AWS CloudTrail** — Account activity logging
- **Amazon CloudWatch** — Monitoring and billing alerts
- **AWS SNS** — Email notification service
- **AWS Region:** Asia Pacific (Mumbai)

##  Objectives
- Enable continuous threat detection across AWS account
- Log all AWS account activity for audit and compliance
- Set up billing alerts to prevent unexpected charges
- Implement security monitoring best practices

##  What Was Configured

### 1.  Amazon GuardDuty
- Enabled GuardDuty with all protection plans
- Monitors VPC Flow logs, CloudTrail events, DNS logs
- Detects threats like compromised instances, unusual API calls
- 30-day free trial activated

### 2.  AWS CloudTrail
- Created trail named "aws-security-trail"
- Multi-region trail — monitors ALL AWS regions
- Logs stored in dedicated S3 bucket
- Records every API call made in the account

### 3.  Amazon CloudWatch
- Created billing alarm "AWS-Billing-Alert-$10"
- Triggers when estimated charges exceed $10
- Email notifications via SNS
- Enabled CloudWatch billing alerts in account preferences

##  Security Best Practices Implemented
- Threat detection enabled across all supported AWS services
- Complete audit trail of all account activity
- Proactive billing monitoring to prevent unexpected costs
- Email alerting for security and billing events

##  Screenshots
<img width="1600" height="526" alt="GuardDuty" src="https://github.com/user-attachments/assets/369fcebc-9b9b-4146-b86c-11604fc88892" />

<img width="1600" height="482" alt="cloudtrail" src="https://github.com/user-attachments/assets/7309ec49-a768-4a4a-b84e-56579e8e230e" />


<img width="1912" height="706" alt="CloudWatch" src="https://github.com/user-attachments/assets/fd2cca89-a795-4431-9bc3-fabee7779324" />

##  What I Learned
- How to enable and configure AWS native security services
- Importance of logging and monitoring in cloud environments
- How GuardDuty uses AI to detect threats automatically
- Setting up proactive alerts for security and cost management
- Real-world cloud security hardening techniques
