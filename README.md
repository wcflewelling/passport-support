# Redwax Support

Redwax was called Passport until version 1.9.

Redwax issues cryptographically signed, revocable credentials to the AI agents that act on your behalf. Keys are generated in your device's Secure Enclave, issuance is gated behind Face ID, and any service can verify a credential with a single API call.

If you don't see your question here, email **[wyattflew@yahoo.com](mailto:wyattflew@yahoo.com)**.

- [Privacy Policy](./privacy.md)

---

## How it works

1. **Create a seal** for each agent and choose what it's allowed to do (scopes) and when it expires.
2. Redwax generates an ES256 key pair in the Secure Enclave and signs a JWT. The private key never leaves your device.
3. The agent attaches the JWT to its requests.
4. The receiving service verifies it with one call to the verify endpoint.
5. **Revoke** a seal at any time. Revoked credentials fail verification immediately.

## Verify endpoint

| Endpoint | URL |
|---|---|
| Verify | `https://passport-verify.passport-app.workers.dev/verify` |
| Health | `https://passport-verify.passport-app.workers.dev/health` |

The endpoint checks signature, expiry, scope, and revocation status. It does not store the tokens it checks.

## FAQ

**Do I need an account?**
No. Redwax has no accounts and no sign-up.

**What happens if I lose my device?**
Keys are bound to that device's Secure Enclave and are not backed up. Issue new seals from your new device.

**Can Redwax see what my agents do?**
Only if the server your agent connects to turns on activity reporting. Then the Redwax service keeps each call's tool name, outcome and time for 30 days so you can see them in the app. Arguments and results are never sent.

**Which platforms are supported?**
iOS and macOS.

## Contact

- **Email:** [wyattflew@yahoo.com](mailto:wyattflew@yahoo.com)
- When you write in, include your device model, OS version, the Redwax app version, and what happened.
