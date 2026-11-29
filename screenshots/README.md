# Lab Screenshots and Audit Evidence

This directory contains screenshots documenting the Microsoft Entra ID Role-Based Access Control (RBAC) and Least Privilege lab conducted on November 28–29, 2026.

## Screenshot Inventory

| Screenshot | Description |
|---|---|
| 01-Password-Administrator-Assignment.png | Assignment of the Password Administrator role to Alex Morgan. |
| 02-Password-Reset-Success.png | Successful password reset performed on Taylor Reed's account. |
| 03-User-Creation-Restricted.png | Verification that Alex cannot create internal users through the Entra portal. |
| 04-Password-Administrator-Removal.png | Procedure for removing the Password Administrator role. |
| 05-No-Administrative-Roles.png | Confirmation that Alex has no assigned directory roles. |
| 06-Password-Reset-Denied.png | Verification that password reset privileges are restricted following role removal. |
| 07-Audit-Role-Assignment.png | Successful role assignment audit event. |
| 08-Audit-Role-Assignment-Modified-Properties.png | Detailed audit evidence identifying the assigned administrative role. |
| 09-Audit-Role-Removal-Modified-Properties.png | Detailed audit evidence showing the removal of the administrative role. |
| 10-Audit-Role-Removal-Success.png | Confirmation of successful role removal in the audit logs. |
| 11-Audit-Password-Reset-Success.png | Successful password reset audit event. |
| 12-Audit-Password-Reset-Initiated-By.png | Audit evidence identifying Alex Morgan as the initiating user. |
| 13-Audit-Password-Reset-Target.png | Audit evidence identifying Taylor Reed as the affected account. |

## Security Concepts Demonstrated

- Role-Based Access Control (RBAC)
- Principle of Least Privilege
- Administrative Role Management
- Positive and Negative Permission Testing
- Privilege Revocation
- Multi-Factor Authentication (MFA)
- Audit Log Analysis
- Accountability and Traceability

## Privacy and Security

All activities were conducted within a personal Microsoft Entra ID lab environment using fictional test accounts.

Passwords, IP addresses, tenant-specific information, and sensitive identifiers are to be redacted before screenshots are published.

## Validation Summary

The lab demonstrates that administrative permissions can be granted based on business requirements, tested for effectiveness, removed when no longer required, and verified through audit evidence and permission testing.
