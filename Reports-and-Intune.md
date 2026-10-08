# Reports and Intune

Ready-made answers to the questions admins ask every week. Each report is a tile:
press **Show**, read the table, export it as CSV. Nothing in a report changes the tenant.

## Reports (Reports page)

| Report | What it answers | Permission(s) |
| --- | --- | --- |
| Inactive users | Who has not signed in for 30 / 90 / 180 days | `User.Read.All`, `AuditLog.Read.All` |
| License waste | Licensed accounts nobody uses | + `Organization.Read.All` |
| Guests | External accounts and when they last signed in | `User.Read.All`, `AuditLog.Read.All` |
| MFA status | Who has registered which methods, who has none | `AuditLog.Read.All`, `UserAuthenticationMethod.Read.All` |
| Privileged roles | Holders of admin roles, permanent or eligible | `RoleManagement.Read.Directory` |
| Mailbox sizes | Largest mailboxes and their item counts | `Reports.Read.All` |
| Mail forwarding | Mailboxes that forward mail outside | Exchange (see [PowerShell](PowerShell)) |

Sign-in dates need **Entra ID P1/P2**. When usage reports show hashed names, turn off
*Display concealed user names* in the Microsoft 365 admin center (Settings → Org settings → Reports).

### Across tenants

If you have saved several **app-only** profiles, a report tile shows **Across tenants**:
tick the profiles and press **Show**. The tenants are read one after another, every row gets
a *Tenant* column, and a tenant that could not answer is named under the table (the others
still answer). A long run can be cancelled; disconnecting stops it.

Reports that ask for a user or a group are not offered across tenants: the person you pick
exists in the connected tenant only.

## Intune explorer (Intune page)

| Tile | What it does | Permission(s) |
| --- | --- | --- |
| What is assigned to… | Every configuration, compliance policy and app that reaches a user or group, directly or through its groups | `DeviceManagementConfiguration.Read.All`, `DeviceManagementApps.Read.All` |
| Unassigned policies | Policies that reach nobody — candidates for clean-up | same |
| Setting conflicts | Devices where Intune reports conflicting settings | same |
| Assign a policy | Add or remove a group on a policy, with a preview first | `DeviceManagementConfiguration.ReadWrite.All` |

Assigning keeps every existing assignment exactly as it was, including assignment filters,
and re-reads the policy just before writing so a change made in the portal meanwhile is not
overwritten. A group that is excluded from the policy cannot be included by accident.
