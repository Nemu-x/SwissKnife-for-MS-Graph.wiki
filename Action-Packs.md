# Action packs

Action packs add your own actions to SwissKnife — written in PowerShell, shown as tiles on the
page you choose, with the same preview → apply flow as the built-in ones.

## Installing a pack

1. **Settings → Action packs → Open folder**, and copy the pack's folder there.
2. The pack appears in the list:
   - **Signed** — signed with a key you trust (the SwissKnife project key is built in). Ready.
   - **Not trusted** — read its scripts, then press *I reviewed it — trust this version*.
   - **Changed** — a file changed after you trusted it; review and trust again.
   - **Cannot load** — the reason is shown (manifest error, unknown signing key, …).
3. Its actions appear on their pages, marked *Pack: name*.

A signed pack can be turned off. Add an author's minisign public key under **Trusted signing
keys** to accept packs they sign.

## What a pack may do

Pack scripts are **full PowerShell** in an Exchange Online or Teams session signed in with your
connection — trust them like any admin script. SwissKnife adds guard rails:

- packs run in their **own PowerShell process**, apart from the built-in actions;
- **read-only mode** stops every pack run, previews and reads included, and every run is in the
  audit log;
- **profile limits** count a pack's "read" as a change, and a profile limited to groups runs no
  packs;
- a pack cannot skip or choose the confirmation of a destructive action.

## Writing a pack

See [`packs/README.md`](https://github.com/Nemu-x/SwissKnife-for-MS-Graph/tree/main/packs) and the
sample [`litigation-hold`](https://github.com/Nemu-x/SwissKnife-for-MS-Graph/tree/main/packs/litigation-hold)
pack. To sign one:

```
SwissKnifeGraph pack digest ./my-pack
minisign -Sm ./my-pack/pack.digest
```
