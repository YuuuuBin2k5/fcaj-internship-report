---
title: "Week 4 Worklog"
weight: 4
chapter: false
pre: "<b>1.4. </b>"
---

### Week 4 Objectives:

* Review VPC networking and access control with Security Groups.
* Learn about EC2, Linux server access, and preparing a Node.js environment.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Mon | - Reviewed subnet address ranges and their route tables.<br>- Compared the local VPC route with the route to the internet gateway.<br>- Reviewed how security groups and network ACLs handle return traffic before starting the EC2 lab. | 26/10/2026 | 26/10/2026 | [Amazon VPC](https://000003.awsfcaj.com/) |
| Wed | **At the office**<br>Reviewed the public subnet, route table and internet gateway for the EC2 lab.<br>Worked through the Amazon Linux launch guide, focusing on the AMI, instance type, EBS volume and key pair.<br>Looked at how to assign a public IP, restrict SSH to my IP address and find connection details in the EC2 console.<br>*What I learned*<br>To connect over SSH, I need the private key that matches the key pair I selected when launching the instance. | 28/10/2026 | 28/10/2026 | [Amazon EC2](https://000004.awsfcaj.com/) |
| Thu | - Read how to sign in with an SSH private key and check port 22 when a connection fails.<br>- Studied the Linux commands `pwd`, `ls`, `cd`, `mkdir` and `cat`, along with the `nano` editor.<br>- Reviewed how to install Node.js with `nvm`, check versions with `node -v` and `npm -v`, and fetch the source code with Git. | 29/10/2026 | 29/10/2026 | [Connect to EC2 Linux](https://000004.awsfcaj.com/4-launchlinuxinstance/4.2-connectlinuxinstance/) |
| Fri | **At the office**<br>Continued working through the EC2 connection and Node.js setup.<br>Reviewed how to test a Node.js endpoint from the server and a browser and compare the responses with the application logs.<br>Reviewed which EC2 instances, EBS volumes and network resources to clean up after the lab.<br>*What I learned*<br>If the app responds on the server but not in a browser, I need to check which address it listens on and whether the port is accessible. | 30/10/2026 | 30/10/2026 | [Node.js on EC2](https://000004.awsfcaj.com/6-awsfcjmanagement-linux/6.2-setupnodejsonec2linux/) |
| Sat | - Attended FCAJ Community Day. A talk about a long-running AI task showed me how queuing work lets the caller move on while processing continues. | 31/10/2026 | 31/10/2026 | [FCAJ Community Day](../../4-eventparticipated/4.1-event1/) |

### Week 4 Achievements:

* I learned what each choice means when launching an EC2 instance. The AMI provides the initial operating system, the instance type determines CPU and memory, and EBS provides disk storage.
* For the Amazon Linux example, I learned to use `ec2-user` and the private key matching the selected key pair. I also learned why it makes sense to restrict SSH on port 22 to my own public IP address.
* I learned that a successful SSH connection only tells me I can reach the SSH service. To troubleshoot the Node.js app, I start by checking its response on the server, then look at the listening address, application port and security group rule.
