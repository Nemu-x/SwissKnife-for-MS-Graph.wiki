# Permissions

SwissKnife only does what your app registration is allowed to do. Grant **Application**
permissions for app-only mode (and **Grant admin consent**), or the matching **Delegated**
permissions for device-code mode. Add only what you use — the app can hide tabs you have no
access to (**Settings → Check access → Hide unavailable**).

## Core (start here)

Enough for the dashboard, users, groups, teams, files, and audit:

- `Organization.Read.All` — org info on connect
- `User.Read.All`
- `Directory.Read.All`
- `Group.ReadWrite.All`
- `Team.ReadWrite.All`
- `Files.ReadWrite.All`
- `Sites.ReadWrite.All`
- `AuditLog.Read.All`

## Full matrix (per feature)

| Feature | Microsoft Graph permission(s) |
| --- | --- |
| Connect / Dashboard | `Organization.Read.All`, `Directory.Read.All` |
| Users — read / snapshot | `User.Read.All` |
| Users — block, reset password, revoke sessions, create/update/delete, manager, usageLocation | `User.ReadWrite.All`, `Directory.ReadWrite.All` |
| Deleted users — list / restore | `User.DeleteRestore.All` (or `Directory.ReadWrite.All`) |
| Reset MFA / auth methods | `UserAuthenticationMethod.ReadWrite.All` |
| Admin roles — list / assign / remove | `RoleManagement.ReadWrite.Directory` |
| Licensing — SKUs, assign/remove | `Directory.Read.All`, `User.ReadWrite.All` |
| Groups — read, create, membership | `Group.ReadWrite.All`, `Directory.Read.All` |
| Teamify (group → team) | `Team.Create`, `Group.ReadWrite.All` |
| Teams & channels — read/manage | `Team.ReadWrite.All`, `Channel.Create`, `ChannelMember.ReadWrite.All`, `TeamMember.ReadWrite.All` |
| Chats — list, messages, members | `Chat.Read.All`, `Chat.ReadWrite.All`, `ChatMember.ReadWrite.All` |
| Mail — read / send as user | `Mail.Read`, `Mail.Send` |
| Calendar — read / create events | `Calendars.ReadWrite` |
| OneDrive / SharePoint — browse, up/download, delete, links, **Offboarding**, **Cleanup** | `Files.ReadWrite.All`, `Sites.ReadWrite.All` |
| Intune — devices, wipe/retire/lock | `DeviceManagementManagedDevices.Read.All`, `DeviceManagementManagedDevices.PrivilegedOperations.All` |
| Entra devices — enable/disable/delete | `Device.Read.All`, `Directory.ReadWrite.All` |
| BitLocker recovery keys | `BitlockerKey.Read.All` |
| App registrations — list + expiry | `Application.Read.All` |
| Usage reports (CSV) | `Reports.Read.All` |
| Service health / message center | `ServiceHealth.Read.All` |
| Audit — sign-in / directory logs | `AuditLog.Read.All` |
| Audit — Exchange message trace ("where did this email go?") | `ExchangeMessageTrace.Read.All` — plus a one-time tenant prerequisite: a service principal for Microsoft's *Transport Data Platform* app (`8bd644d1-64a1-4d4b-ae52-2e0cbf64e373`) must exist; the tile's **Enable message trace in this tenant** button creates it (or run `New-MgServicePrincipal -AppId 8bd644d1-64a1-4d4b-ae52-2e0cbf64e373`). Traces reach back 90 days, at most 10 days per query |
| Audit — enable message trace (one-time provisioning) | `Application.ReadWrite.All` only for that single click; `Application.Read.All` to check whether it is already enabled. Remove it afterwards if you do not otherwise need it |
| Playbooks (onboard/offboard) | union of the permissions for the steps you enable |
| Bulk / CSV runner | union of the permissions for the chosen operation (create users / licensing / groups) |
| Temporary Access Pass (TAP) | `UserAuthenticationMethod.ReadWrite.All` |
| Guest invitations (B2B) | `User.Invite.All` (or `Directory.ReadWrite.All`) |
| App secret rotation | `Application.ReadWrite.All` |
| Security review — CA policies + app consents | `Policy.Read.All`, `Application.Read.All` |
| Entra recommendations ("what Entra recommends fixing") | `DirectoryRecommendations.Read.All` — the API exists only under `/beta`; recommendation types tied to Identity Protection / Identity Secure Score appear only on **Entra ID P2** tenants |
| Tenant configuration snapshot & drift | `Policy.Read.All`, `RoleManagement.Read.Directory`, `Directory.Read.All`, `Application.Read.All` — all read-only; a section the app cannot read is skipped (marked in the snapshot), never fatal |
| Offboarding extras — auto-reply (OOF), mail forwarding rule, hide from GAL, calendar share, remove from all groups | `MailboxSettings.ReadWrite`, `Mail.ReadWrite`, `User.ReadWrite.All`, `Calendars.ReadWrite`, `GroupMember.ReadWrite.All` (covered by `Group.ReadWrite.All` if you already grant it) |
| Offboarding — remove MFA methods | `UserAuthenticationMethod.ReadWrite.All` |
| Offboarding — Intune retire / wipe per device | `DeviceManagementManagedDevices.PrivilegedOperations.All` |
| Offboarding — delete registered Entra devices | `Device.ReadWrite.All` |
| Offboarding — copy mailbox to another user (mailbox import/export APIs, GA May 2026) | `MailboxFolder.ReadWrite.All`, `MailboxItem.Read.All`, `MailboxItem.ImportExport.All` — application permissions; Exchange can scope them to specific mailboxes with RBAC for Applications (management scope), otherwise the app reaches every mailbox. Migration-grade, not a backup product; no PST. |
| Offboarding — shared-mailbox pre-flight check | `MailboxSettings.Read` (covered by `MailboxSettings.ReadWrite`) |
| Offboarding — Teams chat backup *(preview)* | `Chat.Read.All` — **protected API**: besides admin consent, Microsoft must approve your app id via [the request form](https://aka.ms/teamsgraph/requestaccess); until then Graph answers 403 |
| Raw Graph playground | whatever the request you send requires |

## Notes

- **Application vs Delegated:** app-only acts tenant-wide as the app; delegated (device code) acts
  as the signed-in user and is bounded by their own rights. Pick per your needs — see
  **[Connecting](Connecting)**.
- **Sign-in logs** (`AuditLog.Read.All`) also require **Entra ID P1/P2** on the tenant.
- After adding Application permissions you must click **Grant admin consent** — otherwise every call
  returns **403** (SwissKnife shows a hint telling you a permission is missing).
