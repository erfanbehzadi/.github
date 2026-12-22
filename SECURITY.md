# Security Policy

These repositories contain labs, examples, and demonstration configurations. Do not assume that a project is suitable for production use unless its documentation explicitly states the required security controls and operational assumptions.

## Reporting a vulnerability

Please do not disclose an unpatched vulnerability in a public issue, discussion, pull request, or screenshot.

When a repository has GitHub private vulnerability reporting enabled, use **Security → Report a vulnerability** in that repository.

If private vulnerability reporting is unavailable, contact the repository owner through an available private contact method on the GitHub profile. Initially provide only a high-level description and request a private reporting channel; do not post exploit details publicly.

Include, where safe:

- The affected repository, version, branch, or commit.
- The component and configuration involved.
- A concise description of the potential impact.
- Reproduction steps or a proof of concept that does not expose real systems or data.
- Any practical mitigation you have identified.

## Responsible disclosure

Allow reasonable time for investigation and remediation before public disclosure. Do not access, modify, or extract data from systems that you do not own or have explicit permission to test.

## Secrets and sensitive data

Never commit credentials, private keys, tokens, certificates, real internal hostnames, or confidential infrastructure details. If a secret is exposed, revoke or rotate it immediately; deleting the file from the latest commit is not sufficient.
