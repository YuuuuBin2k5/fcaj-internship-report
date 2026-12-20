---
title: "Week 2 Worklog"
weight: 2
chapter: false
pre: "<b>1.2. </b>"
---

### Week 2 Objectives:

* Learn how IAM Users, Groups, Policies, and Roles manage access.
* Understand how users inherit permissions from a group and how to switch roles in the console.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Mon | - Compared the root user with an IAM user and reviewed how groups organise access.<br>- Identified `Effect`, `Action` and `Resource` in a sample policy. | 12/10/2026 | 12/10/2026 | [IAM — introduction](https://000002.awsfcaj.com/) |
| Wed | - Followed the example of creating `AdminGroup`, attaching a policy and adding `AdminUser` to the group.<br>- Reviewed the IAM sign-in steps and how to check the permissions a user inherits from a group. | 14/10/2026 | 14/10/2026 | [IAM — create Groups and Users](https://000002.awsfcaj.com/) |
| Fri | - Read the Switch Role example for `OperatorUser` and `AdminRole`.<br>- Compared the trust policy with the role’s permissions policy and reviewed the order for removing the lab resources. | 16/10/2026 | 16/10/2026 | [IAM — Roles, role switching, and cleanup](https://000002.awsfcaj.com/) |

### Week 2 Achievements:

* The `AdminGroup` and `AdminUser` example helped me understand how to give several users the same permissions through a group policy.
* When I read a policy, I start with `Effect` to see whether the statement allows or denies access. I then check `Action` and `Resource` together to see which operations and resources it covers.
* The Switch Role example cleared up two different questions for me. A trust policy identifies who can assume a role. The permissions policy defines what someone using that role can do.
