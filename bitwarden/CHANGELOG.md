# Changelog

## 1.38.0

### Changelog

- Check upstream https://github.com/dani-garcia/vaultwarden/releases/tag/1.38.0

### Security Fixes

This release contains security fixes for the following advisories. We strongly advise updating as soon as possible.

- Admin panel role changes [GHSA-mjm7-vhfm-hjp7] (Medium, 6.8)
- Account recovery enrollment [GHSA-9f85-5g8x-mrr8] (Medium, 5.7)

These are private for now, pending CVE assignment and publishing at a later date.

### Upgrade notes

- Web vault: the bundled web vault is now v2026.11.5.
- Client compatibility: this update is required for clients 2026.12.0+. Accounts created with 1.38.0 and accounts upgraded to V2 encryption can't be used with clients older than 2026.10.1.
- Account recovery: `ENFORCE_SINGLE_ORG_WITH_RESET_PW_POLICY` now defaults to `true` to match Bitwarden. To keep the old behaviour, add it to the `env_vars` option:

  ```yaml
  env_vars:
    - name: ENFORCE_SINGLE_ORG_WITH_RESET_PW_POLICY
      value: "false"
  ```

### What's new

- V2 encryption: support for Bitwarden's new account encryption, with newer algorithms and signing keys. New accounts use V2 encryption by default, and clients will upgrade existing accounts in the future.
- Log in with a passkey: users can add passkeys in the web vault and log in with them instead of their email and master password. A passkey that supports encryption (PRF) also unlocks the vault. This works on the web vault and the Chrome, Edge and Opera extensions.
- My Items: with the `Enforce organization data ownership` policy on, every member gets their own My Items collection in the organization. Organizations that already had the policy on have to turn it off and on again to create these collections.
- Sends: a Send can be limited to specific people, who confirm with a code sent by email (needs SMTP). Organizations can restrict Sends with the new `Send controls` policy.
- Trusted device encryption for SSO: set `SSO_TRUSTED_DEVICE_ENCRYPTION` to `true` in `env_vars` to let SSO users trust a device and unlock the vault without a master password.
- Custom roles (experimental): set `EXPERIMENTAL_CUSTOM_ROLES` to `true` in `env_vars`. Managers keep working for now, but a future release will migrate them to the Custom role.

### What's Changed

- Add Fill Assist feature flag in .env.template
- Sanitize query values in request logs
- [PR 1] Add experimental Custom Roles foundation
- Don't let OpenDAL create a missing config folder
- Support blob-encrypted ciphers and match upstream's key id checks
- Implement V2 registration support
- Implement V2 key rotation support
- [PR 2] Add administrative cipher access for Custom Roles
- Move the cipher content mapping into its own function
- Run the Bitwarden SDK's live end-to-end tests against Vaultwarden
- [PR 3] Add collection permissions for Custom Roles
- Add macOS native credential sync to supported feature flags
- Define threat model
- Speed up the workflows a bit
- [PR 4] Add Manage Users permission for Custom Roles
- [PR 5] Add group and policy permissions for Custom Roles
- V2 Encryption followups
- [PR 6] Add organization data access permissions for Custom Roles
- [PR 7] Add Manage Account Recovery permission for Custom Roles
- Align policy enforcement and status codes with Bitwarden
- Modernize Rust code and Fixes
- Misc updates
- Return an error instead of panicking on invalid attachment/cipher input
- Start support for sync (un)lock in 2026.11.0 onwards
- Add the Send controls policy (policy 21)
- More check for kdf_upgrade
- Don't fail login when push device registration fails
- Improve Playwright tests
- [Web 2026.11.0] Add the Autotype GA policy (policy 23)
- Support IPC on Web UI for sync (un)lock >= 2026.11.0
- Align several API responses and request checks for 2026.11
- Update web vault to v2026.11.0, Playwright tests and dependencies
- Misc updates and fixes
- Accept v2 JIT set-password account keys without the client feature flag
- Update dependencies
- Add login with passkey
- Some small Cargo.toml fixes
- Speed up the admin users overview
- Implement Send event logging
- Fix/health feature flag
- SSO: Verify that the userinfo subject matches the id_token subject
- Warn when dropping an untrusted client IP header
- Don't block the login response on the new-device email
- Add the shared folder routes of the cipher API
- Add My Items (default user collections)
- Add Sends email verification support
- Python env to generate docker images
- Add lastActivityDate to the device responses
- Keep the sessions when the KDF changes
- Add ssh-ecdsa to supported client feature flags
- Align Send Status Codes with upstream
- Use a two-digit day in the HTTP Expires date
- Don't answer invalid_grant when the SSO provider is unreachable
- Add the org key id, recovery upgrade token and two client flags
- Deduplicate edit/save collection member checks
- Misc updates and fixes
- Trusted device verification
- Load the events strictly before the continuation token
- Make member, group and collection updates atomic
- Support "Specific people" and allowed domains in Send controls
- Minor clippy --tests fix
- Align collection and cipher permissions with Bitwarden
- Add a release dry run for labeled pull requests
- Update web vault to v2026.11.2, dependencies and fixes
- Refine threat model's scope based on usage
- Switch rustls to aws-lc-rs, ring deprecated
- Skip the user's collection lookup for the organization vault
- Fix passkey CSS for the new Passkeys tab
- Update web to v2026.11.5 add other small tweaks

## 1.37.5.1

Vaultwarden stays at 1.37.5. This release updates the packages in the add-on image.

### Security updates

- nginx 1.26.3-3+deb13u12 (from Debian trixie-security)
- PostgreSQL client library (libpq5) 17.12-0+deb13u1 (from Debian trixie-security)

### Other changes

- MariaDB client library 1:11.8.9+ds-0+deb13u1
- Base image ghcr.io/hassio-addons/debian-base 9.6.0
- The s6 service bundle moved to its new location. This removes the deprecation warning on every start and keeps the add-on working with the next major s6-overlay release.

## 1.37.5

### Changelog

- Check upstream https://github.com/dani-garcia/vaultwarden/releases/tag/1.37.5

### Security Fixes

This release contains security fixes for the following advisories. We strongly advise updating as soon as possible.

Website icons [GHSA-x9cq-f669-vrr4] (Medium, 5.3)
Emergency access [GHSA-9pjj-f9g5-3x4c] (Medium, 4.3)
These are private for now, pending CVE assignment and publishing at a later date.

### Note

This update is required for web vault 2026.7.1+ to turn two-step login methods on or off, and for 2026.9.0+ to take over an account through emergency access. Please update before reporting any issues with them.

### Upgrade notes

- Web vault: the bundled web vault is now v2026.10.1. If you serve your own web vault older than v2026.7.1, you might have compatibility issues.
- Configuration: invalid values now stop startup with an error. Numeric options have tighter types, so negative or too large values are rejected, for example above 65535 for LOGIN_RATELIMIT_MAX_BURST, TRASH_AUTO_DELETE_DAYS, EVENTS_DAYS_RETAIN or SMTP_TIMEOUT, or above 255 for EMAIL_ATTEMPTS_LIMIT. The rate limit *_SECONDS and *_MAX_BURST options, DATABASE_TIMEOUT and DATABASE_IDLE_TIMEOUT must be at least 1, DATABASE_MIN_CONNS can't be larger than DATABASE_MAX_CONNS, and DUO_CONTEXT_PURGE_SCHEDULE and PURGE_INCOMPLETE_SSO_AUTH must be empty or a valid cron expression.

### What's Changed

- Close WebSocket connections that stop responding
- Validate the Duo and SSO purge schedules on startup
- docs: fix "runnning" typo in playwright README
- docs: fix Playwright test env link
- Fix group import to update groups on data change
- [Web 2026.9.0] Support new Emergency Access password payload
- [Web 2026.9.0] Support new account recovery password payload
- [web-v2026.7.1] 2FA userVerificationToken for Authenticator, Email and Duo
- Fix email 2FA for SSO logins on iOS and Android
- Update web-vault to v2026.8.0
- Add revision_date to org policies
- Add Windows desktop Autotype feature flags and policy support
- Add biometrics-sdk-ipc feature flag (closes #7812)
- Delete auth requests when deleting a user
- Add unsupported riscv64 architecture
- api/icons: fix typos in the minimum PNG size comment
- docs: fix connect-src description grammar
- Update dependencies
- Misc fixes regarding jobs and config
- Send null org key for unconfirmed members in sync
- Return stored manage flag for groups in collections/details
- Fix bulk cipher share response for SDK clients
- Upgrade to Rocket v0.5.2
- Fix typo in vaultwarden.env
- Remove expired cookies from the icon cookie jar
- fix(attachments): enforce quota at v2 metadata reservation
- Align cipher org checks & attachment notification with upstream
- Document two feature flags in .env.template
- Fix push device unregistration endpoint
- Don't return internal error details in bulk member responses; gate SSO token logging
- [Web 2026.9.0] Add Fill Assist + Policy support
- Add registration email verification clicked endpoint
- Make 2FA remember duration configurable
- Bump user revision once for bulk cipher move
- Send logout notification when deleting a user
- Two small fixes for upstream parity
- Add missing HTTP auth and policy revocation audit events
- Clippy fixes, crate and web-vault updates
- Escape request values in log messages
