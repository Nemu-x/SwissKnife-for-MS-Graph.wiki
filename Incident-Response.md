# Incident response

Tools for the day a phishing mail lands or an account is taken over. Every write is previewed
first and recorded in the audit log and run history.

## Find and delete a phishing email (Audit page)

Searches **every mailbox** by sender, optional subject and date, shows how many messages match
in how many mailboxes, then removes them.

- Runs on Microsoft Graph eDiscovery — works on Windows, macOS and Linux, app-only or delegated.
- The preview creates an eDiscovery case and search (it takes a minute or two). The case stays in
  **Microsoft Purview** as the record of the clean-up; a failed preview removes it again.
- To apply, retype the confirmation shown: the sender **and the number of messages**.
- **Recoverable** moves the messages to Recoverable Items (an admin can restore them).
  **Permanently** cannot be undone and needs the *Search And Purge* role.
- Microsoft removes at most **100 messages per mailbox per run**. A permanent purge repeats while
  the count keeps falling; items under a hold or retention policy stay and are reported.
- Guard rails: no wildcards or quotes; a whole domain needs a subject or date and may not be one of
  your own domains or a large free-mail provider; a colleague's address needs a subject or date;
  before every run the search is read back and must still hold exactly the previewed query.

Permissions: `eDiscovery.ReadWrite.All` (Graph) and the Purview role group **Organization
Management** (contains *Search And Purge*) for the app or the signed-in admin.

## Find suspicious inbox rules (Security page)

Scans one mailbox or all of them for rules that **forward mail outside** the company, **delete**
it, or **hide** it (move to Deleted Items / Junk / Archive and mark read) — the classic leftovers of
an account takeover. Needs `MailboxSettings.Read`, `Mail.ReadBasic.All`, `User.Read.All`.

## Block a sender or domain (Security page)

Adds the address or domain to the **Tenant Allow/Block List**. Refuses your own domains and big
free-mail providers. Exchange PowerShell — see [PowerShell](PowerShell).

## Quarantine (Security page)

List held messages (filter by recipient or sender) and release a false positive to its original
recipients. Exchange PowerShell.

## Report an email to Microsoft (Audit page)

Sends the newest message from a sender in someone's mailbox to Microsoft as phishing, spam,
malware or not junk. Needs `ThreatSubmission.ReadWrite.All`.

## Respond to a compromised account (Playbooks page)

One run, in this order:

1. **Block sign-in** and **sign out of every session** — always.
2. Optional: a new **temporary password** (shown once, never logged), **remove MFA methods**,
   **stop mailbox forwarding** (Exchange PowerShell), **turn off suspicious inbox rules**.
3. The **recent sign-ins** of the account are listed for review (needs `AuditLog.Read.All` and
   Entra ID P1/P2).

Unblock the account once the person has the new password and has registered MFA again.

CLI: `SwissKnifeGraph compromised ann@contoso.com --confirm ann@contoso.com --reset-password --reset-mfa --clear-forwarding --disable-rules`.
