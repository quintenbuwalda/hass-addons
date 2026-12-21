## [1.38.0] - 2026-12-21

## Security Fixes
This release contains security fixes for the following advisories. We strongly advise updating as soon as possible.
- Admin panel role changes [[GHSA-mjm7-vhfm-hjp7]](https://github.com/dani-garcia/vaultwarden/security/advisories/GHSA-mjm7-vhfm-hjp7) (**Medium**, 6.8)
- Account recovery enrollment [[GHSA-9f85-5g8x-mrr8]](https://github.com/dani-garcia/vaultwarden/security/advisories/GHSA-9f85-5g8x-mrr8) (**Medium**, 5.7)

These are private for now, pending CVE assignment and publishing at a later date.

## Upgrade notes
- **Web vault:** the bundled web vault is now v2026.11.5.
- **Client compatibility:** This update is required for clients 2026.12.0+. Accounts created with 1.38.0 and accounts upgraded to V2 encryption can't be used with clients older than 2026.10.1.
- **Account recovery:** `ENFORCE_SINGLE_ORG_WITH_RESET_PW_POLICY` now defaults to `true` to match Bitwarden. Set it to `false` to keep the old behaviour.

## What's new
- **V2 encryption:** support for Bitwarden's new account encryption, with newer algorithms and signing keys. New accounts will use V2 encryption by default, and clients will upgrade existing accounts in the future.
- **Log in with a passkey:** users can add passkeys in the web vault and log in with them instead of their email and master password. A passkey that supports encryption (PRF) also unlocks the vault. This works on the web vault and the Chrome, Edge and Opera extensions.
- **My Items:** with the `Enforce organization data ownership` policy on, every member gets their own My Items collection in the organization, and the apps offer to move their personal items there. Organizations that already had the policy on have to turn it off and on again to create these collections.
- **Sends:** a Send can be limited to specific people, using a verification code by email (needs SMTP). Organizations can restrict Sends with the new `Send controls` policy, including the email domains allowed for specific people.
- **Trusted device encryption for SSO:** with `SSO_TRUSTED_DEVICE_ENCRYPTION=true`, SSO users can trust a device. On a trusted device logging in with SSO also unlocks the vault, without needing a master password.
- **Custom roles (experimental):** enabled with `EXPERIMENTAL_CUSTOM_ROLES=true`.
  - Members can get the Custom role with any of the permissions "Manage users", "Manage groups", "Manage policies", "Manage account recovery", "Create new collections", "Edit any collection", "Delete any collection", "Access event logs", "Access import/export" and "Access reports".
  - Existing Managers are migrated to the Custom role when their permissions are changed.
  - Managers and their access to all collections keep working for now, but we recommend moving them to the Custom role. A future release will remove the Manager role and migrate the remaining Managers automatically.
  - One difference: a Custom member with "Manage all collections" manages every collection in the Admin Console, but their own vault only shows the collections assigned to them, and new collections aren't added there automatically.

## What's Changed
* Add Fill Assist feature flag in .env.template by @tom27052006 in https://github.com/dani-garcia/vaultwarden/pull/7928
* Sanitize query values in request logs by @dani-garcia in https://github.com/dani-garcia/vaultwarden/pull/7929
* [PR 1] Add experimental Custom Roles foundation by @tom27052006 in https://github.com/dani-garcia/vaultwarden/pull/7847
* Don't let OpenDAL create a missing config folder by @miquno in https://github.com/dani-garcia/vaultwarden/pull/7935
* Support blob-encrypted ciphers and match upstream's key id checks by @dani-garcia in https://github.com/dani-garcia/vaultwarden/pull/7764
* Implement V2 registration support by @dani-garcia in https://github.com/dani-garcia/vaultwarden/pull/7765
* Implement V2 key rotation support by @dani-garcia in https://github.com/dani-garcia/vaultwarden/pull/7766
* [PR 2] Add administrative cipher access for Custom Roles by @tom27052006 in https://github.com/dani-garcia/vaultwarden/pull/7938
* Move the cipher content mapping into its own function by @dani-garcia in https://github.com/dani-garcia/vaultwarden/pull/7952
* Run the Bitwarden SDK's live end-to-end tests against Vaultwarden by @dani-garcia in https://github.com/dani-garcia/vaultwarden/pull/7953
* [PR 3] Add collection permissions for Custom Roles by @tom27052006 in https://github.com/dani-garcia/vaultwarden/pull/7951
* Add macOS native credential sync to supported feature flags by @StarHzj in https://github.com/dani-garcia/vaultwarden/pull/7942
* Define threat model by @dani-garcia in https://github.com/dani-garcia/vaultwarden/pull/7957
* Speed up the workflows a bit by @dani-garcia in https://github.com/dani-garcia/vaultwarden/pull/7961
* [PR 4] Add Manage Users permission for Custom Roles by @tom27052006 in https://github.com/dani-garcia/vaultwarden/pull/7960
* [PR 5] Add group and policy permissions for Custom Roles by @tom27052006 in https://github.com/dani-garcia/vaultwarden/pull/7962
* V2 Encryption followups by @dani-garcia in https://github.com/dani-garcia/vaultwarden/pull/7963
* [PR 6] Add organization data access permissions for Custom Roles by @tom27052006 in https://github.com/dani-garcia/vaultwarden/pull/7964
* [PR 7] Add Manage Account Recovery permission for Custom Roles by @tom27052006 in https://github.com/dani-garcia/vaultwarden/pull/7965
* Align policy enforcement and status codes with Bitwarden by @tom27052006 in https://github.com/dani-garcia/vaultwarden/pull/7970
* Modernize Rust code and Fixes by @BlackDex in https://github.com/dani-garcia/vaultwarden/pull/7971
* Misc updates by @BlackDex in https://github.com/dani-garcia/vaultwarden/pull/7980
* Return an error instead of panicking on invalid attachment/cipher input by @dmolik in https://github.com/dani-garcia/vaultwarden/pull/7989
* Start support for sync (un)lock in 2026.11.0 onwards by @CRCinAU in https://github.com/dani-garcia/vaultwarden/pull/7986
* Add the Send controls policy (policy 21) by @tom27052006 in https://github.com/dani-garcia/vaultwarden/pull/7519
* More check for kdf_upgrade by @Timshel in https://github.com/dani-garcia/vaultwarden/pull/7855
* Don't fail login when push device registration fails by @maximilize in https://github.com/dani-garcia/vaultwarden/pull/7378
* Improve Playwright tests by @Timshel in https://github.com/dani-garcia/vaultwarden/pull/7752
* [Web 2026.11.0] Add the Autotype GA policy (policy 23) by @tom27052006 in https://github.com/dani-garcia/vaultwarden/pull/7994
* Support IPC on Web UI for sync (un)lock >= 2026.11.0 by @CRCinAU in https://github.com/dani-garcia/vaultwarden/pull/8000
* Align several API responses and request checks for 2026.11 by @dani-garcia in https://github.com/dani-garcia/vaultwarden/pull/8001
* Update web vault to v2026.11.0, Playwright tests and dependencies by @dani-garcia in https://github.com/dani-garcia/vaultwarden/pull/8002
* Misc updates and fixes by @BlackDex in https://github.com/dani-garcia/vaultwarden/pull/8006
* Accept v2 JIT set-password account keys without the client feature flag by @tom27052006 in https://github.com/dani-garcia/vaultwarden/pull/8014
* Update dependencies by @BlackDex in https://github.com/dani-garcia/vaultwarden/pull/8012
* Add login with passkey by @dani-garcia in https://github.com/dani-garcia/vaultwarden/pull/7968
* Some small Cargo.toml fixes by @BlackDex in https://github.com/dani-garcia/vaultwarden/pull/8016
* Speed up the admin users overview by @jb2barrels in https://github.com/dani-garcia/vaultwarden/pull/8007
* Implement Send event logging by @tom27052006 in https://github.com/dani-garcia/vaultwarden/pull/8005
* Fix/health feature flag by @mtylerb in https://github.com/dani-garcia/vaultwarden/pull/8011
* SSO: Verify that the userinfo subject matches the id_token subject by @fredrikekre in https://github.com/dani-garcia/vaultwarden/pull/7463
* Warn when dropping an untrusted client IP header by @weebl2000 in https://github.com/dani-garcia/vaultwarden/pull/7480
* Don't block the login response on the new-device email by @maximilize in https://github.com/dani-garcia/vaultwarden/pull/7381
* Add the shared folder routes of the cipher API by @tom27052006 in https://github.com/dani-garcia/vaultwarden/pull/8025
* Add My Items (default user collections) by @tom27052006 in https://github.com/dani-garcia/vaultwarden/pull/7776
* Add Sends email verification support by @Timshel in https://github.com/dani-garcia/vaultwarden/pull/7363
* Python env to generate docker images by @Timshel in https://github.com/dani-garcia/vaultwarden/pull/8031
* Add lastActivityDate to the device responses by @tom27052006 in https://github.com/dani-garcia/vaultwarden/pull/8030
* Keep the sessions when the KDF changes by @dani-garcia in https://github.com/dani-garcia/vaultwarden/pull/8046
* Add ssh-ecdsa to supported client feature flags by @TheVoidJulius in https://github.com/dani-garcia/vaultwarden/pull/8053
* Align Send Status Codes with upstream by @tom27052006 in https://github.com/dani-garcia/vaultwarden/pull/8066
* Use a two-digit day in the HTTP Expires date by @farisbasha in https://github.com/dani-garcia/vaultwarden/pull/8055
* Don't answer invalid_grant when the SSO provider is unreachable by @thejdubb02 in https://github.com/dani-garcia/vaultwarden/pull/7785
* Add the org key id, recovery upgrade token and two client flags by @dani-garcia in https://github.com/dani-garcia/vaultwarden/pull/8068
* Deduplicate edit/save collection member checks by @Timshel in https://github.com/dani-garcia/vaultwarden/pull/8059
* Misc updates and fixes by @dani-garcia in https://github.com/dani-garcia/vaultwarden/pull/8027
* Trusted device verification by @Timshel in https://github.com/dani-garcia/vaultwarden/pull/7769
* Load the events strictly before the continuation token by @Manoj7ar in https://github.com/dani-garcia/vaultwarden/pull/8058
* Make member, group and collection updates atomic by @tom27052006 in https://github.com/dani-garcia/vaultwarden/pull/8070
* Support "Specific people" and allowed domains in Send controls by @tom27052006 in https://github.com/dani-garcia/vaultwarden/pull/8043
* Minor clippy --tests fix by @Timshel in https://github.com/dani-garcia/vaultwarden/pull/8073
* Align collection and cipher permissions with Bitwarden by @tom27052006 in https://github.com/dani-garcia/vaultwarden/pull/8075
* Add a release dry run for labeled pull requests by @dani-garcia in https://github.com/dani-garcia/vaultwarden/pull/8077
* Update web vault to v2026.11.2, dependencies and fixes by @dani-garcia in https://github.com/dani-garcia/vaultwarden/pull/8090
* Refine threat model's scope based on usage by @dani-garcia in https://github.com/dani-garcia/vaultwarden/pull/8105
* Switch rustls to aws-lc-rs, ring deprecated by @Timshel in https://github.com/dani-garcia/vaultwarden/pull/8038
* Skip the user's collection lookup for the organization vault by @alessandrodiviz in https://github.com/dani-garcia/vaultwarden/pull/8108
* Fix passkey CSS for the new Passkeys tab by @tom27052006 in https://github.com/dani-garcia/vaultwarden/pull/8096
* Update web to v2026.11.5 add other small tweaks by @dani-garcia in https://github.com/dani-garcia/vaultwarden/pull/8112

## New Contributors
* @miquno made their first contribution in https://github.com/dani-garcia/vaultwarden/pull/7935
* @StarHzj made their first contribution in https://github.com/dani-garcia/vaultwarden/pull/7942
* @dmolik made their first contribution in https://github.com/dani-garcia/vaultwarden/pull/7989
* @CRCinAU made their first contribution in https://github.com/dani-garcia/vaultwarden/pull/7986
* @maximilize made their first contribution in https://github.com/dani-garcia/vaultwarden/pull/7378
* @jb2barrels made their first contribution in https://github.com/dani-garcia/vaultwarden/pull/8007
* @mtylerb made their first contribution in https://github.com/dani-garcia/vaultwarden/pull/8011
* @fredrikekre made their first contribution in https://github.com/dani-garcia/vaultwarden/pull/7463
* @weebl2000 made their first contribution in https://github.com/dani-garcia/vaultwarden/pull/7480
* @TheVoidJulius made their first contribution in https://github.com/dani-garcia/vaultwarden/pull/8053
* @farisbasha made their first contribution in https://github.com/dani-garcia/vaultwarden/pull/8055
* @thejdubb02 made their first contribution in https://github.com/dani-garcia/vaultwarden/pull/7785
* @Manoj7ar made their first contribution in https://github.com/dani-garcia/vaultwarden/pull/8058
* @alessandrodiviz made their first contribution in https://github.com/dani-garcia/vaultwarden/pull/8108

**Full Changelog**: https://github.com/dani-garcia/vaultwarden/compare/1.37.5...1.38.0

## [1.37.5] - 2026-11-02

## Security Fixes
This release contains security fixes for the following advisories. We strongly advise updating as soon as possible.
- Website icons [[GHSA-x9cq-f669-vrr4]](https://github.com/dani-garcia/vaultwarden/security/advisories/GHSA-x9cq-f669-vrr4) (**Medium**, 5.3)
- Emergency access [[GHSA-9pjj-f9g5-3x4c]](https://github.com/dani-garcia/vaultwarden/security/advisories/GHSA-9pjj-f9g5-3x4c) (**Medium**, 4.3)

These are private for now, pending CVE assignment and publishing at a later date.

## Note
This update is required for web vault 2026.7.1+ to turn two-step login methods on or off, and for 2026.9.0+ to take over an account through emergency access. Please update before reporting any issues with them.

## Upgrade notes
- **Web vault:** the bundled web vault is now v2026.10.1. If you serve your own web vault older than v2026.7.1, you might have compatibility issues.
- **Configuration:** invalid values now stop startup with an error. Numeric options have tighter types, so negative or too large values are rejected, for example above 65535 for `LOGIN_RATELIMIT_MAX_BURST`, `TRASH_AUTO_DELETE_DAYS`, `EVENTS_DAYS_RETAIN` or `SMTP_TIMEOUT`, or above 255 for `EMAIL_ATTEMPTS_LIMIT`. The rate limit `*_SECONDS` and `*_MAX_BURST` options, `DATABASE_TIMEOUT` and `DATABASE_IDLE_TIMEOUT` must be at least 1, `DATABASE_MIN_CONNS` can't be larger than `DATABASE_MAX_CONNS`, and `DUO_CONTEXT_PURGE_SCHEDULE` and `PURGE_INCOMPLETE_SSO_AUTH` must be empty or a valid cron expression.

## What's Changed
* Close WebSocket connections that stop responding by @Cassian433 in https://github.com/dani-garcia/vaultwarden/pull/7807
* Validate the Duo and SSO purge schedules on startup by @NotAFlightRisk in https://github.com/dani-garcia/vaultwarden/pull/7819
* docs: fix "runnning" typo in playwright README by @ump45nose in https://github.com/dani-garcia/vaultwarden/pull/7787
* docs: fix Playwright test env link by @dajiaohuang in https://github.com/dani-garcia/vaultwarden/pull/7739
* Fix group import to update groups on data change by @Jogius in https://github.com/dani-garcia/vaultwarden/pull/7671
* [Web 2026.9.0] Support new Emergency Access password payload by @tom27052006 in https://github.com/dani-garcia/vaultwarden/pull/7746
* [Web 2026.9.0] Support new account recovery password payload by @tom27052006 in https://github.com/dani-garcia/vaultwarden/pull/7747
* [web-v2026.7.1] 2FA userVerificationToken for Authenticator, Email and Duo by @Timshel in https://github.com/dani-garcia/vaultwarden/pull/7563
* Fix email 2FA for SSO logins on iOS and Android by @dani-garcia in https://github.com/dani-garcia/vaultwarden/pull/7827
* Update web-vault to v2026.8.0 by @dani-garcia in https://github.com/dani-garcia/vaultwarden/pull/7828
* Add revision_date to org policies by @will-lottkowitz-prism in https://github.com/dani-garcia/vaultwarden/pull/7571
* Add Windows desktop Autotype feature flags and policy support by @tom27052006 in https://github.com/dani-garcia/vaultwarden/pull/7808
* Add `biometrics-sdk-ipc` feature flag (closes #7812) by @cad0p in https://github.com/dani-garcia/vaultwarden/pull/7813
* Delete auth requests when deleting a user by @Cassian433 in https://github.com/dani-garcia/vaultwarden/pull/7837
* Add unsupported riscv64 architecture by @BlackDex in https://github.com/dani-garcia/vaultwarden/pull/7859
* api/icons: fix typos in the minimum PNG size comment by @ump45nose in https://github.com/dani-garcia/vaultwarden/pull/7867
* docs: fix connect-src description grammar by @ump45nose in https://github.com/dani-garcia/vaultwarden/pull/7866
* Update dependencies by @BlackDex in https://github.com/dani-garcia/vaultwarden/pull/7882
* Misc fixes regarding jobs and config by @BlackDex in https://github.com/dani-garcia/vaultwarden/pull/7858
* Send null org key for unconfirmed members in sync by @minchinweb in https://github.com/dani-garcia/vaultwarden/pull/7850
* Return stored manage flag for groups in collections/details by @deltatree in https://github.com/dani-garcia/vaultwarden/pull/7795
* Fix bulk cipher share response for SDK clients by @tom27052006 in https://github.com/dani-garcia/vaultwarden/pull/7831
* Upgrade to Rocket v0.5.2 by @BlackDex in https://github.com/dani-garcia/vaultwarden/pull/7890
* Fix typo in vaultwarden.env by @Arthurmeade12 in https://github.com/dani-garcia/vaultwarden/pull/7864
* Remove expired cookies from the icon cookie jar by @dani-garcia in https://github.com/dani-garcia/vaultwarden/pull/7905
* fix(attachments): enforce quota at v2 metadata reservation by @lucavb in https://github.com/dani-garcia/vaultwarden/pull/7450
* Align cipher org checks & attachment notification with upstream by @dani-garcia in https://github.com/dani-garcia/vaultwarden/pull/7906
* Document two feature flags in .env.template by @MichaelMuClaude in https://github.com/dani-garcia/vaultwarden/pull/7841
* Fix push device unregistration endpoint by @xkmttc in https://github.com/dani-garcia/vaultwarden/pull/7891
* Don't return internal error details in bulk member responses; gate SSO token logging by @tauanbinato in https://github.com/dani-garcia/vaultwarden/pull/7777
* [Web 2026.9.0] Add Fill Assist + Policy support by @tom27052006 in https://github.com/dani-garcia/vaultwarden/pull/7791
* Add registration email verification clicked endpoint by @tom27052006 in https://github.com/dani-garcia/vaultwarden/pull/7790
* Make 2FA remember duration configurable by @tom27052006 in https://github.com/dani-garcia/vaultwarden/pull/7421
* Bump user revision once for bulk cipher move by @MichaelMuClaude in https://github.com/dani-garcia/vaultwarden/pull/7840
* Send logout notification when deleting a user by @Cassian433 in https://github.com/dani-garcia/vaultwarden/pull/7839
* Two small fixes for upstream parity by @dani-garcia in https://github.com/dani-garcia/vaultwarden/pull/7918
* Add missing HTTP auth and policy revocation audit events by @tom27052006 in https://github.com/dani-garcia/vaultwarden/pull/7919
* Clippy fixes, crate and web-vault updates by @BlackDex in https://github.com/dani-garcia/vaultwarden/pull/7920
* Escape request values in log messages by @dani-garcia in https://github.com/dani-garcia/vaultwarden/pull/7921

## New Contributors
* @Cassian433 made their first contribution in https://github.com/dani-garcia/vaultwarden/pull/7807
* @NotAFlightRisk made their first contribution in https://github.com/dani-garcia/vaultwarden/pull/7819
* @ump45nose made their first contribution in https://github.com/dani-garcia/vaultwarden/pull/7787
* @dajiaohuang made their first contribution in https://github.com/dani-garcia/vaultwarden/pull/7739
* @Jogius made their first contribution in https://github.com/dani-garcia/vaultwarden/pull/7671
* @will-lottkowitz-prism made their first contribution in https://github.com/dani-garcia/vaultwarden/pull/7571
* @minchinweb made their first contribution in https://github.com/dani-garcia/vaultwarden/pull/7850
* @deltatree made their first contribution in https://github.com/dani-garcia/vaultwarden/pull/7795
* @Arthurmeade12 made their first contribution in https://github.com/dani-garcia/vaultwarden/pull/7864
* @lucavb made their first contribution in https://github.com/dani-garcia/vaultwarden/pull/7450
* @MichaelMuClaude made their first contribution in https://github.com/dani-garcia/vaultwarden/pull/7841
* @xkmttc made their first contribution in https://github.com/dani-garcia/vaultwarden/pull/7891
* @tauanbinato made their first contribution in https://github.com/dani-garcia/vaultwarden/pull/7777

**Full Changelog**: https://github.com/dani-garcia/vaultwarden/compare/1.37.4...1.37.5

## [1.37.4] - 2026-10-06

## Security Fixes
This release contains security fixes for the following advisories. We strongly advise updating as soon as possible.
- Organization member revocation [[GHSA-69q9-v8p6-xvx3]](https://github.com/dani-garcia/vaultwarden/security/advisories/GHSA-69q9-v8p6-xvx3) (**High**, 8.1)
- Two-factor authentication [[GHSA-7jg8-8m5x-6j9r]](https://github.com/dani-garcia/vaultwarden/security/advisories/GHSA-7jg8-8m5x-6j9r) (**Medium**, 6.8)
- Organization invitations [[GHSA-v576-3wvq-xh3c]](https://github.com/dani-garcia/vaultwarden/security/advisories/GHSA-v576-3wvq-xh3c) (**Medium**, 6.8)
- Attachments [[GHSA-q5x6-grh5-fqgc]](https://github.com/dani-garcia/vaultwarden/security/advisories/GHSA-q5x6-grh5-fqgc) (**Medium**, 6.5)
- Organization event logs [[GHSA-64mc-4p6f-r7x9]](https://github.com/dani-garcia/vaultwarden/security/advisories/GHSA-64mc-4p6f-r7x9) (**Medium**, 4.3)
- Cipher sharing [[GHSA-7ccc-c43j-4p36]](https://github.com/dani-garcia/vaultwarden/security/advisories/GHSA-7ccc-c43j-4p36) (**Medium**, 4.3)
- Organization API key [[GHSA-qwx4-wcv4-mpcv]](https://github.com/dani-garcia/vaultwarden/security/advisories/GHSA-qwx4-wcv4-mpcv) (**Low**, 3.8)
- Additional dependency updates and minor security enhancements

These are private for now, pending CVE assignment and publishing at a later date.

> [!NOTE]
> If an organization has Admins you don't fully trust, consider rotating its API key after updating (Admin Console → Settings → Rotate API key). Before this release, Admins could also view the key.

## Upgrade notes
- **Reverse proxies:** with `IP_HEADER=X-Forwarded-For`, the client IP is now the rightmost address that isn't in `IP_HEADER_TRUSTED_PROXIES` (it used to be the leftmost). If you have several proxies in a row, for example a CDN in front of nginx, add all of them to `IP_HEADER_TRUSTED_PROXIES`. Otherwise the address of the proxy in front is used for rate limiting and logs.
- **Sends:** `bw send receive` on CLI 2026.4.2 and older no longer works, the same as against Bitwarden's own servers since v2026.8.0. Creating and managing Sends works on all clients.
- **Feature flags:** these flags were removed because no client reads them anymore: `ssh-agent`, `ssh-key-vault-item`, `mutual-tls`, `anon-addy-self-host-alias`, `simple-login-self-host-alias`, `pm-25373-windows-biometrics-v2`, `pm-26340-linux-biometrics-v2`, `desktop-ui-migration-milestone-1` to `-4`, `cxp-import-mobile` and `cxp-export-mobile`. If `EXPERIMENTAL_CLIENT_FEATURE_FLAGS` still lists one of them, startup logs a warning and saving settings in the admin panel fails until it's removed.
- **Duo:** `DUO_USE_IFRAME` (the deprecated Traditional Prompt) is removed and ignored if set.
- **Custom templates:** there's a new email template, `email/recover_twofactor`, sent after a login with a two-step recovery code.
- The legacy `POST /identity/accounts/register` and `POST /api/accounts/prelogin` endpoints are removed. No current client uses them.

## What's Changed
* [Web 2026.9.0] Support the vault banner policy by @tom27052006 in https://github.com/dani-garcia/vaultwarden/pull/7748
* Add support for basic auth response client feature flag by @tom27052006 in https://github.com/dani-garcia/vaultwarden/pull/7745
* [web-v2026.8.1] store the user key ID by @Timshel in https://github.com/dani-garcia/vaultwarden/pull/7693
* Add organizationsNew and policiesNew to sync response by @tom27052006 in https://github.com/dani-garcia/vaultwarden/pull/7666
* Add `pm-32009-new-item-types` feature flag by @bdd in https://github.com/dani-garcia/vaultwarden/pull/7478
* Update Crates, GHA and JS by @BlackDex in https://github.com/dani-garcia/vaultwarden/pull/7751
* Add `pm-34171-card-scanner` feature flag by @bdd in https://github.com/dani-garcia/vaultwarden/pull/7477
* set user_created bool for each separate invitation by @stefan0xC in https://github.com/dani-garcia/vaultwarden/pull/7753
* Fix revoked org members retaining access to org ciphers by @abhiShandy in https://github.com/dani-garcia/vaultwarden/pull/7554
* Ensure all user checked routes are confirmed by @dani-garcia in https://github.com/dani-garcia/vaultwarden/pull/7763
* Fix cortex-a53 build issues when using xx-cargo by @BlackDex in https://github.com/dani-garcia/vaultwarden/pull/7774
* Add `undetermined-cipher-scenario-logic` feature flag (closes #7801) by @cad0p in https://github.com/dani-garcia/vaultwarden/pull/7802
* Add Windows native credential sync to supported feature flags by @KingIronMan2011 in https://github.com/dani-garcia/vaultwarden/pull/7798
* Hide the whole change-email section when EMAIL_CHANGE_ALLOWED is false by @tom27052006 in https://github.com/dani-garcia/vaultwarden/pull/7759
* Fix Clippy warnings across all targets by @tom27052006 in https://github.com/dani-garcia/vaultwarden/pull/7782
* Admin reset: 2fa email fallback need a verified email by @Timshel in https://github.com/dani-garcia/vaultwarden/pull/7770
* Sends cleanup: remove legacy endpoints and align with upstream by @dani-garcia in https://github.com/dani-garcia/vaultwarden/pull/7806
* Remove legacy API endpoints and compatibility code by @dani-garcia in https://github.com/dani-garcia/vaultwarden/pull/7809
* Align API with upstream and remove unwraps by @dani-garcia in https://github.com/dani-garcia/vaultwarden/pull/7810
* Update crates, Rust and other dependencies by @BlackDex in https://github.com/dani-garcia/vaultwarden/pull/7814

## New Contributors
* @bdd made their first contribution in https://github.com/dani-garcia/vaultwarden/pull/7478
* @abhiShandy made their first contribution in https://github.com/dani-garcia/vaultwarden/pull/7554
* @cad0p made their first contribution in https://github.com/dani-garcia/vaultwarden/pull/7802
* @KingIronMan2011 made their first contribution in https://github.com/dani-garcia/vaultwarden/pull/7798

**Full Changelog**: https://github.com/dani-garcia/vaultwarden/compare/1.37.3...1.37.4

## [1.37.3] - 2026-09-14

## What's Changed
* Fix password change with newer web-vault by @BlackDex in https://github.com/dani-garcia/vaultwarden/pull/7634
* chore: remove duplicate "the" in ciphers.rs comment by @mvanhorn in https://github.com/dani-garcia/vaultwarden/pull/7254
* Ignore reset-password auto-enroll when mail is disabled by @xhon-pelushi in https://github.com/dani-garcia/vaultwarden/pull/7585
* Fix migration for MariaDB 12.2.2 by @Timshel in https://github.com/dani-garcia/vaultwarden/pull/7265
* Add SSO_SIGNUPS_ALLOWED by @Timshel in https://github.com/dani-garcia/vaultwarden/pull/7272
* log_event take enum parameter not i32 by @Timshel in https://github.com/dani-garcia/vaultwarden/pull/7656
* Misc Updates by @BlackDex in https://github.com/dani-garcia/vaultwarden/pull/7676
* Update rust docker version by @dani-garcia in https://github.com/dani-garcia/vaultwarden/pull/7689
* Fix organization import failing with missing field groups by @tom27052006 in https://github.com/dani-garcia/vaultwarden/pull/7699
* Add `pm-32413-multi-client-password-management` feature flag by @tom27052006 in https://github.com/dani-garcia/vaultwarden/pull/7677
* Log IP/username on two-factor email-login credential failures by @crahn in https://github.com/dani-garcia/vaultwarden/pull/7654
* Support admin reset 2fa by @Timshel in https://github.com/dani-garcia/vaultwarden/pull/7435
* fix(security): revoke 2FA remember tokens when credentials or 2FA change by @BryanFRD in https://github.com/dani-garcia/vaultwarden/pull/7682
* fix(security): rate limit prelogin and auth request endpoints by @BryanFRD in https://github.com/dani-garcia/vaultwarden/pull/7681
* fix: Correct invalid comment syntax in .dockerignore by @niniconi in https://github.com/dani-garcia/vaultwarden/pull/7274
* Update Rust and adjust DockerSettings by @BlackDex in https://github.com/dani-garcia/vaultwarden/pull/7690
* Route service clients through shared HTTP setup by @txase in https://github.com/dani-garcia/vaultwarden/pull/7639
* Fix iOS registration token response by @tom27052006 in https://github.com/dani-garcia/vaultwarden/pull/7714
* Use insert_into when possible by @Timshel in https://github.com/dani-garcia/vaultwarden/pull/6437
* Fix archiveDate update by @BlackDex in https://github.com/dani-garcia/vaultwarden/pull/7722

## New Contributors
* @mvanhorn made their first contribution in https://github.com/dani-garcia/vaultwarden/pull/7254
* @xhon-pelushi made their first contribution in https://github.com/dani-garcia/vaultwarden/pull/7585
* @crahn made their first contribution in https://github.com/dani-garcia/vaultwarden/pull/7654
* @BryanFRD made their first contribution in https://github.com/dani-garcia/vaultwarden/pull/7682
* @niniconi made their first contribution in https://github.com/dani-garcia/vaultwarden/pull/7274

**Full Changelog**: https://github.com/dani-garcia/vaultwarden/compare/1.37.2...1.37.3

## [1.37.2] - 2026-08-30

## Note

This update is required for support with clients with version 2026.8.0+, please update before reporting any issues with them.

> [!IMPORTANT]
> Also read #7615 for more details if you still have client issues!

## What's Changed
* Fix Debian cross-linking with xx-cargo by @alexliluz in https://github.com/dani-garcia/vaultwarden/pull/7524
* Fix playwright test by @Timshel in https://github.com/dani-garcia/vaultwarden/pull/7548
* Misc fixes and updates by @BlackDex in https://github.com/dani-garcia/vaultwarden/pull/7558
* Include user email in successful login logs by @lmogthb in https://github.com/dani-garcia/vaultwarden/pull/7496
* Fix sendmail executable permission check by @p-boenisch in https://github.com/dani-garcia/vaultwarden/pull/7483
* add dummy revisionDate by @stefan0xC in https://github.com/dani-garcia/vaultwarden/pull/7608

## New Contributors
* @alexliluz made their first contribution in https://github.com/dani-garcia/vaultwarden/pull/7524
* @lmogthb made their first contribution in https://github.com/dani-garcia/vaultwarden/pull/7496
* @p-boenisch made their first contribution in https://github.com/dani-garcia/vaultwarden/pull/7483

**Full Changelog**: https://github.com/dani-garcia/vaultwarden/compare/1.37.1...1.37.2


