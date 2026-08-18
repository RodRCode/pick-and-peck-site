# Pick and Peck — Google OAuth / branding

Store and consent-screen readiness. **Not** Drive History (that is Connection Canvas).

This is **not** legal advice. Branding checklist: https://support.google.com/cloud/answer/13807376

## Shipping identity

| Field | Value |
|-------|--------|
| App name (Cloud + `<title>` + `<h1>`) | **Pick and Peck** |
| Bundle ID | `com.raoulrod.chickentender` |
| Team | `NW7TXSWP52` |
| Existing Firebase / GCP project | `chicken-tinder-d8905` |
| Do **not** use | Connection Canvas Cloud project |

## Actual Google access today (2026-08-18)

Inspected in the running iOS app / plists:

| Mechanism | User OAuth scopes? | Notes |
|-----------|--------------------|--------|
| Firebase Anonymous Auth | **None** | No `CLIENT_ID` / Google Sign-In in `GoogleService-Info.plist`. Session is a Firebase UID + display name/emoji. |
| Google Places (optional) | **None** (developer **API key**) | Gated off by default (`googlePlacesEnrichmentEnabledByDefault = false`). Key in gitignored `GooglePlacesSecrets.plist`. |
| MapKit / CloudKit | n/a (Apple) | Default discovery + public place catalog. |

**Data Access:** there is nothing Sensitive/Restricted to justify **unless** you add Google Sign-In or Drive later. Branding is still worth submitting so the screen can show the real name/logo if you ever request user data. Do not invent Drive or Sign-In scopes.

If a Sensitive scope appears later: one-paragraph justification per scope + maybe an unlisted YouTube demo.

## Which Cloud project?

**Brand `chicken-tinder-d8905`** (rename the OAuth app to Pick and Peck). That is already Firebase + the iOS app.

Do **not** create a second “Pick and Peck” Cloud project just for branding unless you are ready to migrate Firebase. A new project would not automatically own the existing anonymous-auth / Firestore app.

Do **not** add iOS clients to the Connection Canvas project.

Ignore **Start free trial**. Branding does not need a paid Cloud trial.

## Branding fields (after pages are live on https)

Google Auth Platform → Branding:

- App name: `Pick and Peck` (no extra words)
- Logo: square PNG ≥120 — use `PickAndPeck/Resources/Assets.xcassets/AppIcon.appiconset/AppIcon.png` (or `icon-512.png` in this site repo)
- Home: `https://peck.rodrcode.com/`
- Privacy: `https://peck.rodrcode.com/privacy.html`
- Terms: `https://peck.rodrcode.com/terms.html`
- Authorized domain: `rodrcode.com`
- Support email: `rodrcode@gmail.com`
- User type: External

Audience → **In production** when anyone should be able to Allow. That is **not** an App Store / Play submit.

Verification Center → **Verify branding**. Then **wait 2–3 days**. Their “5 minutes” is a lie. Do not click “issues are incorrect” immediately.

Search Console “Page indexing” does **nothing** for OAuth. `rodrcode.com` Domain property is already verified.

## Clients (when you need them)

- **iOS:** bundle `com.raoulrod.chickentender` only (do not also create a leftover ChickenTinder client and ship the wrong one).
- **Android later:** package + **debug** SHA-1, and a **second** client at Play time with Play App Signing SHA-1.
  - Connection Canvas debug keystore on this Mac was `F4:94:34:84:0F:78:1D:D6:F6:16:E2:F4:86:A8:05:03:8C:97:F8:FB` — re-run `keytool` if PickAndPeck uses a different store.
- Do not commit `client_secret*.json` or extra `google-services.json`.

## After “I have fixed the issues”

Stop. Do not babysit Search Console. Do not poke branding for 2–3 days.
