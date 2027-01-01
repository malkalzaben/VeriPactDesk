# VeriPactDesk-Demo

**VeriPact Desk** is a security-focused Windows desktop application for verifiable messaging, identity proofing, and mutually closed agreement records, backed by an ASP.NET Core API and SQL Server deployed on Microsoft Azure.

- **Official Website & Download:** https://veripact.errorcatchers.com/
- **Releases:** https://github.com/malkalzaben/VeriPactDesk-Demo/releases
- **Repository Scope:** Public product overview, security summary, and Windows demo installer distribution (source code is maintained privately).
- **Current Release:** `v1.0.0` (Demo / Beta)

---

## Architecture Overview

```text
+--------------------------+       HTTPS / TLS       +-------------------------+      Internal Link      +--------------------+
|   VeriPact Desk Client   | ----------------------> |    ASP.NET Core API     | ----------------------> |     SQL Server     |
|  Windows (.NET 10 / WPF) | <---------------------- |  Azure Windows Server   | <---------------------- |   VeriPact Store   |
+--------------------------+    JSON API / Polling   +-------------------------+   Stored Procedures     +--------------------+
```

---

## Key Features & Security Controls

### Authentication & Account Governance
- **Multi-Factor Authentication (MFA):** Supports both **Email OTP** and **TOTP** authenticator apps.
- **Password Policy (8–64 characters):** Aligned with NIST SP 800-63B-4 and OWASP ASVS v5.0 guidance for MFA-protected accounts, with common/compromised password rejection and **PBKDF2-HMAC-SHA-256** (600,000 iterations) hashing.
- **Session Protection & IP Binding:** Active session tracking bound to client IP with immediate invalidation on security state changes.
- **Step-Up Sudo Gate:** Sensitive actions require a time-limited elevated window (15 minutes), and role changes always require a fresh verification code.
- **Recovery & Security Alerts:** One-time recovery codes and automated email alerts for logins, password resets, and account unlocks.

### Authorization, Auditing & Lifecycle
- **RBAC & Separation of Duties (SoD):** Role-based access matrix separating administrative, operational, and identity-review workflows.
- **Tamper-Evident Audit Chain:** Chained audit log entries recording security-relevant and administrative events.
- **Identity Verification:** Structured ID proof submission and review workflow for verified profile badges.
- **Tombstone Account Deletion:** Deleting an account anonymizes the profile (`Deleted user`) while preserving previously sealed agreement records intact.
- **Full Arabic Support:** Native Arabic messaging alongside an English interface.

### Data Protection & Verifiable Closure
- **Encryption in Transit & at Rest:** TLS/HTTPS for transport, per-conversation **AES-256-GCM** envelope encryption on the server at rest, and **Windows DPAPI** key custody.
- **Mutual Closure & Two-Layer Receipt Seal:** Agreements are sealed on mutual closure with a canonical two-layer SHA-256 receipt seal (`VERIPACT-CONTENT-V1` / `VERIPACT-SEAL-V1`) stored in the database, with subsequent agreements anchored to the prior sealed pact.

---

## Architectural Transparency & Limitations

To accurately describe the current threat model of `v1.0.0`:
- **Not Client-Side E2EE:** Messages are protected by TLS in transit and server-side envelope encryption at rest, not zero-knowledge client-to-client encryption.
- **Server-Computed Receipt Seals:** Seals are computed and stored by the backend rather than signed with per-user asymmetric private keys on client devices. They strongly detect external receipt tampering and record drift against the stored reference, while full privileged database compromise remains an explicit threat-model boundary.
- **Short Polling Transport:** Message synchronization currently uses periodic HTTPS polling rather than persistent push sockets.

---

## Roadmap

- Migrate chat synchronization from HTTP short polling to **ASP.NET Core SignalR (WebSockets)** with instant disconnect on session revocation.
- Add **client-side asymmetric digital signatures** (`Ed25519` / `ECDSA`) for device-bound receipt signing.
- Anchor digests to an **immutable external log** for independent third-party verification.
- Sign desktop releases with a commercial **Code Signing Certificate**.

---

## Download & Verification (Windows)

1. Download **`VeriPact-Setup-v1.0.0-Demo.exe`** from the [official website](https://veripact.errorcatchers.com/) or from [GitHub Releases](https://github.com/malkalzaben/VeriPactDesk-Demo/releases).
2. Verify the installer checksum in PowerShell before running:

```powershell
Get-FileHash .\VeriPact-Setup-v1.0.0-Demo.exe -Algorithm SHA256
```

- **Recorded SHA-256:** `E12878756EAD15CB07CF832D636133203B66AD96254944089C6B0C10132A0A0B`

> **Windows SmartScreen Note:** Because this demo build is not yet signed with a commercial code-signing certificate, Windows SmartScreen may show an unrecognized-app warning. Always verify that the SHA-256 checksum matches the official release before running.
>
> **Demo Notice:** This release is provided for demonstration and evaluation. Avoid entering highly sensitive real personal data during testing.

---

## Feedback & Security Reporting

- **Bugs & Suggestions:** Open an issue in the [Issues tab](https://github.com/malkalzaben/VeriPactDesk-Demo/issues).
- **Security Vulnerabilities:** Please report privately — see [`SECURITY.md`](SECURITY.md).
- **Author:** [LinkedIn](https://www.linkedin.com/in/malek-al-zaben) · [Website](https://malekalzaben.odoo.com/who-am-i)

---
### Development Note
- AI-assisted development tools were used to support coding, troubleshooting, and documentation.
- System architecture, integration, configuration, and manual testing were directed and verified by the author.
---

## License

Copyright (c) 2027 Malek Ahmad Al Zaben. All rights reserved. See [`LICENSE`](LICENSE).
