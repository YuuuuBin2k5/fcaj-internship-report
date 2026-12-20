---
title: "Week 3 Worklog"
weight: 3
chapter: false
pre: "<b>1.3. </b>"
---

### Week 3 Objectives

* Learn how IAM Users, Groups, Policies, and Roles manage access.
* Understand how users inherit permissions from a group and how to switch roles in the console.

### Tasks to be carried out this week

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Mon | Compared the root user with an IAM user and reviewed how groups organise access. | 12/10/2026 | 12/10/2026 | [IAM — introduction](https://000002.awsfcaj.com/) |
| Mon | Identified `Effect`, `Action` and `Resource` in a sample policy.<br>*Review* — Pick a policy statement and identify its action, resource and any conditions. | 12/10/2026 | 12/10/2026 | [Reading a policy](https://000002.awsfcaj.com/1-introduction/1.2-iam-policy/) |
| Wed | Followed the example of creating `AdminGroup`, attaching a policy and adding `AdminUser` to the group.<br>Reviewed the IAM sign-in steps and how to check the permissions a user inherits from a group.<br>*Review* — Compare direct and group permissions. Which permissions might remain after a user leaves the group? | 14/10/2026 | 14/10/2026 | [IAM — create Groups and Users](https://000002.awsfcaj.com/)<br>[IAM users and groups](https://000002.awsfcaj.com/1-introduction/1.1-group-user/) |
| Fri | Read the Switch Role example for `OperatorUser` and `AdminRole`.<br>*Review* — Compare identities before and after the switch to avoid testing permissions in the wrong session. | 16/10/2026 | 16/10/2026 | [Switching roles](https://000002.awsfcaj.com/4-switch-roles/4.3-switchrole/) |
| Fri | Compared the trust policy with the role’s permissions policy and reviewed the order for removing the lab resources.<br>*Review* — When reviewing a Lambda role, identify who can assume it and what the function can do afterwards. | 16/10/2026 | 16/10/2026 | [IAM — Roles, role switching, and cleanup](https://000002.awsfcaj.com/)<br>[IAM roles](https://000002.awsfcaj.com/1-introduction/1.3-iam-role/) |

### Week 3 Achievements

* The `AdminGroup` and `AdminUser` example helped me understand how to give several users the same permissions through a group policy.
* When I read a policy, I start with `Effect` to see whether the statement allows or denies access. I then check `Action` and `Resource` together to see which operations and resources it covers.
* The Switch Role example cleared up two different questions for me. A trust policy identifies who can assume a role. The permissions policy defines what someone using that role can do.
* **Reading an access denial.** If a user can list EC2 instances but cannot start one, I would check the permission for the start operation separately. Listing instances only demonstrates read access.
* **Knowing when to check each policy.** If switching roles fails, I would check who can assume the role. If the switch succeeds but starting EC2 fails, I would check the current session’s permissions. The [Lambda and EC2 example in Week 8](../1.8-week8/) illustrates the same distinction.
