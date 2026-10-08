# On-premises Active Directory

The **On-prem AD** page works with your domain controllers over LDAP — no tenant connection
needed, so hybrid admins can use both side by side.

It is off by default: turn it on under **Settings → What you manage** (or the link on the Connect
page). An on-prem-only setup can switch Microsoft 365 off there — the app then starts on this page
and hides the tenant pages.

## Connecting

Open **Directory connection** and add a connection:

| Field | Notes |
| --- | --- |
| Domain controller | Host name as in its certificate (`dc01.corp.example`). An IP only works if the certificate lists it. |
| Encryption | **LDAPS** (636) or **StartTLS** (389). *None* is for labs only: the bind password crosses the network in clear text and password resets are off. |
| Base DN | Where searches start, e.g. `DC=corp,DC=example` or an OU. |
| Service account | A DN or `user@domain`. Delegate it only the rights the actions need on the OUs it manages. |
| Password | Stored in the OS keychain, never in a file. |
| Domain CA certificate | Optional PEM file, if this computer does not trust the DC's certificate. |

Connections are saved in `onprem.json` next to the other app settings; the password stays in
the keychain. Kerberos sign-in is not supported.

## Actions

| Action | What it does |
| --- | --- |
| Find an AD user | Search by name, account, UPN or mail; shows enabled / locked and last sign-in. |
| Disable or enable | Sets only the account-disabled flag. If someone changed the account meanwhile, the write fails rather than overwriting it. |
| Unlock | Clears a lockout. An expired lockout can still show until the user signs in. |
| Reset a password | Encrypted connections only. Optionally *change at next sign-in* (refused for accounts whose password never expires). The password is never shown again, kept in a preview, or written to the journal or audit log. |
| Group membership | Direct membership in a security or distribution group; works for groups of any size. The primary group (Domain Users) cannot be changed here. |

Every change is previewed first; a password reset needs the account name typed to confirm.
Synced users receive a new password in the cloud at the next password hash sync.

## Safety

- **Settings → Read-only** blocks AD writes too.
- [Profile limits](Profile-Limits) belong to tenant profiles and do not apply to the directory —
  restrict the service account's rights in AD instead.
- Audit entries name the directory connection.
