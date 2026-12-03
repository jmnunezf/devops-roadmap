# Understanding Entra ID

Source: https://learn.microsoft.com/en-us/training/modules/understand-azure-active-directory

## Key Concepts

- AD DS can use LDAP queries to perform actions. Instead, Entra ID uses HTTP/HTTPS REST API. 
- AD DS use Kerberos for authentication. Entra ID uses HTTP protocols like SAML or OIDC.
- Entra ID doesn't have OU and GPOs for management.
- Microsoft Entra ID is primarily an identity solution designed for internet applications.
- Entra ID P1 offers:
  - Self-service group management, advanced security, 2FA, conditional access...
- Entra ID P2 also offers:
  - Entra ID protection and Entra ID Privileged Identity Management.

## Things to pay attention to

> [!IMPORTANT]
> The module notes that Microsoft Entra ID is not the same as deploying AD DS on Azure VMs. This might come up on the exam!