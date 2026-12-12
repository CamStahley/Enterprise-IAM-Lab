 Enterprise Identity & Access Management Lab

 Project Overview

This project demonstrates a hands-on Identity and Access Management (IAM) implementation using Microsoft Entra ID.

The objective was to simulate an enterprise environment and practice managing employee identities, departmental security groups, administrative privileges, and identity lifecycle changes.

 Technologies Used

- Microsoft Entra ID (Free)
- Role-Based Access Control (RBAC) concepts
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
|---|---|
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
|---|---|---|
| James Carter | User administration | Passed |
| Michael Brooks | Group administration | Passed |
| David Wilson | Standard user | Passed |

All three permission tests produced the expected results.

 7. Skills Demonstrated

- Microsoft Entra ID administration
- User provisioning
- Security group management
- Directory role assignment
- Least privilege principles
- Identity lifecycle management
- Access auditing
- Administrative permission validation

 8. Project Screenshots

 Entra Environment
![Entra Overview](Screenshots/01-Entra-Overview.png)

 Employee Directory
![Employee Directory](Screenshots/02-Employee-Directory.png)

 Departmental Security Groups
![Departmental Groups](Screenshots/03-Departmental-Groups.png)

 IT Group Membership
![IT Members](<img width="1978" height="789" alt="05-SG-IT-Members" src="https://github.com/user-attachments/assets/8164a3cc-63b5-4bfb-af79-c4d8c81ca758" />
)

 HR Group Membership
![HR Members](<img width="1960" height="799" alt="06-SG-HR-Members" src="https://github.com/user-attachments/assets/bb3b16fb-c910-4a7d-ab0c-ec898ad26f77" />
)

 Finance Group Membership
![Finance Members](<img width="1973" height="799" alt="07-SG-Finance-Members" src="https://github.com/user-attachments/assets/608af2c3-64f9-42cb-a5f0-bad747ffc306" />
)

 Sales Group Membership
![Sales Members](<img width="1968" height="792" alt="04-SG-Sales-Members" src="https://github.com/user-attachments/assets/b80a24c4-00aa-4c78-8aff-ac46922469e3" />
)

 User Administrator Assignment
![User Administrator](<img width="3413" height="490" alt="08-User-Admin" src="https://github.com/user-attachments/assets/69cb6d4a-86a1-45c0-b996-313929d995a8" />
)

 Groups Administrator Assignment
![Groups Administrator](<img width="3414" height="471" alt="09-Groups-Admin" src="https://github.com/user-attachments/assets/35c074f1-9136-40f8-a42f-889693086de4" />
)

 Employee Department Transfer
![Department Transfer](<img width="3424" height="799" alt="10-Sarah-Dept-Transfer" src="https://github.com/user-attachments/assets/2f7d98f5-96a3-4799-9ed9-c2d877f29700" />
)

 Project Outcome

Successfully created and managed a simulated enterprise identity environment using Microsoft Entra ID.

Implemented departmental group management, administrative role separation, and an employee department transfer.

This project provided practical experience with foundational IAM administration tasks and identity governance concepts.
