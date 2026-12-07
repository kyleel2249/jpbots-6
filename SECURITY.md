# Security policy

## Reporting

Do not publish credentials, tokens, private keys, account identifiers intended to be secret, or exploit details in public issues. Report suspected vulnerabilities privately to the repository maintainer.

## Credential exposure response

The repository configuration previously contained credential-like values in `wrangler.toml`. Treat every such value as compromised, even after it is removed from the current branch.

1. Revoke and rotate the exposed Bitget API secret/key pair. Do not reuse the old key. Ensure the replacement has withdrawals disabled and the minimum permissions required; this project currently has no private Bitget order-execution adapter.
2. Revoke or rotate the exposed Infura project credential and restrict the replacement by allowed origins, APIs, and usage limits. Keep it in a Cloudflare Worker secret or protected environment variable, never in source control.
3. Review provider access logs and account activity from the earliest commit containing the values through revocation.
4. Remove exposed credentials from Git history if policy permits, coordinate the rewrite with collaborators, and invalidate all old credentials first. Deleting a value from the latest file does not remove it from earlier commits, forks, caches, or clones.
5. Audit Cloudflare Worker variables/secrets and GitHub Actions secrets. Remove unused credentials and use least privilege.

## Secret handling

- Store credentials with Cloudflare Worker secrets or GitHub Actions secrets as appropriate.
- Never use `VITE_*` variables for credentials; frontend build variables are public.
- Keep AI inference disabled unless an operator deliberately enables it and protects the endpoint with a strong `OPERATOR_API_TOKEN`.
- Keep live exchange execution disabled until a private adapter, reconciliation, order-protection, and independent validation controls have been implemented and tested.
