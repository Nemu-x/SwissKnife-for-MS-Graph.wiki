# Action packs

Action packs add to SwissKnife's catalog without rebuilding the app. A pack can hold two kinds
of things:

- **Workflows** — chains of the app's own actions (no code): for example *compromised user* =
  block sign-in → revoke sessions → reset MFA → disable suspicious inbox rules. One combined
  preview, one confirmation, the steps run in order.
- **Script actions** — PowerShell scripts shown as tiles on the page you choose, with the same
  preview → apply flow as the built-in actions.

## Action Hub

**Settings → Action packs → Action Hub** lists community packs from
[SwissKnife-Action-Hub](https://github.com/Nemu-x/SwissKnife-Action-Hub), by category
(security, Exchange, HR, Teams, Intune, reports). *Install* downloads the pack and checks that
its files match the catalog's digest; *Update* appears when the hub has a newer version.

An installed pack is treated like any other pack: it runs only when it is signed by a key you
trust or you review and trust it. The *Signature included* badge in the catalog is informational
— the signature itself is checked after install. The hub address can be changed (for an
internal catalog); a non-default hub is flagged.

## Installing a pack by hand

1. **Settings → Action packs → Open folder**, and copy the pack's folder there.
2. The pack appears in the list:
   - **Signed** — signed with a key you trust (the SwissKnife project key is built in). Ready.
   - **Not trusted** — read its files, then press *I reviewed it — trust this version*.
   - **Changed** — a file changed after you trusted it; review and trust again.
   - **Cannot load** — the reason is shown (manifest error, unknown signing key, …).
3. Its actions and workflows appear on their pages, marked *Pack: name*.

A pack can be turned off. Add an author's minisign public key under **Trusted signing keys** to
accept packs they sign.

## What a pack may do

**Workflows** only call built-in actions: no scripts, no read actions, no on-prem AD steps, no
secret inputs. Each step keeps its own permissions, profile limits and read-only check, and a
destructive step's confirmation is the workflow's own confirmation field — a workflow cannot
skip or choose it. The preview shows the changes grouped by step; a failing step stops the run
unless the step says `onError: continue`.

**Pack scripts** are **full PowerShell** in an Exchange Online or Teams session signed in with
your connection — trust them like any admin script. SwissKnife adds guard rails:

- scripts run in their **own PowerShell process**, apart from the built-in actions;
- **read-only mode** stops every script run, previews and reads included, and every run is in
  the audit log;
- **profile limits** count a script's "read" as a change, and a profile limited to groups runs
  no script packs;
- a pack cannot skip or choose the confirmation of a destructive action.

## Writing a pack

See [`packs/README.md`](https://github.com/Nemu-x/SwissKnife-for-MS-Graph/tree/main/packs) and the
samples [`security-basics`](https://github.com/Nemu-x/SwissKnife-for-MS-Graph/tree/main/packs/security-basics)
(workflows) and [`litigation-hold`](https://github.com/Nemu-x/SwissKnife-for-MS-Graph/tree/main/packs/litigation-hold)
(script). To sign one:

```
SwissKnifeGraph pack digest ./my-pack
minisign -Sm ./my-pack/pack.digest
```

To publish to the Action Hub, open a pull request there (see its CONTRIBUTING); hub maintainers
rebuild the catalog with `SwissKnifeGraph pack index <hub folder>`.
