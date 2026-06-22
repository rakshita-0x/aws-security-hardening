## AWS Security Hardening

## Project Overview
Configured native AWS security services to monitor, log, and detect threats
in an AWS environment. This project demonstrates real-world cloud security
practices used by security teams in production environments.

 ## Tools & Technologies Used
- **Amazon GuardDuty** - AI powered threat detection
- **AWS CloudTrail** - Account activity logging
- **Amazon CloudWatch** - Monitoring and billing alerts
- **AWS SNS** - Email notification service
- **AWS Region-** Asia Pacific (Mumbai)

##  Objectives
- Enable continuous threat detection across AWS account
- Log all AWS account activity for audit and compliance
- Set up billing alerts to prevent unexpected charges
- Implement security monitoring best practices

##  What Was Configured

### 1.  Amazon GuardDuty
- Enabled GuardDuty with all protection plans
- Monitors VPC Flow logs, CloudTrail events, DNS logs
- Detects threats like compromised instances and unusual API calls
- **Detected 2 real security findings within days of activation**

### 2.  AWS CloudTrail
- Created trail named "aws-security-trail"
- Multi-region trail - monitors ALL AWS regions
- Logs stored in dedicated S3 bucket
- **Recorded 50+ events within the first few days**

### 3.  Amazon CloudWatch
- Created billing alarm "AWS-Billing-Alert-$10"
- Triggers when estimated charges exceed $10
- Email notifications via SNS
- **Alarm state: OK - billing within safe limits**

##  Real Findings Detected by GuardDuty

GuardDuty detected 2 low severity findings related to root account usage:

**Finding 1:** API ConsoleLogin was invoked using root credentials
**Finding 2:** API DescribeRegions was invoked using root credentials

###  What This Means
Both findings were triggered by my own activity - I was logging into 
AWS using the **root account** instead of an IAM user. This is flagged 
because AWS best practices recommend:
- Never using root account for day-to-day operations
- Creating IAM users with limited permissions instead
- Root account should only be used for initial account setup

This finding demonstrates GuardDuty's ability to detect even subtle 
security misconfigurations - not just external attacks!

## CloudTrail Event Summary
- **Total events logged:** 50+
- **Time period:** First few days after setup
- **Key events recorded:** CreateTrail, StartLogging, ConsoleLogin,
  EnableGuardDuty, CreateAlarm and many more
- Every API call made in the account was captured and stored

##  Security Best Practices Implemented
- Threat detection enabled across all supported AWS services
- Complete audit trail of all account activity
- Proactive billing monitoring to prevent unexpected costs
- Email alerting for security and billing events
- Identified root account usage as a security risk

## Screenshots

<img width="1600" height="651" alt="gyod" src="https://github.com/user-attachments/assets/ad2f5a19-7a13-409f-8e8e-6755ce6867fa" />

<img width="1600" height="587" alt="newgd" src="https://github.com/user-attachments/assets/9ae7e647-6f44-494a-a93c-4de5adc34b81" />

<img width="957" height="325" alt="ct" src="https://github.com/user-attachments/assets/2366803b-e674-4eeb-ac9e-2e9be2a8e6ed" />

<img width="950" height="316" alt="cw" src="https://github.com/user-attachments/assets/ba778c46-617d-4119-a9ea-516ecb9fa1c8" />

##  Key Takeaway
Even in a personal AWS account with minimal activity, GuardDuty 
immediately identified a real security issue that is root account usage. 
In a production environment, this kind of detection could prevent 
a catastrophic security breach if the root account were ever compromised.

##  What I Learned
- How to enable and configure AWS native security services
- Importance of logging and monitoring in cloud environments
- How GuardDuty uses AI to detect threats automatically
- Why root account usage is a security risk
- Setting up proactive alerts for security and cost management
- Real-world cloud security hardening techniques
