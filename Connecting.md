# Connecting

Open the **Connect** tab. You need a **Tenant ID** and **Client ID** from your
[app registration](Azure-App-Registration); app-only mode also needs a **Client secret**.

## App-only (client credentials)

Acts as the application, tenant-wide, using the Application permissions you granted.

1. Pick **App-only (client secret)**.
2. Enter Tenant ID, Client ID, Client secret.
3. **Connect** — the app runs a self-test (`GET /organization`) and lands on the Dashboard.

Best for automation-style admin work where you act on any user/resource in the tenant.

## App-only (certificate)

Same as the client-secret mode, but signs in with a certificate — the way Microsoft documents
app-only **Exchange Online PowerShell**.

1. Pick **App-only (certificate)**.
2. Either **Choose a file** (an existing `.pfx` / `.pem`) and enter its password, or click
   **Generate a new certificate**: the app creates a self-signed certificate valid for two years,
   keeps the `.pfx` in its data folder and its password in your OS keychain (it is never shown).
3. Upload the `.cer` it reveals to the app registration: *Entra admin center → App registrations →
   your app → Certificates & secrets → Certificates → Upload certificate*.
4. **Save** or **Connect**.

Changing a profile's certificate file (or its sign-in mode) forgets the old password.

## Delegated (device code)

Acts as **you** (the signed-in admin), limited to your own rights.

1. Pick **Delegated (device code)** — no secret needed.
2. **Connect** — a code appears. Open <https://microsoft.com/devicelogin>, enter it, and sign in.
3. Once you approve, the app connects.

Requires *Allow public client flows = Yes* and Delegated permissions on the registration.
Best when you don't want the app to have standing tenant-wide access.

## Profiles

Tick **Remember this profile** to save it. Non-secret fields (name, tenant/client id, mode) are
stored in a small config file; the **client secret is stored only in your OS keychain**
(Windows Credential Manager / macOS Keychain / Linux Secret Service) — never in plain text.
Reconnect later with one click from the profile list.

### Partners (GDAP)

A delegated profile can name a **customer tenant** (id or domain) you manage through granular
delegated admin. Sign-in, Graph and Exchange then work in that customer's tenant; Exchange and
Security & Compliance PowerShell connect with `-DelegatedOrganization`. The app registration must
be multi-tenant and consented in the customer tenant.

> **Preview.** Built to Microsoft's documented GDAP flow but not yet verified on a live partner
> tenant. If it fails for you, please open an issue with the error text.

### Limits

A saved profile can be limited to reading, to non-destructive changes, or to members of chosen
groups — see **[Profile limits](Profile-Limits)**.

## Domain autocomplete (optional)

Tick **Load tenant domains** on connect to fetch your verified domains — UPN fields then offer
`name@yourdomain` suggestions as you type.

## Read-only mode

Before poking around a production tenant, enable **Settings → Read-only**. Every write and
destructive action is blocked until you turn it off — safe for exploring.
