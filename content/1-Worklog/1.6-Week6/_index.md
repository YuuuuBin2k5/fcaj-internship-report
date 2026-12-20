---
title: "Week 6 Worklog"
weight: 6
chapter: false
pre: "<b>1.6. </b>"
---

### Week 6 Objectives:

* Use the Node.js example from Week 4 to locate the EC2 instance and trace how the application would connect to a private database in the VPC.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Mon | - Reviewed how the AWS CLI selects a profile and Region.<br>- Matched the instance state, subnet and private IP in `aws ec2 describe-instances` to the fields in the EC2 console. | 09/11/2026 | 09/11/2026 | [AWS CLI](https://000011.awsfcaj.com/3-installcli/)<br>[EC2 & AWS CLI](https://000011.awsfcaj.com/9-ec2/) |
| Tue | **At the office**<br>How can a Node.js app on EC2 reach RDS if the database has no public IP address?<br>*What I learned that week*<br>In this lab, both resources are in the same VPC. The app uses the RDS endpoint to connect over the private network. I need to check the database port and whether connections from EC2 are allowed. | 10/11/2026 | 10/11/2026 | [EC2 & RDS](https://000005.awsfcaj.com/5-deploy-app/) |
| Wed | - Identified the database subnets and their Availability Zones in the RDS lab.<br>- Reviewed how to allow connections from the EC2 security group on the database port. | 11/11/2026 | 11/11/2026 | [DB subnet group](https://000005.awsfcaj.com/2-prerequiste/2.3-create-rds-subnet-group/) |
| Thu | - Looked at where the application reads the RDS endpoint, port and database name.<br>- Compared a connection timeout with a login failure and noted what to check in each case.<br>- Reviewed which resources to clean up after the RDS lab. | 12/11/2026 | 12/11/2026 | [EC2 & RDS](https://000005.awsfcaj.com/5-deploy-app/)<br>[RDS cleanup](https://000005.awsfcaj.com/7-cleanup/) |

### Week 6 Achievements:

* I can match an instance in the EC2 console to the output of `aws ec2 describe-instances`. If the list is empty, I first check which AWS profile and Region the CLI is using.
* The Node.js example helped me understand how RDS can stay in a private subnet. Within the same VPC, I can use the EC2 security group as the source of the inbound rule for the database port on RDS.
* I learned to tell a connection timeout from a login failure. For a timeout, I check the endpoint, port and security groups. If RDS rejects the login, I check the credentials the application is using.
