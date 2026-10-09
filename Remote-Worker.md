# Remote worker

A Windows machine with PowerShell 7 and the Exchange Online / Teams modules can run the
PowerShell actions for a SwissKnife that cannot — a Mac or Linux box without PowerShell, a
locked-down workstation, or a machine missing a module.

The action itself stays in the app: its preview, the typed confirmation, the run journal and the
audit entry. The worker only runs the PowerShell cmdlets, from the same allow-list the app uses.

## Set up the worker (Windows)

```
SwissKnifeGraph worker serve --pair
```

It prints its certificate fingerprint and a one-time **pairing code** (valid 10 minutes, one
client). Options:

| Flag | Default | Meaning |
| --- | --- | --- |
| `--listen` | `:8743` | address to listen on — restrict it (e.g. `10.0.0.5:8743`) and allow the port only from admin machines in the firewall |
| `--families` | `exo,teams` | module families it will run |
| `--pair` | off | open pairing and print a code |

`worker clients` lists the paired apps; `worker revoke <fingerprint>` unpairs one — a running
worker picks that up at the next call. Run the worker as an account that is allowed to start
PowerShell; it needs no admin rights in Microsoft 365 itself.

## Pair the app

**Settings → Remote worker**: enter the worker's address and the code, then **Pair**. Check that
the worker certificate shown matches the fingerprint the worker printed.

Once paired, opening Settings checks the worker: **Online** or **Not answering** (with the
reason), when it last answered, when it was paired, its version, and which modules it runs —
or which are enabled there but missing. **Settings → Capabilities** shows, per action, whether it
runs here or on the worker.

## Security

- **Pinned mutual TLS 1.3.** Each side has its own self-signed certificate. The code binds the two
  fingerprints each side saw during pairing (a machine in the middle cannot complete it); from then
  on an unpaired certificate fails the TLS handshake.
- **Tokens travel with each call** and live only in the worker's memory; they are dropped after 15
  idle minutes, on revoke and on shutdown. Exchange calls carry only an Exchange token.
- Each app and tenant gets **its own PowerShell processes** on the worker.
- The worker writes its own audit log (`worker` folder in its configuration directory); the app
  records every remote call too.
- Action-pack scripts never run on the worker.
