# Sign-in and sign-up sequences: Account Vault, Accounts, Dashboard

Draft · proposal for review, not built. Two options:

- **Option A:** the Account Vault (`passport.pubky.app`) runs the sign-in pop-up: sign-in, Homegate, the key and approvals.
- **Option B:** Accounts (`accounts.pubky.app`) runs the sign-in screen and Homegate. The Vault keeps the key, Google and Apple, the Ring QR and approvals.

Box-and-arrow overviews: [Option A](charts/compare-a.png), [Option B](charts/compare-b.png). In both, **Accounts sets up and edits the profile**. The Dashboard (`dashboard.pubky.app`) signs suite apps in with parent and child grants.

Calls below come from Passport `main` (SDK 0.18.0), Homegate `master`, pubky-core `main` (delegated grants, not released yet) and `@pubky/passport-auth` (PR #294). Anything marked **(proposed)** doesn't exist yet.

## Grants: who holds what

- **External app:** a direct grant (`pubky-grant`) with the caps it asked for. Signed by the key in the Vault or in Ring.
- **Dashboard:** a parent grant (`pubky-parent-grant`, `/pub/:rw,/priv/:rw`). It can't open a storage session itself; it only signs child grants.
- **Suite app:** a child grant (`pubky-child-grant`) from the Dashboard, exchanged for its own session.
- **Accounts:** needs its own grant to write the profile and to manage files.
  - **Suite apps:** a child grant from the Dashboard. No extra approval.
  - **External apps, key in the browser:** a direct grant the Vault signs without a click (signing rule: client `accounts.pubky.app`, caps within `/pub/:rw,/priv/:rw`).
  - **External apps, key in Ring:** a direct grant Ring has to approve, so a second approval. This happens once per pubky: Accounts keeps its session and doesn't ask again for the next app.

**So, two grants every time?** Yes, for a new user: the app's grant plus Accounts' grant. The user only notices the second one with Ring and an external app, and only the first time. Ways to get to one Ring approval for external apps too (open):
1. Accounts asks Ring for a parent grant once, then signs child grants for itself. This needs a parent grant held by Accounts, which the split was meant to avoid.
2. The app writes the profile itself with its own grant. This means asking for profile caps and building its own profile screen, which the plan was meant to avoid.
3. Skip the profile for Ring users of external apps and ask for it the next time they open Accounts.

## Profile

- **Path:** `/pub/social/v1/profile.json` (pubky-social-specs 1.0, used by pubky.app `dev`). Live pubky.app reads `/pub/pubky.app/profile.json` (0.x).
- **Exists?** Anyone can check: `GET https://<homeserver>/pub/social/v1/profile.json`. No login needed, because `/pub/` is public. If it exists, the profile step doesn't show.
- **Required:** with `profile=required`, there's no skip, and the app only gets its grant after the profile exists.

## What passes between sites

- **App → Vault:** `passport.pubky.app/authorize#d=<pubkyauth URL>`. It's in the fragment, so the Passport host never receives it. The pubkyauth URL is `pubkyauth://signin_grant?caps=…&relay=…&secret=…&cid=…&cpk=…&af=v1&epk=…` (+ `spk` to pin an identity).
- **Vault → App:** the signed grant, encrypted to the app's `epk`, posted to the HTTP relay on channel `hash(secret)`. A postMessage to the opener says the pop-up is done; it carries no token.
- **App → Dashboard:** `dashboard.pubky.app/authorize?cid=<app callback>&caps=…&cpk=…&epk=…&state=…` (SDK `startRedirectAuthFlow`).
- **Dashboard → Vault:** `passport.pubky.app/authorize#d=pubkyauth://parent_grant?caps=…&relay=…&cid=…&cpk=…&epk=…`.
- **Dashboard → App or Accounts:** `<callback>#approval=<HPKE-encrypted child approval>&state=…`. Fragment only.
- **Vault ↔ Accounts:** the bridge, a hidden Vault page that only Accounts may frame. Messages go over a `MessageChannel`: public keys, Accounts' signed grant, storage use, the grant list. Never the key, recovery phrase, wrapping key or Google/Apple tokens.
- **Option B only, Accounts → Vault:** the sign-up contract `{ signupCode, homeserverPubky, homegate, request }` is stored through the bridge. The pop-up then goes to `passport.pubky.app/continue#h=<handoff id>`, so the code never sits in a URL.

## Who sees what (privacy)

Every call below runs from the user's browser straight to the service. Passport and Accounts are static pages; their hosts only see page loads (IP address, browser, time) and nothing about which provider or pubky.

- **Google:** the authorize pop-up, `openidconnect.googleapis.com/v1/userinfo` and Drive `appDataFolder` are called from the browser. The tokens come back in the URL fragment of the pop-up (`redirect_uri` = Passport origin), which is never sent to a server.
- **Apple:** the authorize pop-up answers by postMessage (`response_mode=web_message`). CloudKit (`api.apple-cloudkit.com`) is called from the browser. The iCloud session only lives in the page's memory.
- **Homegate:** SMS, Lightning, IP, Google and Apple checks are called from the browser. Homegate sees what each method needs (phone number, Lightning payment, IP, the Google or Apple ID token).
- **Homeserver, relay, pkarr:** called from the browser or Ring.
- **The one server call today:** `POST passport.pubky.app/api/wrapping-key/{google|apple}` with the ID token. That token holds the account ID and, with the scopes Passport asks for, email and name. So **today the Passport host can see who signs in with Google or Apple.** The log calls I checked use fixed codes, not tokens.
  - **The plan:** move the wrapping key into Homegate's Google and Apple modules (proposed), keeping the same derivation so existing backups still open. Then the Passport host sees nothing. The Homegate operator sees the ID token at sign-up and at each restore.
  - **For any-Homegate:** bind each token to one Homegate with a challenge in the `nonce`, so one Homegate can't replay it to another.
- **Nobody gets file access from a server:** Drive and iCloud access tokens never leave the browser. The CloudKit "URL Redirect" mode, which would send the iCloud token to a server, is rejected.

---

## A1 · Option A · External app, new user, Google, key in the browser

```mermaid
sequenceDiagram
  autonumber
  participant App as External app
  participant R as HTTP relay
  participant V as Account Vault (passport.pubky.app)
  participant G as Google
  participant HG as Homegate
  participant HS as Homeserver
  participant Acc as Accounts (accounts.pubky.app)
  App->>R: subscribe, channel = hash(secret)
  App->>V: pop-up /authorize#d=pubkyauth://signin_grant?caps,relay,secret,cid,cpk,af,epk
  Note over V: user clicks Create a pubky, picks a Homegate
  V->>HG: GET /sms_verification/info, /ln_verification/info (which methods are on)
  Note over V: user clicks Continue with Google (pop-up needs this click)
  V->>G: pop-up accounts.google.com/o/oauth2/v2/auth<br/>response_type=id_token token, scope=openid email profile drive.appdata drive.file<br/>redirect_uri=passport origin, nonce, state, prompt=consent
  G-->>V: redirect to passport origin #id_token, access_token, state (fragment, read by the Vault)
  V->>G: GET openidconnect.googleapis.com/v1/userinfo (Bearer access token)
  V->>HG: POST /google_verification { googleIdToken }
  HG-->>V: { signupCode, homeserverPubky }
  V->>HG: POST backup key { googleIdToken, nonce } (proposed, today POST /api/wrapping-key/google on Passport)
  HG-->>V: { wrappingKey, keyId }
  Note over V: create key in browser, encrypt backup with wrappingKey
  V->>HS: POST https://homeserver/signup?signup_token=signupCode (signed AuthToken)
  V->>HS: publish pkarr record (homeserver) via pkarr relays
  V->>G: POST upload/drive/v3/files?uploadType=multipart (appDataFolder/passport.json)
  V->>HS: GET /pub/social/v1/profile.json (public, missing for a new user)
  V->>Acc: pop-up to accounts.pubky.app/welcome
  Acc->>V: bridge: identities.list(), session.approveForAccounts(pubkyauth URL of Accounts)
  V->>R: Accounts' grant (no click, signing rule), encrypted to Accounts' epk
  R-->>Acc: grant
  Acc->>HS: POST /auth/grant/session { grant, pop }
  Note over Acc: user fills in name, bio, picture, links (or skips)
  Acc->>HS: PUT /pub/social/v1/profile.json (+ avatar under /pub/social/v1/files/)
  Acc->>V: pop-up back to passport.pubky.app/authorize (pending request)
  Note over V: user clicks Authorize
  V->>R: app's grant, encrypted to the app's epk
  R-->>App: grant
  V-->>App: postMessage outcome (no token), pop-up closes
  App->>HS: POST /auth/grant/session { grant, pop }
```

**Clicks:** Create a pubky, Homegate choice, Continue with Google, Google consent, profile Save (or Skip), Authorize. Accounts' grant needs no click.

## A2 · Apple instead of Google (replaces A1 steps 4–10 and 13)

```mermaid
sequenceDiagram
  autonumber
  participant V as Account Vault (passport.pubky.app)
  participant AP as Apple ID (appleid.apple.com)
  participant CK as iCloud (CloudKit)
  participant HG as Homegate
  Note over V: on load: GET api.apple-cloudkit.com/database/1/{container}/{env}/public/users/caller?ckAPIToken<br/>answers 421 { redirectURL } (kept ready)
  Note over V: user clicks Continue with Apple
  V->>AP: pop-up /auth/authorize?client_id=servicesId, redirect_uri=passport origin,<br/>response_type=code id_token, scope=name email, response_mode=web_message, state, nonce
  AP-->>V: postMessage { authorization: { id_token, code, state }, user }
  V->>CK: same window goes to redirectURL (idmsa.apple.com sign-in, desktop)<br/>iPhone: window is gone, user taps Continue with Apple again (PR #296)
  CK-->>V: postMessage { ckSession } from cdn.apple-cloudkit.com, window closes itself
  V->>HG: POST /apple_verification { appleIdToken }
  HG-->>V: { signupCode, homeserverPubky }
  V->>HG: POST backup key { appleIdToken, nonce } (proposed, today POST /api/wrapping-key/apple)
  HG-->>V: { wrappingKey, keyId }
  V->>CK: POST .../private/records/modify?ckAPIToken&ckWebAuthToken (record PassportFile)
```

**Restore (existing Apple user):** `records/lookup` instead of `records/modify`, then decrypt with the wrapping key. No Homegate sign-up call.

## A3 · Option A · Suite app, new user, SMS, key in Ring

```mermaid
sequenceDiagram
  autonumber
  participant PA as Pubky App (suite)
  participant D as Dashboard (dashboard.pubky.app)
  participant V as Account Vault
  participant HG as Homegate
  participant Ring as Pubky Ring
  participant R as HTTP relay
  participant HS as Homeserver
  participant Acc as Accounts
  PA->>D: startRedirectAuthFlow: /authorize?cid=app callback, caps, cpk, epk, state
  Note over D: no valid parent grant
  D->>R: subscribe for the parent approval
  D->>V: /authorize#d=pubkyauth://parent_grant?caps=/pub/:rw,/priv/:rw, relay, cid, cpk, epk
  Note over V: Create a pubky, pick Homegate, SMS
  V->>HG: POST /sms_verification/send_code { phone }
  V->>HG: POST /sms_verification/validate_code { phone, code }
  HG-->>V: { valid, signupCode, homeserverPubky }
  Note over V: key in Ring: show sign-up QR (homeserver, signupCode, the parent_grant request)
  Ring->>HS: POST /signup?signup_token=signupCode, publish pkarr
  Note over Ring: user approves the Dashboard (one approval)
  Ring->>R: parent approval (pubky-parent-approval), encrypted to the Dashboard's epk
  R-->>D: parent approval
  Note over D: parentGrantStore.save(parent)
  D->>HS: GET /pub/social/v1/profile.json (public, missing)
  D->>Acc: redirect to accounts.pubky.app/welcome?return=dashboard
  Acc->>D: startRedirectAuthFlow: /authorize?cid=accounts callback, caps=/pub/social/v1/:rw, cpk, epk, state
  D-->>Acc: accounts callback #approval=child approval, state (issueChild)
  Acc->>HS: POST /auth/grant/session { parent, grant, pop }
  Acc->>HS: PUT /pub/social/v1/profile.json
  Acc->>D: back to the Dashboard
  D-->>PA: app callback #approval=child approval, state (issueChild)
  PA->>HS: POST /auth/grant/session { parent, grant, pop } (completeRedirectAuthFlow)
```

**Key in the browser instead of Ring:** steps 7–8 run in the Vault (create key, sign up, backup), and the user clicks Authorize for the Dashboard. The rest is the same.

## A4 · Returning user, external app, Google restore

```mermaid
sequenceDiagram
  autonumber
  participant App as External app
  participant V as Account Vault
  participant G as Google
  participant HG as Homegate
  participant R as HTTP relay
  App->>V: pop-up /authorize#d=pubkyauth://signin_grant?...
  Note over V: pubky already in this browser: pick it, go to step 8
  Note over V: else user clicks Continue with Google
  V->>G: pop-up oauth2/v2/auth (as A1), userinfo
  V->>G: GET drive/v3/files?spaces=appDataFolder&q=name='passport.json'
  V->>G: GET drive/v3/files/{id}?alt=media
  V->>HG: POST backup key { googleIdToken, keyId, nonce } (proposed)
  Note over V: decrypt, profile exists, user clicks Authorize
  V->>R: app's grant, encrypted to epk
  R-->>App: grant
```

## B1 · Option B · External app, new user, SMS, key in the browser

```mermaid
sequenceDiagram
  autonumber
  participant App as External app
  participant Acc as Accounts (accounts.pubky.app)
  participant HG as Homegate
  participant V as Account Vault (passport.pubky.app)
  participant HS as Homeserver
  participant R as HTTP relay
  App->>R: subscribe, channel = hash(secret)
  App->>Acc: pop-up /authorize#d=pubkyauth://signin_grant?... (SDK default becomes Accounts)
  Note over Acc: sign-in screen: pubkys from the bridge, Google, Apple, Ring, Import, Create
  Acc->>HG: GET /sms_verification/info
  Acc->>HG: POST /sms_verification/send_code { phone }
  Acc->>HG: POST /sms_verification/validate_code { phone, code }
  HG-->>Acc: { valid, signupCode, homeserverPubky }
  Acc->>V: bridge: handoff.save { signupCode, homeserverPubky, homegate, request } (proposed)
  Acc->>V: pop-up to passport.pubky.app/continue#h=handoff id
  Note over V: shows the homeserver, user picks recovery file or Google/Apple backup
  V->>HS: POST /signup?signup_token=signupCode, publish pkarr
  V->>Acc: pop-up back to Accounts, Accounts' grant via bridge (no click)
  Acc->>HS: POST /auth/grant/session, PUT /pub/social/v1/profile.json
  Acc->>V: pop-up to passport.pubky.app/authorize (pending request)
  Note over V: user clicks Authorize
  V->>R: app's grant, encrypted to epk
  R-->>App: grant
```

**Differences from A:** two more site switches. The SDK default points at Accounts. Google or Apple as a backup adds a click on the Vault. With Ring, the Ring QR has to be on the Vault (it replaces step 9), because it holds the app's secret.

## B2 · Option B · Suite app, Google

```mermaid
sequenceDiagram
  autonumber
  participant PA as Pubky App (suite)
  participant D as Dashboard
  participant Acc as Accounts
  participant V as Account Vault
  participant G as Google
  participant HG as Homegate
  PA->>D: startRedirectAuthFlow /authorize?cid, caps, cpk, epk, state
  D->>Acc: no parent grant: accounts.pubky.app/signin#d=pubkyauth://parent_grant?...
  Note over Acc: user clicks Continue with Google on Accounts
  Acc->>V: bridge: handoff.save { provider: google, homegate, request } (proposed), go to /continue#h=id
  Note over V: user clicks Continue with Google again (a pop-up can only open from a click on the Vault)
  V->>G: pop-up oauth2/v2/auth, userinfo, Drive (as A1)
  V->>HG: POST /google_verification, POST backup key (proposed)
  Note over V: key, sign-up, backup, user clicks Authorize (parent grant)
  V-->>D: parent approval via relay
  Note over D,Acc: profile and child grants: same as A3 steps 10–18
```

**Google can't run on Accounts:** the same sign-in gives Drive access to the backup and the ID token for the backup key. Together those are the key.
