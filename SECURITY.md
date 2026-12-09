# Security

This repository is public and must stay boring.

- No access tokens, app secrets, cookies or `.env` files. Ever.
- The publishing token lives only on the owner's machine at
  `~/.config/opencode/instagram/.env`, mode 600.
- Only media files belong in `media/`.
- If a credential is ever committed here, revoke it first, then rewrite history.
  Revocation is the part that actually protects the account.
