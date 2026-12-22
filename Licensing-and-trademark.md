# Licensing and trademark

**Applies to:** OpenValens 1.5.0 · Last updated: 2026-10-24

A summary for people who run OpenValens. The licence texts and the trademark
policy are what count; this page does not replace them and is not legal
advice.

## Licence

OpenValens is free software under the
[GNU Affero General Public License v3.0 or later](https://github.com/nip10/openvalens/blob/main/LICENSE)
(AGPL-3.0-or-later), with an
[additional permission for app-store distribution](https://github.com/nip10/openvalens/blob/main/LICENSE-APP-STORE).
Copies of both are also in [`LICENSES/`](https://github.com/nip10/openvalens/tree/main/LICENSES), and
[`REUSE.toml`](https://github.com/nip10/openvalens/blob/main/REUSE.toml) applies them to every file in the repository.

What that means for a self-hoster:

- **Running it unmodified** needs nothing beyond keeping the licence notices.
  (If you offer it to others as a service, also read the trademark section.)
- **Running a modified version that other people use over the network**
  triggers AGPL section 13: you must offer those users the corresponding
  source of your modified version, for example with a link to a public
  repository of your fork. Set `SOURCE_CODE_URL` in `deploy/.env` to that
  repository: the web and mobile apps show it under Settings → About.
- **Distributing** the software or a modified version (including container
  images you publish) requires providing the source under the same licence.
- **App-store builds** of the mobile app may be distributed through stores
  whose terms would otherwise conflict with the AGPL, provided the exact source
  is available for free elsewhere and the app or its listing says where
  ([LICENSE-APP-STORE](https://github.com/nip10/openvalens/blob/main/LICENSE-APP-STORE)).

Contributions are accepted under the same terms with a DCO sign-off
([CONTRIBUTING.md](https://github.com/nip10/openvalens/blob/main/CONTRIBUTING.md#licensing-and-sign-off-dco)).

## Trademark

The licence covers the code, not the name. The
[trademark policy](https://github.com/nip10/openvalens/blob/main/TRADEMARK.md) sets out how the **OpenValens** name and
logo may be used. In short, for operators:

- Unmodified official releases may be redistributed under the name, and a
  self-hosted instance may show a "Powered by OpenValens" link.
- A **modified build or fork**, an app-store build not made from an official
  release tag, and **any hosted, multi-tenant or paid service you offer to
  others** must use a different name. You may say it is "based on
  OpenValens".
- Do not use the marks in app names, package identifiers or domain names, and
  do not imply the project endorses you or attribute medical claims to it.

Ask on the repository (a discussion or issue) when in doubt.

---

_This page is generated from [`docs/self-hosting/licensing.md`](https://github.com/nip10/openvalens/blob/main/docs/self-hosting/licensing.md). Edits made on the wiki are overwritten: change the source file through a pull request._
