 Enterprise Identity & Access Management Lab

 Project Overview

This project demonstrates a hands-on Identity and Access Management (IAM) implementation using Microsoft Entra ID.

The objective was to simulate an enterprise environment and practice managing employee identities, departmental security groups, administrative privileges, and identity lifecycle changes.

 Technologies Used

- Microsoft Entra ID (Free)
- Role-Based Access Control (RBAC)
- Security Groups
- Microsoft Entra Directory Roles
- Identity Lifecycle Management
- Windows Snipping Tool
- GitHub

 1. Enterprise Directory Setup

Created a simulated company environment consisting of 10 fictional employee identities across four departments:

- Information Technology (IT)
- Human Resources (HR)
- Finance
- Sales

Created four departmental security groups:

- SG-IT
- SG-HR
- SG-Finance
- SG-Sales

 2. Group-Based Identity Management

Assigned employees to their corresponding departmental security groups.

This exercise demonstrated centralized identity organization and group membership administration.

 3. Administrative Role Assignment

Implemented administrative role separation using Microsoft Entra built-in directory roles.

| Employee | Assigned Role |
| James Carter | User Administrator |
| Michael Brooks | Groups Administrator |
| David Wilson | Standard User |

Other employees retained standard directory access without administrative role assignments.

 4. Least Privilege & Access Control

Applied the principle of least privilege by limiting administrative privileges to designated IT personnel.

Verified that standard employee accounts did not have directory administrative privileges.

 5. Identity Lifecycle Management

Simulated an employee department transfer.

Scenario:
- Employee: Sarah Mitchell
- Original Department: Human Resources
- New Department: Finance

Actions performed:
1. Removed the employee from SG-HR.
2. Added the employee to SG-Finance.
3. Verified the updated group membership.

This exercise demonstrated a basic identity lifecycle change (Mover process).

 6. Administrative Permission Testing

Tested the assigned administrative roles using separate employee accounts.

| Account | Expected Access | Test Result |
| James Carter | User administration | Passed |
| Michael Brooks | Group administration | Passed |
| David Wilson | Standard user | Passed |

All three permission tests produced the expected results.

 7. Skills Demonstrated

- Microsoft Entra ID administration
- User provisioning
- Security group management
- Role-Based Access Control (RBAC)
- Directory role assignment
- Least privilege principles
- Identity lifecycle management
- Access auditing
- Administrative permission validation

 Project Outcome

Successfully created and managed a simulated enterprise identity environment using Microsoft Entra ID.

Implemented departmental group management, administrative role separation, and an employee department transfer.

This project provided practical experience with foundational IAM administration tasks and identity governance concepts.
