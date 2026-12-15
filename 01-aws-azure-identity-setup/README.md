# AWS and Azure Identity Setup

Set up new AWS and Azure accounts the way an administrator should on day one: lock down the root account, create separate identities for people and for automation, and require MFA for human access.

## Objectives

- Secure the AWS root user with MFA and stop using it for daily work
- Create a console-only administrative IAM user with MFA
- Create a programmatic-only automation user ("Otto") for scripts and the AWS CLI
- Activate an Azure for Students subscription

## What I built

| Identity | Access type | Policy | MFA |
|----------|-------------|--------|-----|
| Root user | Console (emergency only) | Full account | Yes |
| Admin IAM user | Console only, no access keys | AdministratorAccess | Yes |
| Otto | Programmatic only, no console password | AdministratorAccess (lab scope) | N/A |

## Steps

1. **Root MFA:** Account menu > Security credentials > Assign MFA device > Authenticator app.
2. **Admin user:** IAM > Users > Create user > console access with a forced password reset > attach `AdministratorAccess` directly > no access keys.
3. **Admin MFA:** signed in as the admin user > Security credentials > Assign MFA device.
4. **Otto:** IAM > Users > Create user with console access unchecked > attach `AdministratorAccess` > Security credentials > Create access key (CLI use case) > download the .csv once and store it securely.
5. **Azure:** activated Azure for Students with a school account (no credit card) and confirmed the credit balance on the Education overview page.

## Screenshots

| Root MFA | Admin permissions |
|---|---|
| ![Root MFA](screenshots/iam-01-root-mfa.png) | ![Admin permissions](screenshots/iam-02-admin-permissions.png) |

| Admin MFA | Otto permissions |
|---|---|
| ![Admin MFA](screenshots/iam-03-admin-mfa.png) | ![Otto permissions](screenshots/iam-04-otto-permissions.png) |

![Azure for Students overview](screenshots/iam-05-azure-students-overview.png)

## Security practices applied

- **Least privilege by credential type:** the admin has a password but no keys, and Otto has keys but no password, so each identity can only be used the way it was meant to be.
- **MFA on every human login** (NIST SP 800-53 IA-2).
- **Root user reserved for emergencies.**
- **Access keys** downloaded once, never committed to code, and meant to be rotated.

## Lessons learned

- In production, Otto would get a narrow custom policy instead of `AdministratorAccess` (NIST SP 800-53 AC-6).
- I lost access to an authenticator app during the course and recovered the root user through AWS's alternate-factor sign-in (email plus phone verification). Since then I keep MFA recovery options documented and register more than one MFA device per identity.
- AWS's new sign-up flow ("projects" with a Builder ID) creates accounts without a root user or console IAM users. Labs that need traditional IAM require the advanced sign-up.
