# Changelog

Releases of this fork (`6.0.1-pN` tags on the `6.0-restruct` branch, CMS 6). Upstream's own changes are in the [upstream releases](https://github.com/silverstripe/silverstripe-webauthn-authenticator/releases).

## 6.0.1-p2 - 2026-12-15

### Fixed

- A member with neither first name nor surname got an HTTP 500 when registering or using a security key: `CredentialRepositoryProviderTrait::getUserEntity()` passed `Member::getName()` (null for such a member) to webauthn-lib, which requires a string (`TypeError`). The user entity's name and display name now fall back to the email, then to the member ID, and are never empty. The new `getUserEntityName()` can be overridden for another choice.

## 6.0.1-p1 - 2026-11-25

### Changed

- `web-auth/webauthn-lib ^5.3.13` instead of `^4.4`, where the 2026 advisories against webauthn-lib are fixed. Registrations stored by webauthn-lib 4 keep working. Details in the [README](README.md#what-changed).
