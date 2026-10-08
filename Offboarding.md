# Offboarding

**Playbooks → Offboard a leaver** chains the individual actions (block, revoke,
back up, strip access…) into one reviewed run with a typed confirmation, a live
step list you can leave and come back to, and a report in Run history.
Ctrl+K: "offboard", "leaver", "увольнение".

This page describes the recommended flow, what every option does, and the
Graph limits you will meet on the way. Permissions per step are in
[Permissions](Permissions).

## The blessed flow: two runs

Graph has **no API to convert a mailbox to shared**. That one step has to be
done by hand in the Exchange admin center, and it has to happen *before* the
licenses go, because an unlicensed user mailbox is deleted after about 30 days.
So the playbook is designed to run twice, with the manual step in between. Two
built-in presets do exactly that:

1. **Run 1 — preset "Phase 1 — everything except licenses"**
   Block sign-in, revoke sessions, remove MFA methods, auto-reply, forwarding,
   hide from GAL, calendar share, hand over ownership, cancel meetings, remove
   from groups, devices, OneDrive backup. The mailbox is still licensed and
   intact.
2. **By hand — convert the mailbox to shared**
   Exchange admin center → Recipients → Mailboxes → the user → *Convert to
   shared mailbox*. (Or `Set-Mailbox -Type Shared` in Exchange Online
   PowerShell.) A shared mailbox under 50 GB needs no license; the mail, the
   auto-reply and the forwarding rule survive.
3. **Run 2 — preset "Phase 2 — licenses only"**
   Before removing anything the playbook runs a **Check mailbox type** step and
   warns loudly if the mailbox is still a user mailbox. Then it removes every
   license. Tick **Delete user** here only if you have decided you do not need
   the shared mailbox or the OneDrive — deleting the account takes both with it.

Anything you saved as your own preset (**Save current options as…**) works the
same way; the two built-in ones are just the phases above.

## What each option does

Names below are the labels on the form.

### Identity

| Option | What happens | Notes |
| --- | --- | --- |
| **Block sign-in** | `accountEnabled = false`. | Existing tokens keep working until they expire — hence the next option. |
| **Revoke sessions** | `revokeSignInSessions`: every refresh token and session cookie is invalidated; clients must re-authenticate, which the block now prevents. | Access tokens already issued can live up to ~1 hour. |
| **Remove MFA methods (phones, Authenticator, FIDO keys)** | Lists the user's authentication methods and deletes them one by one (phone, Authenticator app, FIDO2 key, software OATH, email, Temporary Access Pass); one report step per method. | The password method cannot be deleted through Graph and is skipped. |

### Mailbox

| Option | What happens | Notes |
| --- | --- | --- |
| **Set auto-reply (out of office)** | Patches `mailboxSettings.automaticRepliesSetting` to *always enabled*, same text for internal and external senders. Leave the text empty for a default "no longer with the organization" message. | Needs `MailboxSettings.ReadWrite`. |
| **Forward mail to (inbox rule)** | Creates a server-side **inbox rule** "Offboarding: forward to …" that forwards every incoming message to the address you give. | Graph cannot set Exchange mailbox-level forwarding (`ForwardingSmtpAddress`); an inbox rule is the Graph-native equivalent and keeps working after the sign-in block. **A 403 on this step means `Mail.ReadWrite` (Application) is missing** — the auto-reply step uses a different permission, so one can succeed while the other fails. Also check that your tenant's outbound spam policy allows automatic forwarding if the target is external. |
| **Hide from address lists (GAL)** | Sets `showInAddressList = false` on the user. | **Does not work for AD-synced users.** In a hybrid tenant the attribute is mastered on-premises; Graph answers with an error, and the change must be made in on-prem AD (`msExchHideFromAddressLists`) and synced. The playbook reports the step as failed with Graph's message. |
| **Share calendar with (read-only)** | Adds a `calendarPermissions` entry with the *read* role for the person you name, so a manager can see the leaver's appointments. | Needs `Calendars.ReadWrite`. |
| **Convert the mailbox to shared** | Turns the user mailbox into a **shared mailbox** (Exchange `Set-Mailbox -Type Shared`), so the mail survives when the licenses go. Runs before *Remove licenses*; when it succeeds, the Graph mailbox-type pre-flight is skipped (Graph reports the new type only after a delay). | Exchange PowerShell — see [PowerShell](PowerShell). A shared mailbox needs no license up to 50 GB. Part of the **phase 2** preset. |
| **Give full mailbox access to** | Grants **FullAccess** on the leaver's mailbox to the person you name (usually the manager); it appears in their Outlook by itself (auto-mapping). | Exchange PowerShell. |
| **Cancel the meetings they organise** | Finds future events **where the leaver is the organiser** (including recurring series whose master started in the past) and cancels them, so the attendees get a cancellation. Meetings they merely attend are left alone — those belong to somebody else. | Needs `Calendars.ReadWrite`. Opt-in. |

### Access

| Option | What happens | Notes |
| --- | --- | --- |
| **Remove from all groups** | Removes the user from every group they are a member of; one report step per group. | **Dynamic** groups and **Exchange-managed** groups (distribution lists, mail-enabled security groups) cannot be modified through Graph. They are reported as failed steps with the reason — remove the member in the Exchange admin center. |
| **Hand their groups and teams over to** | For every group or team the leaver **owns**, adds the named person as owner first, then removes the leaver as owner. Empty = leave ownership alone. | Needs `Group.ReadWrite.All`. Prevents ownerless teams, which nobody can administer later. Runs before "Remove from all groups". |
| **Remove all licenses** | Removes every directly assigned license. Preceded by the **Check mailbox type** pre-flight. | Group-based licenses are not touched — remove the user from the licensing group instead. See the warning shown next to the checkbox: without a license the mailbox is permanently deleted after ~30 days. |

### Devices

| Option | What happens | Notes |
| --- | --- | --- |
| **Intune-managed devices → Do nothing** | Default. | |
| **Intune-managed devices → Retire — remove company data, keep personal** | `retire` on every Intune device the user is the primary user of. Company apps, profiles and data are removed; personal data stays. | Needs `DeviceManagementManagedDevices.PrivilegedOperations.All`. |
| **Intune-managed devices → Wipe — factory reset (irreversible)** | `wipe` on every enrolled device. Everything on the device is destroyed. | The form shows a red warning as soon as you pick it. |
| **Delete registered Entra devices** | Deletes the user's registered/joined device objects from Entra so they do not linger in the directory. | Needs `Device.ReadWrite.All`. Do this *after* retire/wipe — Intune needs the Entra object to reach the device. |

### Data

| Option | What happens | Notes |
| --- | --- | --- |
| **Backup OneDrive to (UPN)** / **Backup folder (default: user UPN)** | Copies the leaver's entire OneDrive into a folder inside the target user's OneDrive. The copy is **server-side**: Graph copies items inside the service, bytes never transit your machine, folders copy recursively in one operation. If a server-side copy is refused for an item the app falls back to a streamed local copy for that item and says so in the log. The copy is cancellable, survives navigation, and can be **resumed** from Run history after a restart. | Needs `Files.ReadWrite.All`. The standalone **Offboarding** page has the same copy plus a preview ("how much data does this person have?") and an auto-picked backup pool by free space. |
| **Also backup Teams chats (needs Microsoft-approved Chat.Read.All)** | Exports the leaver's 1:1 and group chats as files next to the OneDrive backup. | `Chat.Read.All` (Application) is a **protected API**: admin consent is not enough, Microsoft must approve your app id through the [request form](https://aka.ms/teamsgraph/requestaccess). Until then Graph answers 403 and the step fails. Requires a backup target to be filled in. |

### The end

| Option | What happens | Notes |
| --- | --- | --- |
| **Delete user (irreversible)** | Deletes the account. | Also deletes the mailbox (shared too) and the OneDrive. Recoverable for 30 days from Users → *Restore a deleted user*, after which it is gone. Usually left unticked until the retention you agreed with HR has passed. |

## Copy mailbox to another user (new)

Available as a standalone tile on the **Offboarding** page and as the **Mailbox copy** section of the offboarding playbook (fields *Copy mailbox to (UPN)*, *Folder in the target mailbox*, *Also copy contacts*, *Also copy calendar items*, plus **Preview scope**).

What it does: the leaver's mail folders (and optionally contacts and calendar folders) are recreated under one folder in the target user's mailbox (default `Archive - <name>`), and every item is exported from the source and imported into the target through the Microsoft Graph **mailbox import/export APIs** (GA May 2026). Items keep headers, attachments and read state. Junk, Deleted Items, search folders and tasks/notes are never copied; the preview says how many were left out. The copy is additive, cancellable, and reports failed items individually.

In the playbook the step runs right after the OneDrive backup and **before** *Remove all licenses* and *Delete user* — without a license the mailbox is gone in ~30 days, with the account at once.

What it is not: a backup product (Microsoft positions these APIs for migration) and not a PST export. It does not replace converting the mailbox to shared; it is the option for "hand the mail to the manager and let the mailbox go".

Permissions: `MailboxFolder.ReadWrite.All`, `MailboxItem.Read.All`, `MailboxItem.ImportExport.All` (application permissions). Consented tenant-wide they reach every mailbox. To limit the app to specific mailboxes, assign the equivalent *Exchange RBAC for Applications* role with a management scope instead of the tenant-wide consent: RBAC assignments add to Entra consents, they do not narrow them.

## Reading the report

Every step is listed live as it runs and kept in **Run history** afterwards. A
failed step shows Graph's error message; on a 403 the app adds the exact
permission to grant ("Missing permission: grant Mail.ReadWrite (Application) in
Entra → App registrations → API permissions → Grant admin consent"). Steps are
independent: a failed forwarding rule does not stop the group removals.

If [Teams notifications](Teams-Notifications) are configured, a summary card
with the failed steps in red is posted to your channel when the run finishes.

## Checklist

- [ ] Run 1 with **Phase 1 — everything except licenses** (add forwarding,
      calendar share, ownership transfer as your policy requires)
- [ ] Convert the mailbox to shared in the Exchange admin center
- [ ] Run 2 with **Phase 2 — licenses only**; confirm the mailbox-type
      pre-flight step says *shared*
- [ ] After the retention period: **Delete user** (or leave the shared mailbox)
