<p align="center">
  <img src="assets/logo.png" alt="VeriPact Desk Logo" width="130">
</p>

<h1 align="center">VeriPact Desk</h1>

<p align="center">
  Secure Messaging · Verified Identities · Verifiable Agreements
</p>

<p align="center">
  <a href="https://veripact.errorcatchers.com/">Official Website</a>
  &nbsp;•&nbsp;
  <a href="https://github.com/malkalzaben/VeriPactDesk-Demo/releases">Download</a>
  &nbsp;•&nbsp;
  <a href="PRIVACY.md">Privacy</a>
  &nbsp;•&nbsp;
  <a href="SECURITY.md">Security</a>
</p>

---
**Encrypted messaging for Windows with identity review and verifiable conversation receipts.**

Two people can review the same conversation, confirm it independently, and export a record of what they agreed to. Either participant can later check a receipt against the original sealed record, even after the pair has started a new conversation.

[Official website](https://veripact.errorcatchers.com/) · [Windows releases](https://github.com/malkalzaben/VeriPactDesk-Demo/releases) · [Receipt verification](#how-receipt-verification-works) · [Security policy](SECURITY.md)

| Release | Platform | Interface | Message content |
|---|---|---|---|
| **v1.0.0** · Demo / Beta | Windows 10 or 11, x64 · .NET 10 WPF | English | Arabic, English, and other Unicode text |

This public repository hosts the product overview, security model, and Windows demo releases. The application source code is maintained privately.

## Download and verify

Download [VeriPact-Setup-v1.0.0-Demo.exe](https://veripact.errorcatchers.com/) from the official site or use [GitHub Releases](https://github.com/malkalzaben/VeriPactDesk-Demo/releases). The self-contained package includes the .NET runtime.

Before running the installer, open PowerShell in the download folder and compare its SHA-256 checksum with the published value.

```powershell
$expected = 'E12878756EAD15CB07CF832D636133203B66AD96254944089C6B0C10132A0A0B'
$actual = (Get-FileHash -LiteralPath '.\VeriPact-Setup-v1.0.0-Demo.exe' -Algorithm SHA256 -ErrorAction Stop).Hash
if ($actual -ne $expected) { throw 'Checksum mismatch. Do not run this installer.' }
'Checksum matches the published v1.0.0 demo.'
```

> [!IMPORTANT]
> This demo is unsigned. Windows SmartScreen may warn about an unrecognized publisher. A matching checksum confirms that the file matches the published hash. It does not authenticate the publisher. Stop if the source is untrusted or the checksum differs.

## Try it with two accounts

Use test accounts and fictional content. Avoid real identity documents, passwords used elsewhere, and confidential agreements.

1. **Find a partner.** Search by exact username or user code. Saving a contact is optional. Incoming messages appear in the inbox even from unsaved senders.
2. **Exchange messages.** Send a few lines in Arabic or English. Both participants can review the ordered transcript and its digest.
3. **Request closure.** One participant reviews the conversation and confirms with an email code or authenticator code. The segment becomes read-only.
4. **Confirm the same version.** The other participant opens the signature request, reviews the frozen transcript, and confirms it. The service registers the seal.
5. **Check a receipt.** Export a TXT, HTML, or PDF receipt and open **Verify Receipt**. Try changing a message in a copy of the TXT file. The edited copy should fail verification.
6. **Continue chatting.** Choose **Start next pact**. The new segment gets its own conversation ID and encryption key. The earlier segment remains sealed and its receipt stays verifiable.

```mermaid
sequenceDiagram
    participant A as First participant
    participant S as VeriPact service
    participant B as Second participant
    A->>S: Confirm reviewed version and digest
    S->>S: Freeze segment as PendingClosure
    B->>S: Poll for pending actions
    S-->>B: Request review of frozen segment
    B->>S: Confirm the same version and digest
    S->>S: Register seal and mark segment Sealed
    A->>S: Start next pact
    S-->>A: Return a separate active segment
```

## How receipt verification works

Both participants confirm **one transcript**. The service records two authenticated confirmations. The receipt uses two SHA-256 computations, each with a distinct purpose.

| Layer | Canonical input | What the verifier checks |
|---|---|---|
| **A · Content digest** | `VERIPACT-CONTENT-V1` · ordered transcript | Do the visible messages reproduce the recorded content digest? |
| **B · Receipt seal** | `VERIPACT-SEAL-V1` · content digest and agreement metadata, including both confirmations | Do the reconstructed fields reproduce the seal registered for this pact? |

```mermaid
flowchart TD
    F["Open TXT, HTML, or PDF receipt"] --> A["Rebuild the transcript and content digest"]
    A --> B["Rebuild the seal from the digest and confirmation metadata"]
    B --> C{"Both local checks pass?"}
    C -->|No| T["Integrity check failed"]
    C -->|Yes| D["Check the seal for this pact through the API"]
    D -->|Registered match| V["Verified"]
    D -->|Mismatch| T
    D -->|Offline or access denied| U["Unverified"]
```

**Why recomputing the hashes is insufficient.** Someone who edits an exported amount from 500 to 5,000 can recalculate both hashes in the file. That edit cannot update the original seal in SQL Server. The online comparison is what distinguishes a self-consistent file from a receipt that matches the registered agreement.

Participants can verify their own receipts. An authorized administrator can verify a supplied receipt without receiving the conversation key. Verification covers the canonical fields. Check the participants and conversation ID to ensure the receipt belongs to the agreement you intended to review.

**Trust boundary.** Verification depends on the integrity and availability of the trusted service and its database. The confirmations are authenticated actions recorded by the service. This release does not provide independent per-user digital signatures or offline proof of authorship.

## Architecture

```mermaid
flowchart TD
    C["VeriPact.Desktop · WPF / .NET 10"]
    subgraph VM["Azure Windows Server VM"]
        I["IIS · TLS termination"] --> A["VeriPact.Api · ASP.NET Core"]
        A -->|"Stored procedures over localhost"| D[("SQL Server")]
        A -->|"Wrap and unwrap conversation keys"| K["Key encryption key protected by Windows DPAPI"]
    end
    C <-->|"HTTPS · port 443"| I
    A -->|"OTP and security alerts"| M["Email delivery"]
```

- **Desktop.** The client encrypts and decrypts messages locally with AES-256-GCM. Each conversation uses a separate 256-bit data encryption key (DEK). The client clears owned key buffers when the conversation closes or the session ends.
- **Trusted API.** The API runs in-process with IIS. It checks the session and conversation membership before releasing a key. It wraps each DEK with a key encryption key (KEK) protected by Windows DPAPI. Authenticated data binds the envelope to its conversation and participants.
- **Storage.** SQL Server holds encrypted messages, wrapped keys, confirmation records, and registered seals. The API uses a restricted database role. Desktop clients have no database credentials, and SQL Server is closed to public connections.
- **Synchronization.** The desktop polls over HTTPS every five seconds under normal conditions. Passive checks retrieve notification metadata without fetching message keys or extending the idle timeout.

The API can unwrap conversation keys. This trust model protects stored message content from a database-only disclosure, while a compromised API host remains a risk. VeriPact does not claim zero-knowledge end-to-end encryption.

## Account security

| Control | Behavior in v1.0.0 |
|---|---|
| Sign-in | Password plus an email one-time code or a time-based one-time password (TOTP) from an authenticator app. |
| Passwords | 8–64 characters. Each password is salted and hashed with PBKDF2-HMAC-SHA-256 using 600,000 iterations. |
| Recovery and lockout | One-time recovery codes support account recovery. Repeated failed sign-ins trigger lockout. |
| Sessions | Sessions are IP-bound and expire after three minutes of inactivity. Users can inspect active sessions and revoke other sessions. |
| Administrator Sudo | Signing in as an administrator does not unlock every privileged action. Sensitive operations such as role changes require time-limited elevation through an authenticator app. Email codes cannot authorize elevation. |
| Security alerts | Email notifications cover account sign-in, lockout, and unlock events. |
| Account deletion | Deletion ends active sessions, blocks sign-in and administrative unlock, and removes the account from search. Existing threads show **Deleted user**. New messages are blocked, and sealed records are retained. |

## Roles and identity review

A **Verified** badge indicates that an authorized reviewer approved an identity document. It grants no administrative permissions. The API and database enforce the following access rules.

| Capability | User | DepartmentHead | Admin |
|---|:---:|:---:|:---:|
| Exchange encrypted messages | Yes | Yes | Yes |
| Submit own identity proof | Yes | No | No |
| Review and decide identity requests | No | Yes | No |
| View security audit logs | No | No | Yes |
| Manage accounts and assign roles | No | No | Yes |
| Verify pacts as a nonparticipant | No | No | Yes |

**Identity review.** Documents use separate encryption keys. A reviewer inspects a submission in a protected viewer and can approve it or reject it with a reason. The encrypted image is purged on decision. Pending proofs expire after 30 days.

**Role history.** Administrators cannot change their own role. A role change ends the affected account’s active sessions and increments its authorization epoch. Each `RoleChanged` audit entry links to the preceding role change through a SHA-256 hash chain. This integrity check applies specifically to role history.

## Roadmap

- Replace short polling with ASP.NET Core SignalR for live updates and session revocation.
- Add device-bound asymmetric signatures to receipts.
- Anchor receipt digests in an independent, immutable log.
- Sign Windows releases with a code-signing certificate.

## Reporting and licensing

- **Bugs and suggestions** — [Open a GitHub issue](https://github.com/malkalzaben/VeriPactDesk-Demo/issues).
- **Security vulnerabilities** — Follow [SECURITY.md](SECURITY.md) for private reporting. Keep credentials, receipts, and identity documents out of public issues.
- **Author** — Malek Ahmad Al Zaben · [LinkedIn](https://www.linkedin.com/in/malek-al-zaben) · [Website](https://malekalzaben.odoo.com/who-am-i)

AI tools assisted with coding, troubleshooting, and documentation. The author directed and verified the architecture, integration, configuration, and manual testing.

Copyright © 2027 Malek Ahmad Al Zaben. All rights reserved. See [LICENSE](LICENSE).
