# Privacy Policy — Passport

**Effective date:** June 3, 2026
**Last updated:** December 15, 2026
**Contact:** [wyattflew@yahoo.com](mailto:wyattflew@yahoo.com)

---

## Summary

Passport has no accounts, no analytics and no advertising, and your private keys never leave your device. The Passport service stores a small amount of data so that revocation, live activity, approvals and Sign in with Passport can work. All of it is listed below.

---

## What we collect

Passport has no user accounts, no analytics SDK, no crash reporter, and no advertising framework. We do not collect your name, email address, contacts or location.

The Passport service stores only the following, and only when the feature is used:

| Data | When | Kept for |
|---|---|---|
| The id of a passport you revoked, and its key thumbprint | You revoke a passport | Until one day after the passport would have expired |
| Tool name, result (allowed or refused) and time of calls made with a passport | A server you connect your agent to has turned on activity reporting | 30 days |
| Your owner key's thumbprint and the time | You use the kill switch ("Stop all agents") | Until one year and a day later, when every token it covers has expired |
| A push notification token for your device, linked to a key thumbprint (your owner key, or a passport's own key for passports made before version 1.8) | You turn on "Ask me before risky calls" | Until you turn it off, or Apple reports the token as no longer valid |
| An approval request: agent name, tool name, and a short summary of the call written by the server | A server asks for your approval of a call | The request itself lasts at most 5 minutes; the record is kept with your decision |
| A sign-in request: the name of the app asking (such as Claude or Cursor), the address its sign-in returns to, the server it wants to use and the permissions it asks for | An app asks you to sign in with Passport | The request lasts 10 minutes; the record is deleted within 25 minutes |
| The passport you approve for that app | You approve a sign-in request | Until the app collects it, usually within seconds. If it never does, it is wiped within 6 minutes |
| An app's name and the addresses its sign-ins return to | An app registers to use Sign in with Passport | Kept so the app doesn't have to register again. It describes the app, not you |

Tool arguments and results are never sent as activity. An approval summary may contain the call's arguments, because its purpose is to show you what you are approving; the server operator controls that text.

Activity can only be read with a request signed by the key that signed the passport, which exists only on your device.

---

## Your keys and credentials

- Signing keys are generated in your device's Secure Enclave (P-256 / ES256). Since version 1.8, one owner key per device signs all of its passports.
- Keys are stored in the Keychain with `kSecAttrAccessibleWhenUnlockedThisDeviceOnly`.
- Keys are not synced to iCloud, not backed up, and do not leave your device.
- Passport metadata (name, scopes, expiry) is stored on your device only.

---

## Verification endpoint

When a third-party service verifies a Passport token, it sends the token to:

```
https://passport-verify.passport-app.workers.dev/verify
```

This endpoint:
- Receives the JWT token submitted by the third-party service (not by your device)
- Verifies the cryptographic signature using the public key embedded in the token
- Checks the token against the revocation list
- Returns a valid/invalid response with the agent name, scopes, and expiry
- Does not store the token. Revocations, opt-in activity and approvals are stored as listed above

The public key in the token was generated on your device. The endpoint never sees your private key.

---

## Third-party services

Passport does not integrate any third-party SDKs, advertising networks, or analytics services. Approval requests are delivered through Apple's push notification service. The Cloudflare Worker that powers the Passport service runs on [Cloudflare's infrastructure](https://www.cloudflare.com/privacypolicy/). Cloudflare may log request metadata (IP address, timestamp) in accordance with their own privacy policy.

---

## Data retention

Retention periods are in the table above. To have a passport's activity or device registration removed sooner, turn approvals off in the app, or email us with the passport's key thumbprint.

---

## Children

Passport does not knowingly collect information from anyone, including children. The app is rated 4+ and contains no content inappropriate for any age.

---

## Changes

If this policy changes materially, the effective date above will be updated and the new version will be posted at https://wcflewelling.github.io/passport-support/privacy.

---

## Contact

Questions: [wyattflew@yahoo.com](mailto:wyattflew@yahoo.com)

## Android

The Android version stores passports, activity and settings in app-private storage on the device. Each passport's signing key is created in the Android Keystore (in the StrongBox security chip when the device has one) and cannot be exported. Before a key is used, the app asks for your fingerprint, face or screen lock if one is set.

When you revoke a passport, check live activity or answer approvals, the app contacts the same Passport verification service as the iPhone app, over HTTPS, sending only what that feature needs (the passport ID, and your answer for approvals). The Android app does not use push notifications yet; you check for pending approvals in the app.

Passport Pro is sold through Google Play Billing; the app learns only whether your subscription is active. The rating prompt is Google Play's in-app review prompt. Android may back up app data to your Google account if device backup is on, but signing keys never leave the Keystore.
