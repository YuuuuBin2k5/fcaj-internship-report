---
title: "Week 3 Worklog"
weight: 3
chapter: false
pre: "<b>1.3. </b>"
---

### Week 3 Objectives:

* Learn the basic components of Amazon VPC.
* Understand connectivity through subnets, route tables, an Internet Gateway, and Security Groups.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Wed | - Read the Amazon VPC lab diagram and compared the VPC address range with each subnet’s CIDR block.<br>- Traced the setup from creating the VPC and subnets to attaching an internet gateway and associating a route table with a subnet.<br>- Compared where security groups and network ACLs filter traffic in the diagram. | 21/10/2026 | 21/10/2026 | [Amazon VPC — fundamentals](https://000003.awsfcaj.com/) |

### Week 3 Achievements:

* I learned to read a VPC’s CIDR block and identify the address range assigned to each subnet. To tell whether a subnet is public, I check its route table for a route to an internet gateway.
* I learned where to look when traffic is blocked. A security group controls traffic at the network interface, while a network ACL applies to the entire subnet.
