# Configuration as code

Snapshots record how the tenant is configured. Compare two of them, export one to a folder you
keep in git, put settings back from one, or let the app watch for drift.
Everything lives on the **Security** page.

## What a snapshot covers

Conditional Access policies and named locations, authentication methods policy, authorization
policy, directory roles, licenses, domains, groups, app registrations and service principals (no
secrets), Intune configuration and compliance policies with their assignments, Exchange
organization config and transport rules, Teams meeting policies.

Exchange and Teams sections are read through PowerShell (see [PowerShell](PowerShell)); when it is
not set up those sections are marked *skipped* and the rest is still captured.

## Export to a folder

Pick a snapshot, press **Export**, choose a folder. The app writes one JSON file per object
(`<snapshot>/<section>/<object>.json`) with stable ordering, so a commit shows exactly what changed.
Secret-looking values (client secret hints, passwords, Wi-Fi pre-shared keys, encrypted OMA-URI
values) are never written. Exporting the same snapshot again replaces the folder only once the
new copy is complete.

## Restore from a snapshot

**Restore from a snapshot** puts **Conditional Access policies** or **named locations** back as
they were. The preview lists, per object, which fields differ; a policy that was deleted is
recreated (it gets a new id). You confirm by typing `restore N`.

Safety rails:

- A snapshot is restored only into the **tenant it was taken in** (checked by directory id).
  Snapshots from older versions do not record it — take a new one.
- A policy that refers to a named location which was deleted and recreated is pointed at the
  new location by name. If the location cannot be found, the plan stops and tells you to restore
  the named locations first.
- An object deleted and recreated by hand under the same name is updated, not duplicated.

Needs `Policy.ReadWrite.ConditionalAccess` and `Policy.Read.All`.

## Drift watch

Pick a **baseline** snapshot and an interval (1, 6 or 24 hours). While the app is open and
connected, it compares the tenant with the baseline in the background — without adding snapshots
to the list — and alerts once per new difference: a message in the app and, if you tick it, a
card in your Teams channel (see [Teams Notifications](Teams-Notifications)).
**Check now** runs a comparison immediately. A section that briefly cannot be read does not
raise a new alert.
