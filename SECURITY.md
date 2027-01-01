# Security Policy

VeriPact takes security seriously. This repository (`VeriPactDesk-Demo`) hosts the official **evaluation / demo distribution** and documentation for **VeriPact Desktop**. Source code is maintained privately in a separate repository.

## Supported Versions

Only the latest published demo release receives security updates or patches.

| Version | Supported |
| --- | --- |
| `v1.0.0-demo` | Yes |
| Earlier / unofficial builds | No |

## Reporting a Vulnerability

**Please do not report security vulnerabilities through public GitHub Issues, Discussions, or Pull Requests.**

Report suspected vulnerabilities privately using one of the following channels:

- **Email:** `veripactdesktop@gmail.com`  
  Use the subject line: `[SECURITY] VeriPact Vulnerability Report`
- **GitHub Private Vulnerability Reporting:** If enabled on this repository, go to the **Security** tab and click **Report a vulnerability**.

### What to Include
To help reproduce and assess the issue efficiently, please include:
- The affected component and version (e.g., `VeriPact Desktop v1.0.0-demo` or `VeriPact.Api`).
- Clear step-by-step reproduction instructions or a minimal proof of concept.
- Expected behavior vs. actual behavior and potential security impact.
- Relevant environment details (Windows version, network context), **with any personal data, tokens, or credentials removed**.

## Response & Disclosure Process

This is an independently maintained evaluation build, so responses are handled on a best-effort basis:
- **Acknowledgment:** Within 72 hours.
- **Initial triage and status update:** Within 7 business days.
- **Coordinated disclosure:** Please allow reasonable time for investigation and remediation before publicly disclosing vulnerability details.

Note: VeriPact does not currently operate a paid bug bounty program.

## Scope & Safe Testing Rules

**In scope:**
- Official `VeriPact-Setup-v1.0.0-Demo.exe` installer and desktop client behavior.
- Authentication, MFA/OTP, session management, encryption, and authorization logic exposed through the demo deployment.
- Documentation inaccuracies that could lead to unsafe installation or configuration.

**Out of scope / prohibited:**
- Denial-of-service (DoS/DDoS), traffic flooding, or aggressive automated scanning against demo infrastructure.
- Social engineering, phishing, or attacks against maintainers or third parties.
- Attempting to access, modify, or extract other users' accounts, conversations, or submitted documents.
- Submitting real government IDs, sensitive secrets, or confidential personal data into the demo environment.
- Unauthorized redistribution or reverse engineering outside the limits defined in `LICENSE`.

## Verifying Official Downloads

Only download VeriPact from the official GitHub Releases page of `https://github.com/malkalzaben/VeriPactDesk-Demo`. Always compare the installer's SHA-256 checksum against the official value listed on the corresponding release page before running it. The evaluation build is currently unsigned, so Windows SmartScreen may display a warning.
