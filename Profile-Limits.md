# Profile limits

A saved connection profile can carry **limits** — guard rails for a shared workstation or a
junior colleague. Open the profile list on the **Connect** page and press the shield icon.

## Allowed actions

| Setting | Effect |
| --- | --- |
| No limit | everything, destructive actions still need a typed confirmation |
| Read only | nothing may change, everywhere in the app |
| Changes, but nothing destructive | edits are allowed; deletions, purges, password resets, role assignments, new app secrets and bulk deletes are refused |
| Everything | same as no limit, stated explicitly |

## Group scope

Add one or more groups: the profile may then change **only members of those groups** (nested
groups count) and those groups themselves.

- A write that names a user or group is checked against the scope before it runs.
- A write that cannot be checked — a tenant-wide action such as a mail purge or a policy restore,
  a device, a SharePoint site, the raw Graph page — is **refused** while a scope is set.
- Offboarding checks every person it names (the leaver, forwarding target, backup target, new
  owner …) before anything changes. Onboarding must put the new user into an allowed group.
- The check uses Graph `checkMemberGroups`; the app needs `GroupMember.Read.All` (or
  `Directory.Read.All`). If the check itself fails, the write is refused and the reason is shown.

Groups are picked while connected **with that profile**, because group ids belong to its tenant.
Changing the profile's tenant clears its group scope.

## What limits are not

Limits narrow what **this app** does with that profile. They are not a security boundary
against the app registration: anyone who has its credentials can connect ad hoc without limits,
or use other tools. Use Entra roles and administrative units for real separation.

Limits of the profile you are connected with cannot be loosened from inside that session —
disconnect first. A connected limited profile shows **Limited profile** in the sidebar.
