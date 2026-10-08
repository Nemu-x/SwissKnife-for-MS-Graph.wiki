# PowerShell

Some Exchange (and, later, Teams and Security & Compliance) tasks exist only as PowerShell
cmdlets. SwissKnife runs them for you in **PowerShell 7** on the same computer, signed in with the
connected profile — you click the same tiles; the badge **Exchange PS** says which backend runs.

## Setup

1. Install **PowerShell 7.2 or later** — easiest from the app: **Settings → PowerShell → Install
   PowerShell 7**. The app takes the current version from Microsoft's release information,
   downloads the official package, checks it against the published SHA-256 (on Windows also its
   Microsoft signature) and runs the system installer, which asks for admin rights once:
   - **Windows** — the MSI, for all users, with Microsoft Update keeping it current;
   - **macOS** — the signed `.pkg`, with the system password prompt;
   - **Linux** — `snap install powershell` through the desktop's admin prompt when snap is there,
     otherwise the commands for your distribution with copy buttons.

   Prefer to do it yourself? The card links to Microsoft's install page.
2. Open **Settings → PowerShell** in the app and click **Install** next to
   **ExchangeOnlineManagement** (installs from the PowerShell Gallery for the current user).
3. Grant the Exchange permission and role — see **[Permissions](Permissions)**.

Tiles that need PowerShell stay visible and say what is missing until this is done.

## What runs through it

Full access, send as, convert to shared / back, forwarding, extra email addresses, room booking
behaviour, distribution-list membership, transport rules on/off — and send on behalf / folder
sharing when the REST Admin API is not available in the tenant.

## How it works (and what it never does)

- One PowerShell process per module, started on first use and signed in once; it signs in again
  before the access token expires, and stops when you disconnect.
- Only a fixed list of cmdlets can run; values you type are passed as parameters, never as code.
- The access token reaches PowerShell over its standard input only — not the command line or the
  environment.
- Every change is previewed first and recorded in the audit log and run history, like any other
  action.

If your organization enables PowerShell **Module Logging** by policy, Windows records cmdlet
parameters — including the token passed to `Connect-ExchangeOnline` — in the PowerShell event
log. That log is your organization's own audit trail; treat it accordingly.

## Platforms

Exchange Online and Teams PowerShell work on Windows, macOS and Linux. **Security & Compliance**
PowerShell (`Connect-IPPSSession`) is Windows-only in PowerShell 7; tasks that need it say so.
