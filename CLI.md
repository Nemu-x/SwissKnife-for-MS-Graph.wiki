# Command line (headless mode)

The same `SwissKnifeGraph` binary that opens the GUI also works as a command-line
tool: start it **with arguments** and it never opens a window. It runs the same Go
services the GUI uses (same Graph client, same paging and 429 handling, same
read-only guard, same audit log and run journal), so anything you do here shows up
in the app's Audit and Journal pages too.

Use it for quick lookups from a terminal, for scripts and scheduled tasks, and for
reproducible offboarding runs.

```
SwissKnifeGraph [global flags] <command> [args] [flags]
```

Flags may come before or after the command (`get /me --top 5` and `--json get /me`
both work). Output is English only.

## Connecting

Tenant commands connect with a **saved profile**. Create it once in the GUI
(**Connect** tab, tick *Remember this profile*) — see [Connecting](Connecting). The
client secret stays in the OS keychain; the CLI reads it from there exactly like the
GUI does. Nothing is stored by the CLI itself.

- `--profile <id|name>` picks the profile (name match is case-insensitive).
- With exactly one saved profile the flag is optional.
- Device-code profiles work too: the sign-in URL and code are printed to stderr.

## Commands

| Command | What it does |
|---|---|
| `help [command]` | usage, or one command's flags |
| `version` | application version |
| `profiles` | saved profiles: id, name, tenant, mode |
| `get <graph path> [--top N] [--all]` | raw Graph GET, prints the JSON response; `--all` follows `@odata.nextLink` and prints `{"value": [...]}` |
| `user <upn>` | user snapshot: profile, group membership, licenses |
| `signins <upn> [--days 7] [--failed] [--top 50]` | sign-in log for one user |
| `offboard <upn> --confirm <upn> [actions...]` | offboarding playbook (destructive) |
| `compromised <upn> --confirm <upn> [--reset-password] [--reset-mfa] [--clear-forwarding] [--disable-rules]` | compromised-account response: block sign-in and revoke sessions, then the chosen clean-up; prints a temporary password once |
| `action list` | every catalog action: id, danger level, fields, and whether it can run now (and on which backend) |
| `action <id> field=value ... [--apply] [--confirm <target>]` | preview a catalog action (what would change); `--apply` makes the change, `--confirm` repeats the target of a destructive action |

Global flags:

| Flag | Meaning |
|---|---|
| `--profile <id\|name>` | saved profile to connect with |
| `--json` | machine-readable output: compact JSON on one line (default is a human table / indented JSON) |
| `--read-only` | block every write, like the GUI toggle — the command fails with exit 1 if it would write |

### Offboard actions

`offboard` does nothing unless you pass at least one action. `--confirm` must repeat
the UPN exactly (the same typed confirmation the GUI asks for).

| Flag | Step |
|---|---|
| `--block` | block sign-in |
| `--revoke` | revoke sessions |
| `--oof "<text>"` | set an automatic reply |
| `--forward <upn>` | forward incoming mail (inbox rule) |
| `--hide-gal` | hide from address lists |
| `--share-calendar <upn>` | share the calendar (read) |
| `--remove-groups` | remove from all groups |
| `--convert-shared` | convert the mailbox to a shared mailbox before licenses go (Exchange PowerShell) |
| `--full-access <upn>` | give this person full access to the mailbox |
| `--remove-licenses` | remove all licenses |
| `--backup-to <upn>` / `--backup-folder <name>` / `--backup-chats` | copy OneDrive (and optionally Teams chats) to another user's drive, server-side |
| `--intune retire\|wipe` | retire or wipe the user's Intune devices |
| `--remove-mfa` | remove registered MFA methods |
| `--delete-devices` | delete registered Entra devices |
| `--transfer-ownership <upn>` | make someone else owner of the leaver's groups and teams |
| `--cancel-events` | cancel meetings the leaver organised from now on |
| `--delete` | delete the account (runs last) |

Completed steps stream to **stderr** as they finish (`[ok  ] Block sign-in — …`,
`[FAIL] Revoke sessions — …: <Graph error> (<permission hint>)`); the final summary,
or the full result with `--json`, goes to **stdout**. Any failed step makes the exit
code 1, so a script can stop there.

## Exit codes

| Code | Meaning |
|---|---|
| 0 | ok |
| 1 | the command failed (Graph error, connection failure, a failed offboarding step, read-only block) |
| 2 | usage error (unknown command or flag, missing argument, ambiguous profile, `--confirm` mismatch) |

## Examples

```powershell
# Who is signed in as the app?  (first GET also validates the token)
SwissKnifeGraph get /organization

# All users, following every page, into PowerShell objects
SwissKnifeGraph get '/users?$select=id,displayName,userPrincipalName' --all --json |
  ConvertFrom-Json | Select-Object -ExpandProperty value | Format-Table

# Why can't Alice sign in?
SwissKnifeGraph signins alice@contoso.com --failed --days 3

# Full picture of one account
SwissKnifeGraph user alice@contoso.com

# Offboarding, phase 1 (reversible): block, revoke, hide, auto-reply, forward
SwissKnifeGraph offboard alice@contoso.com --confirm alice@contoso.com `
  --block --revoke --hide-gal --oof "Alice has left Contoso." --forward manager@contoso.com

# Offboarding, phase 2 (after the retention period)
SwissKnifeGraph offboard alice@contoso.com --confirm alice@contoso.com `
  --remove-groups --remove-licenses --backup-to archive@contoso.com --transfer-ownership manager@contoso.com --delete
if ($LASTEXITCODE -ne 0) { Write-Warning "some steps failed — see the Journal page" }
```

Bash / macOS / Linux use the same syntax with `\` line continuation.

## Windows notes

The executable is a **GUI-subsystem** program (no console of its own). When you start
it with arguments from `cmd.exe` or PowerShell it attaches to *that* console, so
`SwissKnifeGraph.exe get /me` prints into the terminal you typed it in. Two
consequences of the GUI subsystem:

- The shell does **not wait** for a GUI program unless its output is captured.
  Interactive use therefore works best through a pipe, which also makes the shell
  wait: `SwissKnifeGraph.exe get /me | Out-Host` (PowerShell) or
  `SwissKnifeGraph.exe get /me | more` (cmd). Piping into `ConvertFrom-Json`,
  redirecting to a file (`> out.json`) and `Start-Process -Wait -NoNewWindow` all
  wait as expected.
- The exe is installed under `%LOCALAPPDATA%\Programs\Nemu-x\SwissKnifeGraph` (or the
  per-machine `Program Files` path); add that folder to `PATH` or call it by full path.

Redirected output is preserved: when stdout is a file or a pipe the CLI writes there,
not to the console, so `--json` output stays clean.
