# Security Policy

This repository is a sanitized public showcase.

Do not commit:

- provider API keys,
- `.env` or `.env.local` files,
- local task databases,
- customer or proprietary datasets,
- internal diagnostics,
- prompt traces,
- Claude / Codex repair logs,
- screenshots containing private URLs, account details, or tokens.

The full implementation lives in a private repository. If you believe this
public repository accidentally exposes sensitive material, contact the author
privately rather than opening a public issue with the details.

Before publishing updates, run a secret scan such as:

```bash
gitleaks detect --source .
```

or an equivalent scanner.
