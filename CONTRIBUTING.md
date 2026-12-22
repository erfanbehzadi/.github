# Contributing

Contributions, corrections, and practical suggestions are welcome.

Before making a change:

1. Read the target repository's README and follow its project-specific setup instructions.
2. Search existing issues and pull requests to avoid duplicate work.
3. Keep each change focused and explain the operational problem it addresses.
4. Add or update tests when behavior or configuration changes.
5. Update documentation when commands, defaults, requirements, or limitations change.

## Repository hygiene

- Never commit passwords, tokens, private keys, certificates, personal data, or internal company information.
- Do not commit local `.env` files, generated logs, temporary files, or machine-specific configuration.
- Use synthetic hostnames, reserved example domains, and documentation-only IP ranges in examples.
- Keep examples reproducible and identify assumptions that depend on a specific environment.

## Pull requests

A pull request should describe:

- The problem and the proposed change.
- The files or components affected.
- The commands and tests used for validation.
- Any operational, compatibility, or security impact.

Keep the pull request small enough to review. A passing CI check is useful evidence, but it does not replace a clear description or appropriate manual testing.

## Questions

For project questions, use the repository's issue tracker and include enough sanitized detail to reproduce the problem. See `SUPPORT.md` for guidance.
