# Self-hosting OpenValens

**Applies to:** OpenValens 1.2.1 · Last updated: 2026-10-31

These pages describe how to run your own OpenValens instance with the one
supported install: the Docker Compose stack in `deploy/`, driven by
`deploy/setup.sh`. Every command in them was checked against the scripts and
code of this version; where something was only partly verified, the page says
so.

> **Version.** These docs describe the version in the "Applies to" line at the
> top of each page; install the matching `v<version>` release tag. The version is
> the `version` field of the root `package.json`: `bun run release:version`
> updates every "Applies to" line, and CI checks that every page here states it.

> **Keep the backup key off the server.** The stack takes encrypted backups of
> the database and stored files daily and before every upgrade, but they are
> encrypted with `deploy/secrets/backup/age-identity` and kept on the same
> host. Read [Backups](https://github.com/nip10/openvalens/wiki/Backups) before you store real health data.

## Guides

| Page                                                | Covers                                                                   |
| --------------------------------------------------- | ------------------------------------------------------------------------ |
| [Install](https://github.com/nip10/openvalens/wiki/Install)                               | Requirements, `deploy/setup.sh install`, first administrator, verifying. |
| [Configuration](https://github.com/nip10/openvalens/wiki/Configuration)                   | `deploy/.env`, optional providers, product settings, scheduled jobs.     |
| [Food catalogs](https://github.com/nip10/openvalens/wiki/Food-catalogs)                   | Importing USDA and Open Food Facts data for food search and barcodes.    |
| [Upgrading](https://github.com/nip10/openvalens/wiki/Upgrading)                           | `deploy/setup.sh upgrade`, failures, rolling back.                       |
| [Backups](https://github.com/nip10/openvalens/wiki/Backups)                                | Encrypted daily backups, the backup key, verify, restore, new host.      |
| [Email](https://github.com/nip10/openvalens/wiki/Email)                                   | Resend setup (the only email transport).                                 |
| [Single sign-on (OIDC)](https://github.com/nip10/openvalens/wiki/Single-sign-on-OIDC)                    | One optional OIDC provider: invite-only, explicit account connection.    |
| [Google and Apple sign-in](https://github.com/nip10/openvalens/wiki/Google-and-Apple-sign-in) | Continue with Google and Apple; sign-up only on OpenValens Cloud.        |
| [Security model and reporting](https://github.com/nip10/openvalens/wiki/Security-model)         | What the stack protects, what you must, how to report a vulnerability.   |
| [Privacy and data rights](https://github.com/nip10/openvalens/wiki/Privacy-and-data-rights)               | Where data lives, export and "delete everything".                        |
| [Licensing and trademark](https://github.com/nip10/openvalens/wiki/Licensing-and-trademark)             | AGPL obligations, app-store permission, use of the name.                 |
| [Connecting the mobile app](https://github.com/nip10/openvalens/wiki/Connecting-the-mobile-app)          | The store app on your server; building your own is optional.             |

## Reference

- [Environment reference](https://github.com/nip10/openvalens/wiki/Environment-reference) — every variable the server,
  web app, mobile app and database tooling accept, generated from the
  `.env.schema` files; CI fails if it drifts.
- [docs/deployment.md](https://github.com/nip10/openvalens/blob/main/docs/deployment.md) — platform (Coolify/Dokploy)
  deployments, readiness, cron and logging details, instance admission.
- [docs/integrations.md](https://github.com/nip10/openvalens/wiki/Integrations) — the optional provider adapters.
- [docs/ai-providers.md](https://github.com/nip10/openvalens/wiki/AI-providers) — AI provider selection (Anthropic or
  OpenAI-compatible) and its settings.
- [docs/security-csp.md](https://github.com/nip10/openvalens/blob/main/docs/security-csp.md) — the content security policy.

## Not covered yet

- Signed, published container images; installs build from source.
- A docs website. These Markdown pages come first; a site follows once they
  have been verified on a real install.

---

_This page is generated from [`docs/self-hosting/README.md`](https://github.com/nip10/openvalens/blob/main/docs/self-hosting/README.md). Edits made on the wiki are overwritten: change the source file through a pull request._
