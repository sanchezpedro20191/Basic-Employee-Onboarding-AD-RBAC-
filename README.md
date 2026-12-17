
# Basic Employee Onboarding (AD)(RBAC)
* Jira Ticket - NMG-0047
* Description - User access issue: Jane Cooper hired on as HR payroll specialist
* Jane Cooper had different policies, drives, and restrictions.
* Jane Cooper joined the company as an HR Payroll Specialist and received incorrect Group Policies, mapped drives, and access restrictions. After investigating the ticket, I discovered that her user account resided in the wrong Organizational Unit (OU). I moved the account to the HR department OU to apply the proper Group Policy Objects (GPOs) and restore her expected access.
  
## Problem Statement
NorthStar medical group is a fictional, fast growing healthcare company. A former MSP had a lack of structure and organization while working for the company. Some of the problems created by the MSP are as follows: problem one missing OUs, problem two unconfigured security groups, problem three manual processes, and problem four lack of role-based access control. This created an active directory that was misconfigured creating broken access control as well as risks for HIPAA audit violations.

## Solution Overview
The solution was to build out a basic employee onboarding pipeline in active directory. Reconfiguring NorthStar's active directory was a challenge but here is what I built. I began by starting with fresh and clean domain with windows server 2022. After installing the server, creating Organizational Units (OUs) and job-role security groups was critical to implementing Role-Based Access Control (RBAC). User provisioning was secured by standardizing a naming convention. I also simulated a mock ticket where a user was provisioned the incorrect level of access.

## Video Walkthrough
[Add your video walkthrough link placeholder here. You will record this tomorrow and update this link so visitors can see a live demonstration of your lab environment.]

## Tools Used
* Windows Server
* Active Directory Domain Services
* VirtualBox
* UTM
* RBAC
* GitHub

## Project Timeline
* Day 1: Domain creation and domain controller promotion
* Day 2: Organizational unit and security group design
* Day 3: User provisioning and RBAC implementation
* Day 4: Incident response and resolution (NMG-0047)
* Day 5: Documentation and case study packaging

## Key Accomplishments
* Built NMG.com domain from scratch
* Solved a mock ticket where a user was given incorrect access
* I fully documented my steps from end-to-end
* Implemented RBAC with security groups mapped to each department
* Provisioned 15 user accounts with consistent naming conventions and attribute standards


