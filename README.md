# Microsoft Entra ID – RBAC and Least Privilege Lab

## Project Overview

This hands-on Identity and Access Management (IAM) project demonstrates the implementation, validation, and revocation of administrative privileges within Microsoft Entra ID.

The objective was to apply Role-Based Access Control (RBAC) and the principle of least privilege by granting a user only the administrative permissions necessary to perform assigned job responsibilities.

## Lab Environment

- Microsoft Entra ID Free
- Personal cloud-based test tenant
- Fictional user accounts
- Microsoft Authenticator
- Microsoft Entra ID Audit Logs
- Lab conducted November 28–29, 2026

## Business Scenario

Alex Morgan, an IT Support Specialist, requires the ability to reset passwords for standard user accounts without receiving unnecessary administrative privileges.

Taylor Reed, a Financial Analyst, serves as the standard test user.

## 1. Administrative Role Assignment

Reviewed built-in Microsoft Entra ID administrative roles and selected the Password Administrator role based on the principle of least privilege.

- Assigned the Password Administrator role to Alex Morgan.
- Verified the direct administrative role assignment.
- Configured Microsoft Authenticator for MFA.
- Established a separate administrative test session.

![Role Assignment](screenshots/01-Password-Administrator-Assignment.png)

## 2. Positive Permission Testing

Signed in as Alex Morgan and successfully reset Taylor Reed's password.

This confirmed that the assigned role provided the permissions necessary to perform the required job function.

![Successful Password Reset](screenshots/02-Password-Reset-Success.png)

## 3. Negative Permission Testing

Verified that the Create new user option was unavailable to Alex Morgan.

This demonstrated that the assigned administrative role did not provide unnecessary internal user creation privileges through the Entra portal.

![User Creation Restricted](screenshots/03-User-Creation-Restricted.png)

## 4. Privilege Revocation

Simulated a business requirement change in which Alex no longer required password administration privileges.

- Removed the Password Administrator role.
- Verified that no directory roles remained assigned.
- Retested password reset permissions.
- Confirmed that Alex could no longer reset Taylor Reed's password.

![No Administrative Roles](screenshots/05-No-Administrative-Roles.png)

![Password Reset Denied](screenshots/06-Password-Reset-Denied.png)

## 5. Audit Log Investigation

Reviewed Microsoft Entra ID audit logs to validate administrative activities and establish accountability.

| Activity | Category | Result |
|---|---|---|
| Add member to role | RoleManagement | Success |
| Reset user password | UserManagement | Success |
| Remove member from role | RoleManagement | Success |

### Role Assignment Analysis

Reviewed Modified Properties to identify the administrative role granted to Alex Morgan.

- Old Value: Blank
- New Value: Password Administrator

![Role Assignment Audit](screenshots/08-Audit-Role-Assignment-Modified-Properties.png)

### Role Removal Analysis

Reviewed Modified Properties to verify the removal of administrative privileges.

- Old Value: Password Administrator
- New Value: Blank

![Role Removal Audit](screenshots/09-Audit-Role-Removal-Modified-Properties.png)

### Actor and Target Identification

Investigated password reset audit records to distinguish the Microsoft password reset service from the initiating user.

Reviewed Object IDs, User Principal Names, and target information to identify the accounts involved in the administrative activity.

- Initiating user identified: Alex Morgan
- Target account identified: Taylor Reed

![Initiating User](screenshots/12-Audit-Password-Reset-Initiated-By.png)

![Target Account](screenshots/13-Audit-Password-Reset-Target.png)

## 6. Permission Validation Results

| Test | Expected Result | Actual Result |
|---|---|---|
| Assign Password Administrator role | Successful | Passed |
| Reset standard user's password | Allowed | Passed |
| Create internal user through portal | Restricted | Passed |
| Remove administrative role | Successful | Passed |
| Verify no assigned directory roles | No roles assigned | Passed |
| Reset password after role removal | Denied | Passed |

## Security Concepts Demonstrated

- Identity and Access Management (IAM)
- Role-Based Access Control (RBAC)
- Principle of Least Privilege
- Administrative Role Management
- Privilege Revocation
- Multi-Factor Authentication (MFA)
- Positive and Negative Permission Testing
- Audit Log Analysis
- Identity Correlation
- Accountability and Traceability

## Key Takeaways

- Administrative privileges should align with legitimate business requirements.
- Successful role assignment does not eliminate the need for permission testing.
- Negative testing helps validate access restrictions.
- Privilege removal should be followed by verification of effective permissions.
- Audit logs provide evidence of administrative changes and support accountability.
- Object IDs and User Principal Names help identify users when display names are unavailable.

## Screenshot Documentation

Additional lab screenshots and audit evidence are available in the [screenshots directory](screenshots/README.md).

All testing was performed within a personal lab environment using fictional test accounts.

## Related IAM Project

[Microsoft Entra ID – Joiner, Mover, Leaver Lab](https://github.com/chowell-IAM/Microsoft-Entra-ID-JML-Lab)

## Professional Development

CompTIA Security+ Certified

This project supports my continued professional development in Identity and Access Management, identity security, access governance, and cybersecurity operations.

## Project Status

Completed – Administrative role assignment, permission validation, privilege revocation, and audit log investigation.
