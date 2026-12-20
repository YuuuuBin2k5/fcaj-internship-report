---
title: "Week 4 Worklog"
weight: 4
chapter: false
pre: "<b>1.4. </b>"
---

### Week 4 Objectives

* Learn the basic components of Amazon VPC.
* Understand connectivity through subnets, route tables, an Internet Gateway, and Security Groups.

### Tasks to be carried out this week

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Wed | **At the office**<br>Read the Amazon VPC lab diagram and compared the VPC address range with each subnet’s CIDR block.<br>*Review* — Sketch two subnets in one VPC and check whether their address ranges overlap. | 21/10/2026 | 21/10/2026 | [Amazon VPC — fundamentals](https://000003.awsfcaj.com/)<br>[Subnet design](https://000003.awsfcaj.com/1-introduce/1.1-subnets/) |
| Wed | Identified the route table associated with each subnet in the diagram.<br>*Review* — Trace one packet to another instance in the VPC and one to the internet. Which route matches each destination? | 21/10/2026 | 21/10/2026 | [Route tables](https://000003.awsfcaj.com/1-introduce/1.2-routetable/) |
| Wed | Traced the setup from creating the VPC and subnets to attaching an internet gateway and associating a route table with a subnet.<br>*What I learned*<br>To identify a public subnet, I check its route table for a direct route to an internet gateway.<br>*Review* — Relate the instance’s public IPv4 address to the subnet route table and the VPC gateway. | 21/10/2026 | 21/10/2026 | [Internet gateway](https://000003.awsfcaj.com/1-introduce/1.3-internetgateway/) |
| Wed | Located the security group at the EC2 network interface.<br>*Review* — Compare the allowed source and destination port for SSH with those for the Node.js application. | 21/10/2026 | 21/10/2026 | [Security groups](https://000003.awsfcaj.com/2-firewallinvpc/2.1-securitygroup/) |
| Wed | Compared where security groups and network ACLs filter traffic in the diagram.<br>*Review* — Check traffic in both directions at the subnet boundary and determine which rule matches first. | 21/10/2026 | 21/10/2026 | [Network ACLs](https://000003.awsfcaj.com/2-firewallinvpc/2.2-networkacls/) |

### Week 4 Achievements

* I learned to read a VPC’s CIDR block and identify the address range assigned to each subnet. To tell whether a subnet is public, I check its route table for a route to an internet gateway.
* I learned where to look when traffic is blocked. A security group controls traffic at the network interface, while a network ACL applies to the entire subnet.
* **Address ranges.** In a `10.0.0.0/16` VPC, the subnets `10.0.1.0/24` and `10.0.2.0/24` fit within the VPC without overlapping. A third range of `10.0.1.128/25` would overlap the first subnet.
* **Following a packet.** For an EC2 instance with a public IPv4 address, I would start with its subnet and find the route table that subnet actually uses. Attaching an internet gateway to the VPC alone does not tell me whether the subnet has a route to it.
* **Applying this to [Node.js on EC2](../1.5-week5/).** If SSH works but the browser cannot reach the app, I would first test the app on the instance. If it responds, I would compare its listening port with the inbound rules. SSH and the app can use different ports.
