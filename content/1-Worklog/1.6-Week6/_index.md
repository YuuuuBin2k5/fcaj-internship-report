---
title: "Week 6 Worklog"
weight: 6
chapter: false
pre: "<b>1.6. </b>"
---

### Week 6 Objectives:

* Use the Node.js example from Week 4 to locate the EC2 instance and trace how the application would connect to a private database in the VPC.

### Tasks to be carried out this week:

*Proposed study dates. The actual dates and lab results still need confirmation.*

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Review how the AWS CLI selects a profile and Region.<br>- Match the instance state, subnet and private IP in `aws ec2 describe-instances` to the fields in the EC2 console. | 09/11/2026 |  | [AWS CLI](https://000011.awsfcaj.com/3-installcli/)<br>[EC2 & AWS CLI](https://000011.awsfcaj.com/9-ec2/) |
| 4 | - Locate the database subnets and their Availability Zones in the RDS lab.<br>- Check how the database security group can allow traffic on the database port from the EC2 security group. | 11/11/2026 |  | [DB subnet group](https://000005.awsfcaj.com/2-prerequiste/2.3-create-rds-subnet-group/) |
| 5 | - Find where the application reads the RDS endpoint, port and database name.<br>- List what to check for a connection timeout and for a login failure. Review which lab resources need cleanup. | 12/11/2026 |  | [EC2 & RDS](https://000005.awsfcaj.com/5-deploy-app/)<br>[RDS cleanup](https://000005.awsfcaj.com/7-cleanup/) |

### Week 6 Achievements:

* **Expected outcome** — A short EC2-to-RDS connection diagram and a troubleshooting checklist. For a timeout, start with the endpoint, port and network rules. For an authentication error, check the database user and application settings.
