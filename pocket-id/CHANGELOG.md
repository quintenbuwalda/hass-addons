## [3.4.0] - 2026-12-24

> [!WARNING]  
> Coming from v2? v3 has some breaking changes, please follow the [migration guide](https://pocket-id.org/docs/setup/upgrade-to-v3).

This release once again includes many security improvements. We recently got access to Anthropic's [OSS Scanner](https://github.com/anthropics/oss-scanner), and we aim to fix every reported issue we consider valid, even though most of them only affect edge cases.

### Features

- add optional coordinator to the Helm chart to run more than 4 replicas ([\#2035](https://github.com/pocket-id/pocket-id/pull/2035) by @stonith404)

### Bug Fixes

- replicas starting together on an empty Postgres database can fail to create the built-in API ([1622513](https://github.com/pocket-id/pocket-id/commit/162251382a5083540387e690eaddc76d9209d494) by @stonith404)
- wait for Postgres at startup instead of exiting while it's unreachable ([6854c65](https://github.com/pocket-id/pocket-id/commit/6854c656a0e58fe6da0afa0623ced861a3e934ef) by @stonith404)
- external network filter in the audit log shows no entries ([26575d3](https://github.com/pocket-id/pocket-id/commit/26575d36b548aa3e4fc32199da74a17790d59979) by @stonith404)
- merge patches with many members can block the database ([ee28dc7](https://github.com/pocket-id/pocket-id/commit/ee28dc7e01d5ad2fc89d7ffd860629c657b7785c) by @stonith404)
- group custom claims with many values can block the database ([2cd43f6](https://github.com/pocket-id/pocket-id/commit/2cd43f6c9403f75de7e2e6d2a99999406fe6c5ee) by @stonith404)
- callback URLs without a path match every path of the host ([5583745](https://github.com/pocket-id/pocket-id/commit/558374508d012335e6fbbdc570245f1e746046c2) by @stonith404)
- limit the length of API key descriptions and the number of keys per user ([ae8889d](https://github.com/pocket-id/pocket-id/commit/ae8889d39d5f6b5f0df42df3e1c07db35605b551) by @stonith404)
- limit the length of validated lists in request bodies ([0933291](https://github.com/pocket-id/pocket-id/commit/0933291df73133b243d921fc7ec1b06abe585e28) by @stonith404)
- a panic in an MCP tool ends the whole process ([d8c237d](https://github.com/pocket-id/pocket-id/commit/d8c237d02e37f8ea4b30772deec3b2b78010983c) by @stonith404)
- reject JSON-RPC batches on the MCP endpoint ([fba0c2c](https://github.com/pocket-id/pocket-id/commit/fba0c2c5572b6556eb2f925038056cd1aac231a6) by @stonith404)
- appearance settings can inject CSS into every page ([7ae58dc](https://github.com/pocket-id/pocket-id/commit/7ae58dc83ce250d5031b4d15c0eb0bacabefc1b9) by @stonith404)
- metadata document clients can skip the consent for Pocket ID's own API ([0b2cd56](https://github.com/pocket-id/pocket-id/commit/0b2cd563db16628da52516e7c5bb44d3f0278701) by @stonith404)
- a telemetry payload of many empty batches grows to a multiple of its size ([60f67a4](https://github.com/pocket-id/pocket-id/commit/60f67a4b767ffcea766a3cf3141374aa26b3f341) by @stonith404)
- a user can register passkeys without a limit on the CPU time it takes ([d6e6a15](https://github.com/pocket-id/pocket-id/commit/d6e6a150526fdee5a908833303298ee54f4d2c65) by @stonith404)
- connections that withhold their body or stay idle are never closed ([4c18032](https://github.com/pocket-id/pocket-id/commit/4c1803227b25f8d53911bee342b00837e341f8df) by @stonith404)
- a user can store an unlimited number of passkeys ([210e766](https://github.com/pocket-id/pocket-id/commit/210e7668340127ca4e5cfbe3b2ef1ad6fb80e580) by @stonith404)
- anyone can store large pushed authorization requests ([217b484](https://github.com/pocket-id/pocket-id/commit/217b484b68a822694cf4bb400b392ea6e7f47d25) by @stonith404)
- anyone can store large device authorization requests ([46b6af4](https://github.com/pocket-id/pocket-id/commit/46b6af435c32f1ab7ed33a940d90e2ea897ff60b) by @stonith404)
- requests with a wrong secret for a client from v1 or v2 can use all CPU cores ([20b7a4b](https://github.com/pocket-id/pocket-id/commit/20b7a4b7909f991122db88b4ec8d122406d45066) by @stonith404)
- a SCIM provider that fails every deletion can use up the memory ([087a597](https://github.com/pocket-id/pocket-id/commit/087a5974384919b3f5c637e51e4a4fe9aff014c3) by @stonith404)
- an LDAP group member outside the user filter passes its membership to a user of the same name ([c45ec9e](https://github.com/pocket-id/pocket-id/commit/c45ec9eb82b3c252cfc5743ad560539d2641beaa) by @stonith404)
- a SCIM provider can use up the memory with its responses to created users ([089fe3e](https://github.com/pocket-id/pocket-id/commit/089fe3e2d9bd0bbb25f45454e333394287fa3bbb) by @stonith404)
- a SCIM listing with millions of empty items takes a multiple of its size in memory ([b73b5b3](https://github.com/pocket-id/pocket-id/commit/b73b5b3d4a1ab733afb0dc203f588fad5d42d76d) by @stonith404)
- signing out loads every stored token of the session's grants into memory ([3ed6fb1](https://github.com/pocket-id/pocket-id/commit/3ed6fb1e18e7b2b195a4bb8a880ecef342fac977) by @stonith404)
- a failed import lets the first visitor set up an admin account ([299b0a7](https://github.com/pocket-id/pocket-id/commit/299b0a7d0e929dea5bea3130f4c117acdbba56cb) by @stonith404)
- a NUL byte in one LDAP user's name stops the sync for everyone on Postgres ([75d2e9c](https://github.com/pocket-id/pocket-id/commit/75d2e9c5088e86877c520f4f7222ff89f988f990) by @stonith404)
- only trust proxies in private IP ranges by default in the Helm chart ([92e3383](https://github.com/pocket-id/pocket-id/commit/92e338335369c62435cb6dfea7ad130a92c1e2d5) by @stonith404)
- signed-in users behind the same IP share rate limits ([057a3bb](https://github.com/pocket-id/pocket-id/commit/057a3bb45010d43d8c832c319fc1e00013fab01e) by @stonith404)
- a stalled request can change a client after it gained access to Pocket ID's own API ([3680377](https://github.com/pocket-id/pocket-id/commit/368037772bc2660bfefd03a5ff4b58fdc043edb8) by @stonith404)
- an upload can block the profile picture upload ([f0a976f](https://github.com/pocket-id/pocket-id/commit/f0a976f80504f7540203f023f4ccb694acbd2391) by @stonith404)
- only let login codes from an admin or the CLI add a passkey to an admin's account ([493a288](https://github.com/pocket-id/pocket-id/commit/493a288d9729a3cb0052665707fad5b3aa21ccb1) by @stonith404)
- explain that write access to users can be enough to sign in as them ([cf9b837](https://github.com/pocket-id/pocket-id/commit/cf9b837a5d64f165d2cd804a1c870a6a864dfcd2) by @stonith404)
- a sign-in approved on another device is reported as a login code ([e67238a](https://github.com/pocket-id/pocket-id/commit/e67238a92e2b71d2a2dce00036f5faadce463183) by @stonith404)
- startup doesn't wait for Postgres behind PgBouncer ([02e323f](https://github.com/pocket-id/pocket-id/commit/02e323f326dca6a0a1338f6239571f792e2442e5) by @stonith404)
- login codes are sent to email addresses nobody has confirmed ([90b9e76](https://github.com/pocket-id/pocket-id/commit/90b9e7666248b95b692a06eb979bd11666f28273) by @stonith404)
- only the first federated credential of an issuer is used ([f1d639a](https://github.com/pocket-id/pocket-id/commit/f1d639ad39999c2b6ac013c6d8c17b4e0fa19a16) by @stonith404)

### Other

- bump go to v1.27.5 ([99dd9a2](https://github.com/pocket-id/pocket-id/commit/99dd9a2c76289690462c38959a5a172ff70bcb6f) by @stonith404)
- update francis to v0.4.2 ([\#2037](https://github.com/pocket-id/pocket-id/pull/2037) by @ItalyPaleAle)
- retry pushing the Helm chart ([6fd3016](https://github.com/pocket-id/pocket-id/commit/6fd30167e615365a6765e93ed2bac37778667148) by @stonith404)
- disallow NULL in columns the app always sets ([6a65c92](https://github.com/pocket-id/pocket-id/commit/6a65c92c0056a022d181963f749f033b7275c98e) by @stonith404)
- let fosite ignore authorize parameters that were not pushed ([1ad7ba6](https://github.com/pocket-id/pocket-id/commit/1ad7ba6d05ef51e18082a9b62d4507f714b8b85f) by @stonith404)
- check the size of stored authorization requests only once ([90dfdd6](https://github.com/pocket-id/pocket-id/commit/90dfdd6d9189145bbb70f8aab4affaacebafd639) by @stonith404)
- remove dead code ([457c6c0](https://github.com/pocket-id/pocket-id/commit/457c6c018ad69b67235e0b6fa73ff534addf7e12) by @stonith404)
- update fosite to v2 ([b10a2dc](https://github.com/pocket-id/pocket-id/commit/b10a2dc303d4f1991b22f624ef36dadd7713bd03) by @stonith404)
- update dependencies ([1d218ba](https://github.com/pocket-id/pocket-id/commit/1d218ba3728ec51b8fb5ba11332300e23930e114) by @stonith404)
- update major dependencies ([8c3c0a6](https://github.com/pocket-id/pocket-id/commit/8c3c0a6e496fa1080716f2f6a3c535cad9df551d) by @stonith404)

**Full Changelog**: https://github.com/pocket-id/pocket-id/compare/v3.3.0...v3.4.0

## [3.3.0] - 2026-12-21

> [!WARNING]  
> Coming from v2? v3 has some breaking changes, please follow the [migration guide](https://pocket-id.org/docs/setup/upgrade-to-v3).


### Features

- log more details about sent emails ([afa0f63](https://github.com/pocket-id/pocket-id/commit/afa0f63f8cfb56f184e46aae21fb63e0462f43eb) by @stonith404)
- tell admins that login codes are off for admins when they ask for one ([c2e0edb](https://github.com/pocket-id/pocket-id/commit/c2e0edb57b0b246f2a1d6e0fb23c462cc46fc184) by @stonith404)
- widen the feature selection sheet when the photo has room ([4bd6e8e](https://github.com/pocket-id/pocket-id/commit/4bd6e8e1d3bb2f39eef9674b13451dce0680b87d) by @stonith404)
- allow changing the resource URI of an API ([f35f7c7](https://github.com/pocket-id/pocket-id/commit/f35f7c79647bb58c9ce80dd2ca3cd0fde9794866) by @stonith404)
- prefix generated tokens, API keys and client secrets with pid ([5f37aa1](https://github.com/pocket-id/pocket-id/commit/5f37aa1e4151a6382b595dc45f3e5fe3e519d49a) by @stonith404)
- show the device sign-in QR code on phones ([cebcc8f](https://github.com/pocket-id/pocket-id/commit/cebcc8fca9f4a98d990065a77ec932c2833eb4ef) by @stonith404)

### Bug Fixes

- run the upgrade tool from /tmp first and fall back to the cache folder ([31c2e7b](https://github.com/pocket-id/pocket-id/commit/31c2e7b2fcbb74d4de867a8c9fab1f53026a78bd) by @stonith404)
- cap the size of a passkey registration response ([f25db37](https://github.com/pocket-id/pocket-id/commit/f25db373ac155cd9605b9c6b32f208c32551f154) by @stonith404)
- require admin access to change CIMD clients that may use Pocket ID's API ([bbdee9a](https://github.com/pocket-id/pocket-id/commit/bbdee9aa1eca57e3a8b316c9d5807acf1d197ac2) by @stonith404)
- reject oversized RSA device keys in session binding proofs ([f8c61d2](https://github.com/pocket-id/pocket-id/commit/f8c61d27a90bd41c22802ee4c4686b69c7518f6f) by @stonith404)
- reject session identifiers whose user ID isn't a UUID before activating an actor ([a1fa75a](https://github.com/pocket-id/pocket-id/commit/a1fa75a9db27f3610f90854e70063414ce888caa) by @stonith404)
- limit and clean up the rows anonymous authorization and passkey requests store ([f05337f](https://github.com/pocket-id/pocket-id/commit/f05337f00bcdd22e71a32fe0b4b53bb3dafc091f) by @stonith404)
- bound the memory SCIM listings and write responses can take ([3f871f3](https://github.com/pocket-id/pocket-id/commit/3f871f30eed28ac51e56641b862264bb79ace2df) by @stonith404)
- stop a running SCIM sync from stalling the changes that schedule the next one ([10d1c56](https://github.com/pocket-id/pocket-id/commit/10d1c564a342a7b91ad82f6e275ce0cc1a3a9e48) by @stonith404)
- keep client IDs and API resources from naming the same audience ([94cde8a](https://github.com/pocket-id/pocket-id/commit/94cde8a74f54181cba40aad6d8db7f8978b46d48) by @stonith404)
- require admin access to turn on login codes for admins ([9027ef1](https://github.com/pocket-id/pocket-id/commit/9027ef19b6073068ee4a96493d3c572b409b7327) by @stonith404)
- require the SCIM token again when certificate checks are turned off ([41e4e8f](https://github.com/pocket-id/pocket-id/commit/41e4e8f5956916207d1ffdaa6556a0e2331f6c41) by @stonith404)
- require users:read and groups:read to choose a SCIM endpoint or start a sync ([0d63c4d](https://github.com/pocket-id/pocket-id/commit/0d63c4d33cc208afafbdbfa2900feeea5a977cb6) by @stonith404)
- keep a Cloudflare city header the audit log can't store from dropping the entry ([55b7596](https://github.com/pocket-id/pocket-id/commit/55b75963e5d1362ed2089bdea7e6ac858ae6aba2) by @stonith404)
- hide internal details of logo errors from the create_client tool ([dd23288](https://github.com/pocket-id/pocket-id/commit/dd232887aaddecb897894cb23cd421dba4979fa6) by @stonith404)
- cap the length of a search_docs query ([9cc8049](https://github.com/pocket-id/pocket-id/commit/9cc8049b9a519f60c1b7684d3e43c9d92a1aed2c) by @stonith404)
- compare a sign-in only with the user's recent browsers ([dec4f08](https://github.com/pocket-id/pocket-id/commit/dec4f08462eed6581cb160666a838c76c830dde3) by @stonith404)
- match CIMD redirect URIs exactly instead of as callback URL patterns ([7ea4559](https://github.com/pocket-id/pocket-id/commit/7ea455985e6695ce691abe7adecf3f32e7f563b1) by @stonith404)
- stop login codes from sessions without sudo mode from signing in as a later-promoted admin ([442c6bf](https://github.com/pocket-id/pocket-id/commit/442c6bfe1bbd304f9b1374b3a13da285c1c5e77a) by @stonith404)
- never follow redirects from a SCIM provider ([8f8451e](https://github.com/pocket-id/pocket-id/commit/8f8451ef4877f6bab0ca7725bf354a5b71d15680) by @stonith404)
- never let a wildcard outbound host match an IPv6 literal ([b8f5e79](https://github.com/pocket-id/pocket-id/commit/b8f5e7992fd3f071658cef7500f1703eb54f8f34) by @stonith404)
- let admins preview appearance options while the configuration is read-only ([8402b75](https://github.com/pocket-id/pocket-id/commit/8402b7589b7c35b5cf1ae5c036c3b26497d9f821) by @stonith404)
- end a user's sessions and grants when they are disabled ([1d43091](https://github.com/pocket-id/pocket-id/commit/1d43091dfc8dec6f79b92aa1c8ab504b0cdfb92f) by @stonith404)
- cap the redirect path of login code emails ([1c37d6f](https://github.com/pocket-id/pocket-id/commit/1c37d6f78848a3f876ce4591a281e9f9c9dd5c8f) by @stonith404)
- rate-limit guessing a device flow's user code ([ec62def](https://github.com/pocket-id/pocket-id/commit/ec62def018f6e5c71bef9f5f961533ade03e0a9d) by @stonith404)
- accept only supported locales on sign-up and user updates ([1256c25](https://github.com/pocket-id/pocket-id/commit/1256c25f84b0370c990ae6c95b51942f2d2cc74d) by @stonith404)
- stop image metadata stripping from looping on huge chunk lengths on 32-bit builds ([aa7ea78](https://github.com/pocket-id/pocket-id/commit/aa7ea78305d330ba962cc0eb957d769a4502c271) by @stonith404)
- consume the WebAuthn challenge even when login or reauthentication fails ([b48fcfb](https://github.com/pocket-id/pocket-id/commit/b48fcfbbd48c49498449254fae6e6c442b1a916f) by @stonith404)
- raise the WebAuthn ceremony timeout to 5 minutes ([0c255df](https://github.com/pocket-id/pocket-id/commit/0c255df38774a4783e7d58926908454fb251615c) by @stonith404)
- allow direct connections when PROXY_PROTOCOL is set ([d99c2be](https://github.com/pocket-id/pocket-id/commit/d99c2bee69406f8f3d8ac08ac71e48a38b66cedd) by @stonith404)
- draw the backdrop layout's scrollbar in the gap beside the content card ([f812662](https://github.com/pocket-id/pocket-id/commit/f812662e9f97d23747cf540871efbc0b122b8fef) by @stonith404)

### Other

- stop the actor host cleanup from hanging after an early host failure ([032e5df](https://github.com/pocket-id/pocket-id/commit/032e5df81846afd48e29849c535ce90f85728a5d) by @stonith404)
- rename the dependabot group to reset its server-side state ([4a1a676](https://github.com/pocket-id/pocket-id/commit/4a1a676d508e0973129bec88a1cbf0fc242c0137) by @stonith404)
- expect the pid_ak\_ prefix on created API keys ([0338dd3](https://github.com/pocket-id/pocket-id/commit/0338dd388b1f81bbbf6fe67f55482c1f9c55a6f5) by @stonith404)
- Bump the "dependencies" group with 4 updates across multiple ecosystems ([\#2031](https://github.com/pocket-id/pocket-id/pull/2031) by @dependabot\[bot\])

**Full Changelog**: https://github.com/pocket-id/pocket-id/compare/v3.2.0...v3.3.0

## [3.2.0] - 2026-12-17

> [!WARNING]  
> Coming from v2? v3 has some breaking changes, please follow the [migration guide](https://pocket-id.org/docs/setup/upgrade-to-v3).

### Features

- end the session after a sign-in without staying signed in ([7f4243e](https://github.com/pocket-id/pocket-id/commit/7f4243ea6a1bda181994afc51878f0112418332c) by @stonith404)
- add a switch to sync SCIM users without groups ([439dd9d](https://github.com/pocket-id/pocket-id/commit/439dd9dcd9b8eb866c2a383b150dc8d192f9da23) by @stonith404)
- show up to 12 apps as tiles on My apps ([8635a64](https://github.com/pocket-id/pocket-id/commit/8635a64ca8f9599661c83f8d08283b0736aa3988) by @stonith404)

### Bug Fixes

- show the update banner only for a newer release ([1021118](https://github.com/pocket-id/pocket-id/commit/10211186e9b22e9a1ef112e3f2bc43371ce48b20) by @stonith404)
- send SCIM emails with the work type ([011d983](https://github.com/pocket-id/pocket-id/commit/011d983b5ba105c4ac0ea3624760c9c82a8ad93d) by @stonith404)
- reject API access a client can't hold instead of dropping it ([7126aef](https://github.com/pocket-id/pocket-id/commit/7126aef69e6d4c75c05af5e10feaa5b583d5ad3f) by @stonith404)
- passkey registration fails in Firefox on Windows ([aa7a8ad](https://github.com/pocket-id/pocket-id/commit/aa7a8adf8b743de642030686a15563489639aca3) by @stonith404)
- hide the passkey warning from users who get login codes by email ([fc4337d](https://github.com/pocket-id/pocket-id/commit/fc4337d4fd98d4567fb848a7fea223244ab76bae) by @stonith404)

### Other

- keep translations of changed source strings in Crowdin ([43b08a6](https://github.com/pocket-id/pocket-id/commit/43b08a694b3ae1a1194b1afc34eedad1203c4566) by @stonith404)
- start the Crowdin translation sync job after uploading sources ([18c3e43](https://github.com/pocket-id/pocket-id/commit/18c3e4374e94068aa4c5d19a6037823e68ea3f44) by @stonith404)
- log successful email sends at debug level ([20e15ec](https://github.com/pocket-id/pocket-id/commit/20e15ecce6d205e7afe3d0f311809ddc2459799c) by @stonith404)
- add Slovenian language files ([f35a1fb](https://github.com/pocket-id/pocket-id/commit/f35a1fb8a07b376d61d15e512c4adba2a870ce67) by @stonith404)
- add Croatian language files ([6b6dcb9](https://github.com/pocket-id/pocket-id/commit/6b6dcb91417aaff8f47f74ef9f5a254c698aa1eb) by @stonith404)
- reset the SCIM test server between e2e tests ([bdd6fa1](https://github.com/pocket-id/pocket-id/commit/bdd6fa1567de686f7d962609d20e1416c71661dd) by @stonith404)

**Full Changelog**: https://github.com/pocket-id/pocket-id/compare/v3.1.0...v3.2.0

## [3.1.0] - 2026-12-14

> [!WARNING]  
> Coming from v2? v3 has some breaking changes, please follow the [migration guide](https://pocket-id.org/docs/setup/upgrade-to-v3).

### Features

- let people dismiss the backup passkey reminder and environment notices ([96497d2](https://github.com/pocket-id/pocket-id/commit/96497d20472480043f99ae945414a0362cab35ee) by @stonith404)
- fold several banners into one line that opens into the list ([77378d3](https://github.com/pocket-id/pocket-id/commit/77378d314ad93f4d4eace1230dbd5fcfe93c7f4c) by @stonith404)
- set application images from a URL ([06e9693](https://github.com/pocket-id/pocket-id/commit/06e96937a0f5fb3910d0e175fc8dbe3092825963) by @stonith404)
- make the pinned apps and launch URL hints on My apps dismissible ([c2e871e](https://github.com/pocket-id/pocket-id/commit/c2e871efa7e3d3c885162fd41e7b7f5a50e9fc67) by @stonith404)
- add a client_groups scope and claim source for the groups a client allows ([69a3775](https://github.com/pocket-id/pocket-id/commit/69a37756a4886fedc7f349bf5aa3950aaae5a601) by @stonith404)
- set application images and the title font from files with environment variables ([e871973](https://github.com/pocket-id/pocket-id/commit/e871973cc82888d5181b6b66ec7353e3e57670d0) by @stonith404)
- add passkey-endpoints JSON ([\#1950](https://github.com/pocket-id/pocket-id/pull/1950) by @michaelbeaumont)

### Bug Fixes

- explain that an unpacked upgrade tool must be the original .gz file ([5f5beca](https://github.com/pocket-id/pocket-id/commit/5f5becaa5b4ce6e3c5af5724fa5ace0d9728109a) by @stonith404)
- scale small tile corners with the corner radius setting ([bf2237d](https://github.com/pocket-id/pocket-id/commit/bf2237df525990c8d2a43da03721cbcd22aba38e) by @stonith404)
- give upgrade tool errors a hint that matches the failure ([9ed63af](https://github.com/pocket-id/pocket-id/commit/9ed63af60dbd0fa645aa3c0cf88f4a9ddc94e3df) by @stonith404)
- show clients that only have a dark logo on My apps ([3885cd8](https://github.com/pocket-id/pocket-id/commit/3885cd8180ec50ab9c0658f997bf1491e31301f3) by @stonith404)
- fall back to display name or username in the My apps greeting ([\#1986](https://github.com/pocket-id/pocket-id/pull/1986) by @n624-dev)
- remove trailing ellipses from button and action labels ([\#1995](https://github.com/pocket-id/pocket-id/pull/1995) by @kmendell)
- passkey registration fails in Firefox on macOS ([7bd9810](https://github.com/pocket-id/pocket-id/commit/7bd98107f29547ed8ce1b05ee6a17f5b8658f6f1) by @stonith404)
- focus the primary action on every sign-in step ([5aa9a9d](https://github.com/pocket-id/pocket-id/commit/5aa9a9de50e0dd505f0cf14365d769f78fc70563) by @stonith404)
- accept punycode and internationalized email addresses ([7940224](https://github.com/pocket-id/pocket-id/commit/79402249c6963c76ca557993179355eca66128c1) by @stonith404)
- show Active in the users table status column for active users ([b490610](https://github.com/pocket-id/pocket-id/commit/b490610d27d1519ff33466ac422908a0e48e94ed) by @stonith404)
- shrink a long application name to fit instead of truncating it ([9bb90b3](https://github.com/pocket-id/pocket-id/commit/9bb90b31c1176333d4c4ed3ac9fab86adc4f69a1) by @stonith404)
- keep custom range date inputs inside the date filter popover on iOS ([\#1981](https://github.com/pocket-id/pocket-id/pull/1981) by @MartinReisinger)
- hide the MCP server menu item when API keys and CIMD are disabled ([34b8ba1](https://github.com/pocket-id/pocket-id/commit/34b8ba17fb72efc43a81449dc4c2001f9eb2c5b3) by @stonith404)

### Documentation

- update Screenshots in README ([6614cd7](https://github.com/pocket-id/pocket-id/commit/6614cd7f0fb8db307b5da7d2714b05b10c4df29e) by @stonith404)

### Other

- publish the UI package from a GitHub-hosted runner ([6c2b9a1](https://github.com/pocket-id/pocket-id/commit/6c2b9a1b3a8decba7a0a3493a208421c0dc23b2a) by @stonith404)
- bump voidzero-dev/vite-plus from 1.8.0 to 1.10.0 in /docker in the all-dependencies group across 1 directory ([\#1975](https://github.com/pocket-id/pocket-id/pull/1975) by @dependabot\[bot\])
- bump the all-dependencies group in /backend with 8 updates ([\#1974](https://github.com/pocket-id/pocket-id/pull/1974) by @dependabot\[bot\])
- bump the all-dependencies group with 3 updates ([\#1973](https://github.com/pocket-id/pocket-id/pull/1973) by @dependabot\[bot\])
- bump the all-dependencies group with 17 updates ([\#1976](https://github.com/pocket-id/pocket-id/pull/1976) by @dependabot\[bot\])
- upgrade francis to 0.4.0 ([\#1993](https://github.com/pocket-id/pocket-id/pull/1993) by @ItalyPaleAle)

**Full Changelog**: https://github.com/pocket-id/pocket-id/compare/v3.0.0...v3.1.0

## [3.0.0] - 2026-12-11

Pocket ID v3 is here, and it's a big one. Almost every screen got redesigned, and Pocket ID learned a bunch of things it couldn't do before.

For the full tour, read the blog post: **[What's new in Pocket ID v3](https://pocket-id.org/blog/pocket-id-v3)**.

This is a major release, so some things work differently now. Please read the breaking changes below before you upgrade – or better yet, follow the **[upgrade guide](https://pocket-id.org/docs/setup/upgrade-to-v3)**, which shows only the changes that affect your setup.

## ⚠️ Before you upgrade

This is a major release, and some things work differently now. The **[upgrade guide](https://pocket-id.org/docs/setup/upgrade-to-v3)** asks a few questions about your setup and shows only the changes that affect you, so please read it before you upgrade.

The short version:

- **`latest` is v3 now.** If you pull `latest`, or an auto-updater follows it, your next update is this upgrade – backup or not. Pin Pocket ID to a major version like `v2` or `v3`.
- **Take a backup.** There's no way back from v3 to v2 except restoring it.
- **Check the guide** if you run Pocket ID in Docker, use SQLite, set app settings as environment variables, send emails, have plain `http://` callback URLs, call the Pocket ID API or use custom claims.

## ✨ Highlights

The [blog post](https://pocket-id.org/blog/pocket-id-v3) has the screenshots. Here's the short version.

- **A whole new look.** The sign-in page, **My apps**, your account and even the emails were redrawn. Pick one of four layouts – Sidebar, Top bar, Backdrop or Classic, the look of Pocket ID 2 – then set your colors, title font, text size and corners. Pinned apps now come with you to every browser.
- **See where you're signed in.** **Activity → Devices** lists every browser you're signed in on, and you can sign any of them out. Admins get **Sign out everywhere** for a lost or stolen phone. Signing out now reaches your apps too, and in browsers that support device-bound sessions, a stolen session cookie stops working within about ten minutes.
- **Only what you need.** A fresh install shows the basics. Eight extras, from LDAP sync to API keys, stay hidden until you turn them on under **Administration → Configuration → Features**.
- **Pocket ID's own API works with OAuth.** An app can sign you in and call the Pocket ID API for you, no API key needed. The UI components are on npm as [`@pocket-id/ui`](https://www.npmjs.com/package/@pocket-id/ui), so your own dashboard can look just like Pocket ID.
- **A built-in MCP server.** Connect your AI assistant and ask it to add Alex to the Family group. See the [MCP server guide](https://pocket-id.org/docs/guides/mcp).
- **Pocket ID as code.** There's now an official [Terraform provider](https://pocket-id.org/docs/guides/terraform), started by [@Trozz](https://github.com/Trozz).
- **High availability.** Run several replicas on Postgres with `HA_ENABLED`, and install it with the new official Helm chart. See [High availability](https://pocket-id.org/docs/advanced/high-availability).

## 🧩 A few more things

- Arabic, with a right-to-left layout to match.
- Emails go out in the language of the person who gets them.
- Admins can send signup links by email.
- Admins can disable a client, turn off the device code flow for a single client, and add notes to clients and groups.
- Clients and APIs can choose the algorithm that signs their tokens.
- Custom scopes let an app ask for extra claims by name, and claim mappings decide which claims apps get, and in which token.
- API keys can be scoped, and rotated with a grace period.
- Changes to who has admin access ask for a passkey first.
- The audit log records more events, lets you choose its columns, and can be forwarded to a SIEM.
- A command palette.
- Docker images for `linux/arm/v7`.
- "OIDC clients" are now just "Clients".

## 🔒 Security

v3 also comes with a lot of security fixes and hardening. A few of them:

- Login codes and signup tokens are stored as hashes, and secret settings are encrypted in the database.
- Saved SMTP and LDAP passwords and the SCIM token are never returned by the API, and tokens stay out of request logs and traces.
- Emailed login codes stop working once the email address changes.
- Access tokens of disabled or group-removed users are rejected at userinfo and introspection.
- Uploaded SVGs can't run scripts when opened directly.
- Pocket ID sends `Strict-Transport-Security` when `APP_URL` uses HTTPS.
- IPv6 clients are rate limited by their /64.

<details>
<summary>Full changelog</summary>

### Features

- add v3 design tokens, fonts and color themes ([0161f16](https://github.com/pocket-id/pocket-id/commit/0161f160f98fcc50a93671ad24e5ce65cac3bce3) by @stonith404)
- add optional features with an enabledFeatures setting ([b5af74d](https://github.com/pocket-id/pocket-id/commit/b5af74d9150e67bdd53b713e5457ce6a204dd2c2) by @stonith404)
- add v3 app shell with sidebar, rail and phone navigation ([d9758e2](https://github.com/pocket-id/pocket-id/commit/d9758e21af4f9c0637a6dc56f8f75ed5f34f05a3) by @stonith404)
- restyle ui primitives for v3 ([56c1776](https://github.com/pocket-id/pocket-id/commit/56c17765133245ba3ab7f1cfa7055570da4b6b70) by @stonith404)
- add v3 compositions for pages, settings, tables and identity ([b38a08f](https://github.com/pocket-id/pocket-id/commit/b38a08fd64163e55e033509138c7859134447dd8) by @stonith404)
- rebuild screens with the v3 design ([33019a8](https://github.com/pocket-id/pocket-id/commit/33019a8fefc590c6e505b1e85a302d3dd52fed0b) by @stonith404)
- use plain-language validation messages ([c2e6311](https://github.com/pocket-id/pocket-id/commit/c2e6311b2da2478039db8fb2a313845152032cab) by @stonith404)
- show menus as bottom sheets on phones ([b6b0512](https://github.com/pocket-id/pocket-id/commit/b6b0512c49acfa482f8f506ab68b0fa099100279) by @stonith404)
- add the command palette ([384049a](https://github.com/pocket-id/pocket-id/commit/384049a93d0f8108d92a3ed9aa5cdd2183607fd8) by @stonith404)
- apply disable animations before the first paint ([29769fd](https://github.com/pocket-id/pocket-id/commit/29769fd16005ccf857e60f2a62b6f5f6d05e1928) by @stonith404)
- animate sidebar icons on hover ([fb24cd1](https://github.com/pocket-id/pocket-id/commit/fb24cd1b94001d239c1ac2c3ea8a973a4c1c3194) by @stonith404)
- filter audit logs by date and flag sign-ins from new browsers ([b8a40fb](https://github.com/pocket-id/pocket-id/commit/b8a40fb1f7e4bec407420f83e82888df444b0846) by @stonith404)
- return access_denied to the app when sign-in is cancelled ([c6cc288](https://github.com/pocket-id/pocket-id/commit/c6cc288665bb88c666045b0e38598060f277629b) by @stonith404)
- rework empty states for apps, users and passkeys ([3c8e52d](https://github.com/pocket-id/pocket-id/commit/3c8e52dd78c07f04e5cf499df00230058b6994c6) by @stonith404)
- add ability to create custom claim mapping policy ([a4bbcd8](https://github.com/pocket-id/pocket-id/commit/a4bbcd879c5b76edcb79c287d619ce2512bbb8a9) by @ghoudmon)
- add transition after add passkey or welcome screen ([ac6c262](https://github.com/pocket-id/pocket-id/commit/ac6c262b224daba77f0dd056d4262e9e6ad9c0fb) by @stonith404)
- add ability to scope API keys ([b324671](https://github.com/pocket-id/pocket-id/commit/b3246719707ca10d55adad238e3a923464ae6151) by @stonith404)
- add API key rotation with a grace period ([53fbb03](https://github.com/pocket-id/pocket-id/commit/53fbb036ac369c4d39542255f00bc1d1239befee) by @stonith404)
- redesign email templates for v3 ([327eec3](https://github.com/pocket-id/pocket-id/commit/327eec3bb61db22d74b2c19f7ede904b3cc24f01) by @stonith404)
- add Pocket ID as a built-in API resource ([61f9cf2](https://github.com/pocket-id/pocket-id/commit/61f9cf2a3db795cc40756db8cbd7c0c9283494ec) by @stonith404)
- support client credentials tokens on the Pocket ID API ([c3073b7](https://github.com/pocket-id/pocket-id/commit/c3073b71acd7be655231f4115d39f15031d84b62) by @stonith404)
- add stateful sessions that users can review and revoke ([697ecaf](https://github.com/pocket-id/pocket-id/commit/697ecaf10fc8f081e97be333080abe1405110b86) by @stonith404)
- replace the Funnel fonts with Young Serif and DM Sans ([e7ec373](https://github.com/pocket-id/pocket-id/commit/e7ec373c3ce97f20a36594f2cb269e4e567b7fb9) by @stonith404)
- add more room to the profile page ([9413f80](https://github.com/pocket-id/pocket-id/commit/9413f80fc26f8622773d88f5a4c098a253af3ef0) by @stonith404)
- show a text shimmer instead of a spinner on loading buttons ([aba696d](https://github.com/pocket-id/pocket-id/commit/aba696db6e509199aa00eb8d6d73fa9ffad4fcd9) by @stonith404)
- redesign My apps page ([ee51e78](https://github.com/pocket-id/pocket-id/commit/ee51e78acd4b9dfe95861e65bbc33913df482ebc) by @stonith404)
- add layout and design customization options ([18be079](https://github.com/pocket-id/pocket-id/commit/18be079cc62673a3b44f8c58c5e4837d1c82ad77) by @stonith404)
- store the appearance for everyone ([3049f8a](https://github.com/pocket-id/pocket-id/commit/3049f8a0e5af0a7bda39f857aa3be46b3a14726c) by @stonith404)
- redesign sign in with another device as a countdown ring ([0faf59d](https://github.com/pocket-id/pocket-id/commit/0faf59d81a46e4fbb3893413ad0da72519afea8a) by @stonith404)
- remove the disable animations setting in favor of prefers-reduced-motion ([4346198](https://github.com/pocket-id/pocket-id/commit/43461988411304b999bf91c449108cd946da8b3d) by @stonith404)
- redesign qr code pages ([418bb10](https://github.com/pocket-id/pocket-id/commit/418bb106de40013916e4795c381ff4f23ca272ce) by @stonith404)
- final touches on auth page redesign ([6ee1677](https://github.com/pocket-id/pocket-id/commit/6ee167743313dd08468995d6044c18c834d2946f) by @stonith404)
- clarify feature selection on the welcome step ([8ff4ea7](https://github.com/pocket-id/pocket-id/commit/8ff4ea72b600e2e05fc6e6961d6445dcde9f45c7) by @stonith404)
- allow environment variables to override single app config settings ([0540aba](https://github.com/pocket-id/pocket-id/commit/0540aba907b5fc33841a4fb0456a88155e302d1b) by @stonith404)
- encrypt secret app config values in the database ([3284b05](https://github.com/pocket-id/pocket-id/commit/3284b052b9e04471ddc55af4f83335f3b8bb9157) by @stonith404)
- sign in again in a dialog when the session ends ([2aa1db6](https://github.com/pocket-id/pocket-id/commit/2aa1db694318bf725139b75fb418a40ad5d35609) by @stonith404)
- add keep me signed in option ([c14eda8](https://github.com/pocket-id/pocket-id/commit/c14eda8a53ac343412737d50bbd006433c6218f1) by @stonith404)
- keep the app details in view while scrolling the consent scopes ([7688255](https://github.com/pocket-id/pocket-id/commit/7688255fd95a834356b3b092f0e8094ebc8bd896) by @stonith404)
- fade scroll areas at their edges ([3af80ac](https://github.com/pocket-id/pocket-id/commit/3af80ac538fb18552e623572c7e47f19e6165661) by @stonith404)
- animate the sidebar collapse and expand ([d2cf9f6](https://github.com/pocket-id/pocket-id/commit/d2cf9f6361161abfc853698536302f1105afdd5d) by @stonith404)
- add an MCP server ([6e7ca8e](https://github.com/pocket-id/pocket-id/commit/6e7ca8e2c61622084162cf7ba8337ef7a2c34f9a) by @stonith404)
- select a range of list items with shift-click ([a00bc76](https://github.com/pocket-id/pocket-id/commit/a00bc768d26e42033fd0ccbc0c651e4a2f5d9486) by @stonith404)
- drop API initials icons and show the resource URI in its own sortable column ([84cda4b](https://github.com/pocket-id/pocket-id/commit/84cda4b91be9824fc8e4b25e867338ae4240a1bb) by @stonith404)
- move the client ID from the client list into an optional column ([40a6546](https://github.com/pocket-id/pocket-id/commit/40a6546c5f05c0bb2c434b76ecd85eb9133087d4) by @stonith404)
- allow disabling OIDC clients ([25e421c](https://github.com/pocket-id/pocket-id/commit/25e421c4f906f06cd55bde7ad83cbb0a062af815) by @stonith404)
- reorder table columns by dragging their headers ([4900e21](https://github.com/pocket-id/pocket-id/commit/4900e2126bee94d9a65f857f5c98e11ddb3f120a) by @stonith404)
- only show table filters for visible columns ([f9977d0](https://github.com/pocket-id/pocket-id/commit/f9977d080a12cd4c1dc22a1e4c18436c7d59beb3) by @stonith404)
- replace the sidebar search bar with an icon next to the title ([cf75e4d](https://github.com/pocket-id/pocket-id/commit/cf75e4dd734c3de1fef82a89d9c68dc9859e4346) by @stonith404)
- reorder table columns in the column picker instead of by dragging headers ([73734a1](https://github.com/pocket-id/pocket-id/commit/73734a108cdf7c9f3a944542d6f188edc90902b6) by @stonith404)
- show one line per audit log column except the event ([c4e0395](https://github.com/pocket-id/pocket-id/commit/c4e03951cba8bd83f6525cbee97ace29ce21b1ab) by @stonith404)
- make filters with many options searchable ([8b57842](https://github.com/pocket-id/pocket-id/commit/8b5784206b886f484caa98dd306f179b3a128b73) by @stonith404)
- record more events in the audit log ([cadc78f](https://github.com/pocket-id/pocket-id/commit/cadc78f4c2589d46b95c4e9163aa710a66d56b6a) by @stonith404)
- show the audit log in configurable actor and resource columns ([25c2e15](https://github.com/pocket-id/pocket-id/commit/25c2e154efa803739748cd8319befe5bb4a4bfd7) by @stonith404)
- make the sidebar resizable ([d0e1e16](https://github.com/pocket-id/pocket-id/commit/d0e1e16a3486e7f7a8981c9af9c5ae4b5c48d1c3) by @stonith404)
- add a top bar layout ([8b834e4](https://github.com/pocket-id/pocket-id/commit/8b834e44d5bcd130920ca809329b1e31c023269c) by @stonith404)
- close phone menu sheets with a downward swipe ([8b1e5da](https://github.com/pocket-id/pocket-id/commit/8b1e5da53f74a0dc7dea10358e5197b72d1fdc89) by @stonith404)
- add custom OIDC scopes ([aba016b](https://github.com/pocket-id/pocket-id/commit/aba016b4d0b2385be272d6542f1d7ea9a245509a) by @stonith404)
- sign users out of apps when their session ends ([6e3f706](https://github.com/pocket-id/pocket-id/commit/6e3f706adeab4c88cf5a504218353671eeb78503) by @stonith404)
- separate settings groups into cards on detail and configuration pages ([c338d8e](https://github.com/pocket-id/pocket-id/commit/c338d8ea727a0ec0c0091177234f0dc87d419175) by @stonith404)
- authenticate the static API key without a synthetic user ([40b648d](https://github.com/pocket-id/pocket-id/commit/40b648de72cbcce252aa3d6082342fb27c1a7e4b) by @stonith404)
- support PATCH as JSON merge patch on update endpoints ([a149de7](https://github.com/pocket-id/pocket-id/commit/a149de730e225f3071a48ef640e82e8cc932e30c) by @stonith404)
- compact human-readable request logs that show every field at debug level ([24ac914](https://github.com/pocket-id/pocket-id/commit/24ac9142007e6c9e4c4d4401e7bb760e36c4edd6) by @stonith404)
- require verified authenticators for passkeys with FIDO metadata attestation ([05ca25d](https://github.com/pocket-id/pocket-id/commit/05ca25d1ab5f80e877248b5428ab1b143d451b16) by @stonith404)
- reorder pinned apps with drag and drop ([41f796b](https://github.com/pocket-id/pocket-id/commit/41f796b4fc41cd0d46345445875a7d5be1f03fda) by @stonith404)
- move admin endpoints and the MCP endpoint under /api/admin ([72c3b6d](https://github.com/pocket-id/pocket-id/commit/72c3b6d0eda0751c62e8ebd824e8e6363dd10f32) by @stonith404)
- accept Android and Apple hardware attestations without a FIDO metadata entry ([42f8472](https://github.com/pocket-id/pocket-id/commit/42f8472ea05fd39fdac7cd35f6ed3e58e87ab5a1) by @stonith404)
- align client ID metadata documents with draft 03 ([5194ffc](https://github.com/pocket-id/pocket-id/commit/5194ffc4c873183f9f1e1d35585afa5d505d2270) by @stonith404)
- replace OIDC client description with admin notes ([11332b6](https://github.com/pocket-id/pocket-id/commit/11332b6a0c06c31a5fde793603ba3eea718aaaf7) by @stonith404)
- send signup links by email from the admin UI ([f5cd5c8](https://github.com/pocket-id/pocket-id/commit/f5cd5c885a70fcac7c4a0a7417c7e7b820a9c9be) by @stonith404)
- upgrade databases of earlier major versions with pocket-id/upgrade ([6fe579a](https://github.com/pocket-id/pocket-id/commit/6fe579a0c4fea35fb34e84de8b753e79aed61f4a) by @stonith404)
- show where to enter the device login code next to the QR code ([e22f0b6](https://github.com/pocket-id/pocket-id/commit/e22f0b6e672878920378b67d68ca355a5c4d1760) by @stonith404)
- add scopes for admin access, login codes and signup links ([d787f49](https://github.com/pocket-id/pocket-id/commit/d787f49627d54e0010635a4ca3816e887f624986) by @stonith404)
- use compressed binaries for upgrade tool ([d09a48d](https://github.com/pocket-id/pocket-id/commit/d09a48d335678cfb5af9cbf159ecd6beb3b5a18b) by @stonith404)
- store login codes and signup tokens as hashes ([a4b25ad](https://github.com/pocket-id/pocket-id/commit/a4b25ad6e202241f9474dbfb48799632d2e0900d) by @stonith404)
- require passkey confirmation for changes that decide who holds admin access ([89f0020](https://github.com/pocket-id/pocket-id/commit/89f00207fe9c6a303e42de710086d37dfd12ef04) by @stonith404)
- document the scope and credentials each route requires in the OpenAPI spec ([24d61b4](https://github.com/pocket-id/pocket-id/commit/24d61b48f86b2be941c315afdc1601607257f4de) by @stonith404)
- redirect a fresh install to the initial admin setup ([4bfde20](https://github.com/pocket-id/pocket-id/commit/4bfde202592e730a7389a6d400c4231e49fde5a0) by @stonith404)
- add notes to user groups ([27a38c8](https://github.com/pocket-id/pocket-id/commit/27a38c8c12c3ca0b75727c4cc423586a72fe44b5) by @stonith404)
- keep the color icon of an icon library logo in dark mode unless it blends into the background ([e5ff13e](https://github.com/pocket-id/pocket-id/commit/e5ff13edd51b4f85d6abbe7e05c7f8f497bf4500) by @stonith404)
- fill the language of LDAP users from their preferredLanguage attribute ([6be585d](https://github.com/pocket-id/pocket-id/commit/6be585d255de65c95d0ff45f5b0ae6d19cf5c691) by @stonith404)
- send emails in the language of the recipient ([5df1373](https://github.com/pocket-id/pocket-id/commit/5df13731a6f7eec8cdfe8e902a29d2a7a6e2479f) by @stonith404)
- Allow LDAP users to override profile picture settings ([\#1881](https://github.com/pocket-id/pocket-id/pull/1881) by @jsonger)
- bind sessions to the device with Device Bound Session Credentials ([4f7ba96](https://github.com/pocket-id/pocket-id/commit/4f7ba96f2b58a3f90d77b6840988389d7b8f3e4d) by @stonith404)
- make distroless the default container image ([\#1919](https://github.com/pocket-id/pocket-id/pull/1919) by @stonith404)
- request PRF extension for passkeys ([8e79914](https://github.com/pocket-id/pocket-id/commit/8e79914fbdbca6c58b82331310649e1cefffef79) by @stonith404)
- allow passkey sign-in in iframes of trusted origins ([5b78e6f](https://github.com/pocket-id/pocket-id/commit/5b78e6f3361ea1a9c49411dce47dcaffcb2b76b5) by @stonith404)
- store Francis data in a separate SQLite database ([\#1926](https://github.com/pocket-id/pocket-id/pull/1926) by @stonith404)
- let replicas migrate one at a time and keep running on a newer schema ([8693810](https://github.com/pocket-id/pocket-id/commit/8693810741fc7336a5e4203454af68340f3cd1ea) by @stonith404)
- warn admins when the database was migrated by a newer version ([39570a9](https://github.com/pocket-id/pocket-id/commit/39570a948b65bcc18ca9a161deb62eb6d6840dcb) by @stonith404)
- list admin warnings from one endpoint in a paged banner ([2b1605e](https://github.com/pocket-id/pocket-id/commit/2b1605e2a2cb6bf887c53f8d08d92cd764243c71) by @stonith404)
- add HA_ENABLED and rename the actor runtime env vars ([7e09c77](https://github.com/pocket-id/pocket-id/commit/7e09c7747ad8f648c20cb57fb120b32b8ee3ef13) by @stonith404)
- record group renames and the group ID in the audit log ([a6212f0](https://github.com/pocket-id/pocket-id/commit/a6212f08773dcb309c99f90034183adfcd9c68cd) by @stonith404)
- name the requested API on the consent screen ([ed7ae49](https://github.com/pocket-id/pocket-id/commit/ed7ae4994d1683dbe781f1055aee4352f08ad482) by @stonith404)
- move regenerable files to a separate cache folder ([\#1932](https://github.com/pocket-id/pocket-id/pull/1932) by @stonith404)
- require confirmation for login code links ([\#1884](https://github.com/pocket-id/pocket-id/pull/1884) by @TheNarratorsFrevor)
- add Helm chart ([\#1941](https://github.com/pocket-id/pocket-id/pull/1941) by @stonith404)
- replace the phone tab bar with a navigation drawer ([d1c29d1](https://github.com/pocket-id/pocket-id/commit/d1c29d192922efce6e916ae1ac17973dab2988f9) by @stonith404)
- allow turning off the device code grant per client ([ae54c7c](https://github.com/pocket-id/pocket-id/commit/ae54c7c6d1496e27e11c31b2998023d294feb7fb) by @stonith404)
- add icons to API permissions and custom scopes on the consent screen ([b3e4231](https://github.com/pocket-id/pocket-id/commit/b3e423172f466c37d54bb946fea4120a6e2a85ae) by @stonith404)
- load passkey names and icons from the FIDO convenience metadata service ([d7d0647](https://github.com/pocket-id/pocket-id/commit/d7d064723754424f6e97442bd0ff4156a3e80ca9) by @stonith404)
- download the FIDO metadata once per cluster into the file storage ([ded4026](https://github.com/pocket-id/pocket-id/commit/ded40268e93618273798eff8014beaa9d04a7297) by @stonith404)
- group the sign-in settings on one configuration tab ([3b1248b](https://github.com/pocket-id/pocket-id/commit/3b1248bd765c25f6e8a349b6d49b49475c81e2f8) by @stonith404)
- show a subtitle on the sign-in page when sign-ups are closed ([87259a5](https://github.com/pocket-id/pocket-id/commit/87259a5440c327bf585161e32167c087932c4c27) by @stonith404)
- add "Don't allow" to the consent step ([2cd762b](https://github.com/pocket-id/pocket-id/commit/2cd762b0b9139da048ad2bb36d97f55f7026dd78) by @stonith404)
- add a setting to skip certificate verification per SCIM provider ([e75edc4](https://github.com/pocket-id/pocket-id/commit/e75edc4efb0600922f9046af522484bcfa9d7c0a) by @stonith404)
- add a classic layout with the look of Pocket ID 2 ([6f00a50](https://github.com/pocket-id/pocket-id/commit/6f00a50bc603812d68d9e44ceed7ccd17fae9028) by @stonith404)
- move email notifications to user preferences and add a switch to turn emails on and off ([df13d30](https://github.com/pocket-id/pocket-id/commit/df13d3072841ed8ac0184cd58abc507f25d68b53) by @stonith404)
- tell users who turned off login codes that someone asked for one ([444344b](https://github.com/pocket-id/pocket-id/commit/444344be8f8b62e4e6097494418baed0759936aa) by @stonith404)
- keep the SCIM configuration when provisioning is disabled ([8d616c4](https://github.com/pocket-id/pocket-id/commit/8d616c452456c092166731f0ae31995ad5149ebd) by @stonith404)
- save pinned apps with the account instead of in the browser ([dfd6bf7](https://github.com/pocket-id/pocket-id/commit/dfd6bf7b39c0aaeca97c248d6fe83303a422789b) by @stonith404)
- publish linux/arm/v7 Docker images ([62c122f](https://github.com/pocket-id/pocket-id/commit/62c122fe22fb7c8ec2a1bf5d5c5e792d8e47c8ae) by @stonith404)
- allow admins to turn off sign-in with another device ([cd21f66](https://github.com/pocket-id/pocket-id/commit/cd21f66cf1614bc5f4736be295b5be3dc21e8989) by @stonith404)
- add Arabic translation and right-to-left layout ([\#1946](https://github.com/pocket-id/pocket-id/pull/1946) by @njarrar)
- add a panel sign-in layout beside the background image and shorten the sign-in copy ([6a6ab1a](https://github.com/pocket-id/pocket-id/commit/6a6ab1abce8f0526845913d151ecea24570e21a2) by @stonith404)
- return API errors as RFC 9457 problem details ([af3aa12](https://github.com/pocket-id/pocket-id/commit/af3aa128ad2c28d7e3d6c37eb526ef71ca57c322) by @stonith404)
- forward the audit log to a SIEM ([c42998a](https://github.com/pocket-id/pocket-id/commit/c42998a632ef6f5ecd24d9be2562f7a39b328cde) by @stonith404)
- disallow insecure callback URLs by default ([c9dfcca](https://github.com/pocket-id/pocket-id/commit/c9dfcca25de5136ec7ef802fa89ab5cfc9f517fb) by @stonith404)
- send Strict-Transport-Security when APP_URL uses HTTPS ([6f1f01a](https://github.com/pocket-id/pocket-id/commit/6f1f01a701f756f80fcd7499dba63ee024ec5600) by @stonith404)
- add MCP tools to list and delete signup links ([51f7787](https://github.com/pocket-id/pocket-id/commit/51f7787552db25853812d0703f5730f3e2c9083d) by @stonith404)
- add MCP tools for the application configuration ([4d45b18](https://github.com/pocket-id/pocket-id/commit/4d45b1891c4022ede107ae49627415ac7ab64b53) by @stonith404)
- add MCP tools for OIDC claim mapping policies ([7a40025](https://github.com/pocket-id/pocket-id/commit/7a400255f7f8bb329d8a45ab50a4ae0ad9276175) by @stonith404)
- add MCP tools for user sessions ([6e86e35](https://github.com/pocket-id/pocket-id/commit/6e86e3577110908beae6765950d11c0fdfed6b42) by @stonith404)
- add filters, locale and preferences to the MCP user tools ([851faa4](https://github.com/pocket-id/pocket-id/commit/851faa48362a28a95682aa094cf3ab69b70ae9de) by @stonith404)
- add MCP tools for APIs, their permissions and client access ([270fb17](https://github.com/pocket-id/pocket-id/commit/270fb17be64eb4390cf0735ac2ade3c9f1a6df76) by @stonith404)
- add MCP tools for the allowed groups of OIDC clients and close gaps of the client tools ([fa4a24f](https://github.com/pocket-id/pocket-id/commit/fa4a24f9b91510e973e2c3696719701d441bb2aa) by @stonith404)
- add MCP tools for custom claims of users and groups ([0f57255](https://github.com/pocket-id/pocket-id/commit/0f57255743e51fe8a9f5a523899561c06697f0b2) by @stonith404)
- filter the MCP audit log search by several events and list oldest first ([6bb9fcc](https://github.com/pocket-id/pocket-id/commit/6bb9fcc76961f2a0c6f9dd10f90a7888ab7ddc43) by @stonith404)
- name the new tool areas in the MCP server instructions ([d815c57](https://github.com/pocket-id/pocket-id/commit/d815c57581ab4db5b5124762f697e50ca21caafb) by @stonith404)
- rename OIDC clients to clients in the database, API and MCP tools ([2d65080](https://github.com/pocket-id/pocket-id/commit/2d65080773ab24ab2e7a6c14a4cea72ee1d023b0) by @stonith404)
- call OIDC clients just clients in the UI ([6dbe6e0](https://github.com/pocket-id/pocket-id/commit/6dbe6e0e3236fb31db26fa90b22453c48d98b2b9) by @stonith404)
- upgrade fosite to v1.9.0 ([\#1962](https://github.com/pocket-id/pocket-id/pull/1962) by @ItalyPaleAle)
- point browsers without passkey support to other ways to sign in ([4cd64a7](https://github.com/pocket-id/pocket-id/commit/4cd64a754d1c00f6d8db47a7df3b46a27e68b423) by @stonith404)
- make login codes by email opt-in or exclude admins ([b4c21b3](https://github.com/pocket-id/pocket-id/commit/b4c21b3223f17ca612ceec49d5564c65e397663f) by @stonith404)
- show setting notes as a footnote with a hint or warning icon ([ea6a62d](https://github.com/pocket-id/pocket-id/commit/ea6a62d352a3b27b0a99a45d80c12ef2d2a4937a) by @stonith404)
- show the feature selection on onboarding as setting cards beside the heading ([87bdb86](https://github.com/pocket-id/pocket-id/commit/87bdb860c63efab7d7d4728ac8174036f865d4f2) by @stonith404)
- let clients and APIs choose the algorithm that signs their tokens ([\#1960](https://github.com/pocket-id/pocket-id/pull/1960) by @stonith404)
- add MCP tools for custom scopes ([827afbc](https://github.com/pocket-id/pocket-id/commit/827afbcb4f2dea43782fc07f35909f81607f730f) by @stonith404)
- describe every signup option ([152ab88](https://github.com/pocket-id/pocket-id/commit/152ab883365de798f3cd1f2276dcda2d3aee01cb) by @stonith404)
- return the member count of a client's and a user's groups ([026d356](https://github.com/pocket-id/pocket-id/commit/026d356edd79d21ff7adbeab87ce0f7316f3c3e3) by @stonith404)
- list a client's allowed groups like a user's groups ([7345bbe](https://github.com/pocket-id/pocket-id/commit/7345bbe50000bd017f5c8509bd1a61b0a3c7fef5) by @stonith404)
- restyle toasts as surface cards ([55f53df](https://github.com/pocket-id/pocket-id/commit/55f53df57a72d2b91ae55c6da4ca1a3b53f5799c) by @stonith404)
- add an appearance option to turn off animations ([4f44b47](https://github.com/pocket-id/pocket-id/commit/4f44b47ed403204953f55a7bc59641e527df3d5a) by @stonith404)

### Bug Fixes

- return API permissions sorted by key ([90e3b27](https://github.com/pocket-id/pocket-id/commit/90e3b27dd7a02bf3a3ed578291f0ce1235b0b6c3) by @stonith404)
- hide update badge on next builds ([\#1889](https://github.com/pocket-id/pocket-id/pull/1889) by @kmendell)
- add select all to API permissions modal ([ba36161](https://github.com/pocket-id/pocket-id/commit/ba361618b115cd09d460d84fc78260b0d227ff1e) by @stonith404)
- rate limit verification emails per user instead of the update user endpoint ([2fbe49d](https://github.com/pocket-id/pocket-id/commit/2fbe49da22ec6b028690731113ec196b60bf64b2) by @stonith404)
- add the built-in Pocket ID API to the e2e export fixture ([0dd9c6d](https://github.com/pocket-id/pocket-id/commit/0dd9c6d64b0a3c0e72d06cfdbefcd36810ea2c55) by @stonith404)
- use the configured application name in the web app manifest ([586d0b6](https://github.com/pocket-id/pocket-id/commit/586d0b621d2483f4943e9e4488b4eae487f48930) by @stonith404)
- restore the shadcn scrollbar in picker dialogs ([0691435](https://github.com/pocket-id/pocket-id/commit/0691435bdb4de524756501fa6ec6d86293f9c71f) by @stonith404)
- enforce the allowed authenticator type when registering passkeys ([10f0c6e](https://github.com/pocket-id/pocket-id/commit/10f0c6eba76a4842df2b24eeb9382da4b31d3664) by @stonith404)
- remove the inaccurate synced passkey sign-in warning ([0e82fa3](https://github.com/pocket-id/pocket-id/commit/0e82fa3576b22bfb5191ae4bd81b771da77c5f4e) by @stonith404)
- match the sticky table column to the row fill and fade it over scrolled cells ([2c85092](https://github.com/pocket-id/pocket-id/commit/2c85092251d7b1fff89bccf63ea787d98c5b5f16) by @stonith404)
- enable safe area insets on iOS ([b7e5268](https://github.com/pocket-id/pocket-id/commit/b7e5268b7662c972b8ee5bd31f545bb74da7aaf0) by @stonith404)
- send Content-Length for S3 storage ([\#1900](https://github.com/pocket-id/pocket-id/pull/1900) by @kmendell)
- round table row hover and selection fills ([1782834](https://github.com/pocket-id/pocket-id/commit/1782834b9b7f36478aef77c889fd6d312f1f5599) by @stonith404)
- add spacing below table headers ([7591d28](https://github.com/pocket-id/pocket-id/commit/7591d287bc69757cfaabf6365dab4c4acb0eb84e) by @stonith404)
- remove registered by administrator note from login pages ([23d7968](https://github.com/pocket-id/pocket-id/commit/23d7968ccdcbe2343d2e025187f226ded9aa10ea) by @stonith404)
- prevent the MaxMind license key from leaking into logs and traces ([db103c1](https://github.com/pocket-id/pocket-id/commit/db103c1ceac735acc4de64528546dd9ae67a74f8) by @stonith404)
- reject access tokens of disabled or group-removed users at userinfo and introspection ([46bd878](https://github.com/pocket-id/pocket-id/commit/46bd878cadaec539978546bf43e4f792d1329b37) by @stonith404)
- support arbitrary visible ASCII client IDs ([3091855](https://github.com/pocket-id/pocket-id/commit/309185556b4b2ee1c1e31ddb1c90181415ff10c4) by @stonith404)
- allow either login code length without switching formats ([6b2b7b4](https://github.com/pocket-id/pocket-id/commit/6b2b7b4f6687b1536f0bfbfeabc31fcfd3c6e6c2) by @stonith404)
- disable the animated logo on auth pages ([221ff53](https://github.com/pocket-id/pocket-id/commit/221ff53e5f4d43452f95a5599cb89424a0563123) by @stonith404)
- let the authorize animation finish before redirecting ([ed48261](https://github.com/pocket-id/pocket-id/commit/ed482610470574d91aa64ed693980132c6a8a272) by @stonith404)
- return to the authorize screen when leaving other ways to sign in ([3d28ab5](https://github.com/pocket-id/pocket-id/commit/3d28ab504034f8c15feba68795ade6b357ddeb14) by @stonith404)
- keep the claims table readable next to the preview and on phones ([bb77c9d](https://github.com/pocket-id/pocket-id/commit/bb77c9dd4a5f7f392a5ecb8c70725dee55690419) by @stonith404)
- drop unsaved changes when signing in again as another account ([4353aeb](https://github.com/pocket-id/pocket-id/commit/4353aebed6942a0f51ea7379c7018972560a0a58) by @stonith404)
- return the groups and claims of an updated user ([495bbb4](https://github.com/pocket-id/pocket-id/commit/495bbb4b30335afe7b7e0fa6e396d62ea3a8d37f) by @stonith404)
- stop returning the SCIM token ([d22370a](https://github.com/pocket-id/pocket-id/commit/d22370aeee8afcc63d51958f668318dd65e42617) by @stonith404)
- redact credentials in SCIM endpoint URLs in logs ([049d400](https://github.com/pocket-id/pocket-id/commit/049d40099edfd3d28050602e37968a6bf0ec998b) by @stonith404)
- never return saved SMTP and LDAP passwords ([020f156](https://github.com/pocket-id/pocket-id/commit/020f1561718cf0ff56bc4ab769772f1c6b2fc346) by @stonith404)
- audit the signup token ID instead of the token ([0babaab](https://github.com/pocket-id/pocket-id/commit/0babaab7470758779b4f3671d5e7fcb9c82a3bb3) by @stonith404)
- require users:write to list signup tokens ([283bbf3](https://github.com/pocket-id/pocket-id/commit/283bbf34d6519448b30715796e5c7ea7b1a6cea1) by @stonith404)
- check a client's allowed groups before the consent step ([0ae94e8](https://github.com/pocket-id/pocket-id/commit/0ae94e802ce5c9f9d4bcc4f2d6fa23f2eeb72ef6) by @stonith404)
- introspect client credentials tokens as active ([0074739](https://github.com/pocket-id/pocket-id/commit/0074739fa57f3754d6e6e5e380275f3fdd9fec01) by @stonith404)
- revoke access tokens of grants without a refresh token ([94bc3f4](https://github.com/pocket-id/pocket-id/commit/94bc3f4aec6f479ea52103aa433ed894846c0070) by @stonith404)
- return not found when refreshing the metadata of a missing client ([cca7db5](https://github.com/pocket-id/pocket-id/commit/cca7db5517bc705112ab22546cdd760ce49d1652) by @stonith404)
- return the default custom claims of a created user ([5f723b8](https://github.com/pocket-id/pocket-id/commit/5f723b83b867f9174e0e52f03e1efd3e786c3cdc) by @stonith404)
- keep tokens out of request logs and traces ([71bb2dd](https://github.com/pocket-id/pocket-id/commit/71bb2ddff43b5a851c2dae616a70942382e1d5ab) by @stonith404)
- correct a placeholder in the Swedish translation ([8daa26e](https://github.com/pocket-id/pocket-id/commit/8daa26e2eefe6ac90901d0b584b38ab1eb24521a) by @stonith404)
- keep column chips the same width when toggling them ([83dc6bf](https://github.com/pocket-id/pocket-id/commit/83dc6bf29cd495b9512acc85e6a9801f7f73ddf2) by @stonith404)
- add blank dto imports for swag annotations ([\#1905](https://github.com/pocket-id/pocket-id/pull/1905) by @aclerici38)
- keep tab panels out of the focus order ([3d1a238](https://github.com/pocket-id/pocket-id/commit/3d1a2380f83978d87dd1d9f78bdfd1fa0e2fd954) by @stonith404)
- rename the client column to name in the OIDC client list ([111a159](https://github.com/pocket-id/pocket-id/commit/111a159ecb22388f8375d5ac50899fa093c7d929) by @stonith404)
- keep the backdrop sidebar blurred during page transitions in Firefox ([13ea999](https://github.com/pocket-id/pocket-id/commit/13ea9993a4554fad0aa5dbb8174efb3c8ef9321b) by @stonith404)
- improve design of switch component ([969bf3b](https://github.com/pocket-id/pocket-id/commit/969bf3bbe599a24a771f8db27af7e4bbd6dc3dc9) by @stonith404)
- show the unregistered client notice as a warning alert ([a1b70f0](https://github.com/pocket-id/pocket-id/commit/a1b70f0713081813f82b6939ef18fc86603f16fe) by @stonith404)
- raise the contrast of muted sidebar icons in the backdrop layout ([aaf73c0](https://github.com/pocket-id/pocket-id/commit/aaf73c008f1774873a76f435cbd024c2d12e5951) by @stonith404)
- stop phone menu sheets from picking an item when they open ([738fab0](https://github.com/pocket-id/pocket-id/commit/738fab030e74a4ce062cf0dab632392d64aeab18) by @stonith404)
- report a login code device mismatch like an unknown code ([7080744](https://github.com/pocket-id/pocket-id/commit/708074459b191c66b25d346cf6e3b33fa1fbb237) by @stonith404)
- ignore the request body when resuming an authorize interaction ([39bd163](https://github.com/pocket-id/pocket-id/commit/39bd163baae0005a710f8baf9e78d080c0b67138) by @stonith404)
- reject redirect URIs that net/url and urlpattern read differently ([a4bdd91](https://github.com/pocket-id/pocket-id/commit/a4bdd911dd82303400abae82faf1d19f791b156b) by @stonith404)
- rate limit IPv6 clients by their /64 ([ed9db95](https://github.com/pocket-id/pocket-id/commit/ed9db9578b2fcba547c6d4abf821a6792bbdc0f7) by @stonith404)
- only bind form bodies on the end-session endpoint ([d977893](https://github.com/pocket-id/pocket-id/commit/d977893341251daa5ae2cab16ddf90760e3c8eed) by @stonith404)
- continue the stored interaction on anonymous resumes instead of copying it ([8f7d914](https://github.com/pocket-id/pocket-id/commit/8f7d914480584074ef49e7824e9864f4d4607120) by @stonith404)
- show the consent step after signing in on the interaction page ([911d379](https://github.com/pocket-id/pocket-id/commit/911d379ee3d2f56023b2598005f4d1b62f692bf2) by @stonith404)
- read the passkey registration response before locking the database ([c81767e](https://github.com/pocket-id/pocket-id/commit/c81767ec3063233f8b52c5f710a1373e76395393) by @stonith404)
- reject passkeys with RSA keys larger than 8192 bits ([ccb1782](https://github.com/pocket-id/pocket-id/commit/ccb1782d2bb75491c766e81f8414a6a761d4c1a4) by @stonith404)
- fold only ASCII letters when matching LDAP DNs ([bc67d1c](https://github.com/pocket-id/pocket-id/commit/bc67d1c7136158ef15cb3823c0ef94264c89e497) by @stonith404)
- push SCIM changes whenever the provider's copy differs ([d39eb7f](https://github.com/pocket-id/pocket-id/commit/d39eb7f482a897d852ebe4aed3f70bfacee680fa) by @stonith404)
- check the email change send limit before locking the database ([ac4ca5d](https://github.com/pocket-id/pocket-id/commit/ac4ca5d16fe903710a946b9cc44d0bc2b82537ed) by @stonith404)
- limit request body and header sizes globally ([cf6a11c](https://github.com/pocket-id/pocket-id/commit/cf6a11cba3d9c73a5c469cd7023efd544c323d6c) by @stonith404)
- reject tokens whose client lost the API access they carry ([3e98e90](https://github.com/pocket-id/pocket-id/commit/3e98e90042efffee9dbcb8ea398d7dba4bb7dec9) by @stonith404)
- check the client's group restriction for OAuth tokens on the management API ([fde7840](https://github.com/pocket-id/pocket-id/commit/fde7840e1491d6a59325d43a279b2081cba00a36) by @stonith404)
- keep the trailing-slash redirect on the same origin ([f907150](https://github.com/pocket-id/pocket-id/commit/f907150dfb4f94559c448f5f2c9223d21d2f7e1e) by @stonith404)
- read the user code state without resolving the client during device approval ([c5a0530](https://github.com/pocket-id/pocket-id/commit/c5a0530ed199397b85fa5bd24aba148a88a4f01a) by @stonith404)
- keep updating groups with thousands of members on SQLite ([968d69e](https://github.com/pocket-id/pocket-id/commit/968d69e15b518cdad490245df54384533005a5c5) by @stonith404)
- sync an LDAP group that was re-created under the same name ([418e47f](https://github.com/pocket-id/pocket-id/commit/418e47fbefbe69ccc156c3ab0406004266c58f8c) by @stonith404)
- keep uploaded SVGs from running scripts when opened directly ([b4b846a](https://github.com/pocket-id/pocket-id/commit/b4b846a9ab1293d6bd57f558fa062c15ef7f224c) by @stonith404)
- reject custom claim names that match a reserved claim after case folding ([422c0c7](https://github.com/pocket-id/pocket-id/commit/422c0c7aa65dea145a9e247ae5941d5bd6d245ba) by @stonith404)
- stop restarts from reviving deleted signup tokens from before 2.12 ([5dbe2a9](https://github.com/pocket-id/pocket-id/commit/5dbe2a959c7153f8632296db2db669ef39848d6d) by @stonith404)
- revoke approved device codes when the user revokes an app ([42e3683](https://github.com/pocket-id/pocket-id/commit/42e3683494e20be38c4aeaa53caec0b1d50d9cdb) by @stonith404)
- discard pending interactions when the user revokes an app ([22cae92](https://github.com/pocket-id/pocket-id/commit/22cae92fbf11470e2c2b5755af152d7e0f9a6a04) by @stonith404)
- revoke a metadata document client's tokens together with its consent ([3646c5d](https://github.com/pocket-id/pocket-id/commit/3646c5d2aa8768a5d9f74ec4f04a2b9aa82f6c7a) by @stonith404)
- send back-channel logout to clients whose ID contains a slash ([7eb637c](https://github.com/pocket-id/pocket-id/commit/7eb637c90c99b1a65916840aff59901ee43d02e2) by @stonith404)
- ignore authorize parameters that were not pushed when a pushed request is used ([6dd9a7e](https://github.com/pocket-id/pocket-id/commit/6dd9a7ebadc3312abd7f65a359fcc97b422bb16e) by @stonith404)
- build the token claims of code and device code exchanges from the approved scopes and current user data ([3286d3e](https://github.com/pocket-id/pocket-id/commit/3286d3ea79da2098cd787b5c3273b7e20a5ce80d) by @stonith404)
- rate limit changes of the own username or email per user ([8edbafb](https://github.com/pocket-id/pocket-id/commit/8edbafbc75fdf8e48ed214652c38f5c774cb0226) by @stonith404)
- turn away cancelled requests in the rate limiter instead of letting them through ([71034f0](https://github.com/pocket-id/pocket-id/commit/71034f0f5800916bb78c993a17e6a4f540f36e43) by @stonith404)
- create requested login codes in the background so the response doesn't reveal registered emails ([2c39f07](https://github.com/pocket-id/pocket-id/commit/2c39f07f70b5738294aa6d277e5e259c982cb0d0) by @stonith404)
- refuse to send verification emails while email verification is disabled ([ac9b936](https://github.com/pocket-id/pocket-id/commit/ac9b936cb7172943ab4ca38d6b0b4b016c1482d4) by @stonith404)
- reject dates that can't be encoded as JSON again once stored ([3e9d941](https://github.com/pocket-id/pocket-id/commit/3e9d9417dc61230d0e7a0b2a0926da9d0f9db957) by @stonith404)
- keep the previous archive when an export fails ([7850c5b](https://github.com/pocket-id/pocket-id/commit/7850c5bca7498c82313631ee11fc54ae0976737b) by @stonith404)
- keep idle clients in the rate limiters until their burst has refilled ([f848a9d](https://github.com/pocket-id/pocket-id/commit/f848a9d1c52bd84cec0dad810998665ff57225d9) by @stonith404)
- keep the SMTP password out of errors for a malformed SMTP host or port ([91f07be](https://github.com/pocket-id/pocket-id/commit/91f07be573e47d3322709e5b4af459db8bf5279a) by @stonith404)
- stop login code links from signing in a browser that is already signed in ([2ff0dc4](https://github.com/pocket-id/pocket-id/commit/2ff0dc4db51f2509670cfb4599db55758f7a81a5) by @stonith404)
- ignore the issuer audience when checking a token's API access ([f057c14](https://github.com/pocket-id/pocket-id/commit/f057c14cb2efe8f6079e1b34d86a47e4c225659d) by @stonith404)
- close the database after an export so the SQLite file isn't left locked ([9d3b3b0](https://github.com/pocket-id/pocket-id/commit/9d3b3b029730401b3c7ba286e6f39f4bf115f527) by @stonith404)
- keep a gap between adjacent selected table rows ([5eea5e2](https://github.com/pocket-id/pocket-id/commit/5eea5e26d454435814fdd188d6c2c4f5c273c61b) by @stonith404)
- keep feature tiles under the pointer while their descriptions open on the welcome step ([7b07f65](https://github.com/pocket-id/pocket-id/commit/7b07f65c7cf76ac726afb7ee04d4d26248f1208b) by @stonith404)
- apply PATCH updates to the row locked in the service transaction ([a89d218](https://github.com/pocket-id/pocket-id/commit/a89d21804794577c51d6cfb47c393d07597c96e6) by @stonith404)
- keep long dialog content from overflowing the dialog width ([cbf37c2](https://github.com/pocket-id/pocket-id/commit/cbf37c24cb5f6453a3fec965214b6c05a1ca74b9) by @stonith404)
- use short action labels in confirm dialogs instead of repeating the item name ([475834f](https://github.com/pocket-id/pocket-id/commit/475834fc8bb6fefb65c79ca0708f4103266ca8a6) by @stonith404)
- log failed requests once in the request log instead of a separate error line ([192d094](https://github.com/pocket-id/pocket-id/commit/192d094f7e2ff81bba9c7f620c748ac446e153b9) by @stonith404)
- accept client ID metadata documents that list "none" as a supported auth method ([69d2310](https://github.com/pocket-id/pocket-id/commit/69d231063325e35feb86d0a35ecbfed7408b63a3) by @stonith404)
- treat only * and ** as wildcards in callback URL patterns ([09b391c](https://github.com/pocket-id/pocket-id/commit/09b391c6ffed2510bf8e77eb69349e2999681dcc) by @stonith404)
- require a JSON body to approve a device authorization ([64367d4](https://github.com/pocket-id/pocket-id/commit/64367d4a9a20cbdc3e91663ef63faf7eec6cb57b) by @stonith404)
- drop @ from changelog authors without a GitHub username ([722a310](https://github.com/pocket-id/pocket-id/commit/722a31093f55270bc4deb56462198e6b8d4790b8) by @stonith404)
- allow any valid credential to read the version, features and storage warning ([32594f1](https://github.com/pocket-id/pocket-id/commit/32594f1c51e9731da6e8a8dadb64de9a85cebc7d) by @stonith404)
- keep the wide consent card wide after approving ([a235913](https://github.com/pocket-id/pocket-id/commit/a2359133ea9271008bdd37e9749f442b3771322f) by @stonith404)
- remove broken machine translations that leaked model output and wrong placeholders ([27168bb](https://github.com/pocket-id/pocket-id/commit/27168bb9dac65a0f00b38442aa74b7b3f13b1900) by @stonith404)
- sync LDAP users with an invalid or taken attribute instead of skipping them ([b9fad60](https://github.com/pocket-id/pocket-id/commit/b9fad60fdcbd60e3e3fc91d9c370527b929ff93e) by @stonith404)
- use nb as the language code of Norwegian Bokmål ([1a8feb4](https://github.com/pocket-id/pocket-id/commit/1a8feb4448e271b1ca1038dd0ba6088c39342cd0) by @stonith404)
- only let users change their own profile picture when self-service account editing is on ([e717c94](https://github.com/pocket-id/pocket-id/commit/e717c94a8dfe23b693fd466de07ff70d6848efbd) by @stonith404)
- make UI and email strings translatable as whole sentences ([0708d0c](https://github.com/pocket-id/pocket-id/commit/0708d0ccb1fc1d43acef7779f7cc7dc88bbd007a) by @stonith404)
- keep the scrollbar gutter so switching tabs doesn't shift the layout ([30faa00](https://github.com/pocket-id/pocket-id/commit/30faa00999ce41f810e8c0697ba187e8b622aad9) by @stonith404)
- serve the MCP endpoint only at /api/admin/mcp ([ac3a462](https://github.com/pocket-id/pocket-id/commit/ac3a462de94c5962dac797477e2d3d2f1c6935d1) by @stonith404)
- only revoke refresh tokens that are still usable ([2286257](https://github.com/pocket-id/pocket-id/commit/22862577612b80fd31261d8062835a4a30c6f7da) by @stonith404)
- limit client assertion length and give one error for every issuer, key and signature failure ([066ec36](https://github.com/pocket-id/pocket-id/commit/066ec36112aca8a0be853910742a3f47c17aecf6) by @stonith404)
- truncate overlong user agents before parsing and storing them ([2b6f626](https://github.com/pocket-id/pocket-id/commit/2b6f626e0e18c4f4fb0366c2619641557f8c5a8f) by @stonith404)
- refuse metadata document redirect URIs without a host or on Pocket ID's own host ([37fb88b](https://github.com/pocket-id/pocket-id/commit/37fb88bcaf178129ba3f78b8ed4739ae1e02954d) by @stonith404)
- let a newly signed-in account go through the interaction steps itself ([049f6a5](https://github.com/pocket-id/pocket-id/commit/049f6a520cc6d362406f86197f65f1e29f6ac220) by @stonith404)
- encode IDs as single path segments in frontend API requests ([d31290e](https://github.com/pocket-id/pocket-id/commit/d31290ecb510a0a05d6aaffe5df278ad32dc52ef) by @stonith404)
- cap client values and escape the path in request logs ([1ee8a21](https://github.com/pocket-id/pocket-id/commit/1ee8a2134c6017384d2e86a339ccce05450f8ffc) by @stonith404)
- allow only the redirect URI's origin in the form_post form-action policy ([dfd94bf](https://github.com/pocket-id/pocket-id/commit/dfd94bf7f31fb6d8c1dabbe0d624ce9d8273bb20) by @stonith404)
- always ask for consent in the device flow ([dbed6a9](https://github.com/pocket-id/pocket-id/commit/dbed6a98cf31a3654421c691f8ccb1a1b2cb2ec4) by @stonith404)
- accept metadata document client IDs only in their canonical spelling ([bbd882e](https://github.com/pocket-id/pocket-id/commit/bbd882efd813cc17b8c7666b3adc25293c8eaf1e) by @stonith404)
- refuse overlong URLs before pattern matching ([0ff09bb](https://github.com/pocket-id/pocket-id/commit/0ff09bb02e0c67d7cb5069a5a2ed955e72c467e2) by @stonith404)
- keep the initial admin setup closed while LDAP is enabled ([dafb20f](https://github.com/pocket-id/pocket-id/commit/dafb20f0bd24530d1ce4a74b8c0cc999422165d6) by @stonith404)
- refuse emailed login codes after the email changed ([02110e1](https://github.com/pocket-id/pocket-id/commit/02110e18243d5e10b8127ba646e5fbe0ab0608f8) by @stonith404)
- compare the audience of API tokens exactly ([0e23d25](https://github.com/pocket-id/pocket-id/commit/0e23d2580c71e7157d5caa29b695d61d51f94835) by @stonith404)
- rewrite HEAD to GET only on the request passed to gin ([31dea12](https://github.com/pocket-id/pocket-id/commit/31dea12d786e3fa778320014f8134a1872eba1ca) by @stonith404)
- truncate the invalid callback URL pattern warning ([44f939d](https://github.com/pocket-id/pocket-id/commit/44f939d1cd6d5527a80c2d5267c8eba66ffc5f2e) by @stonith404)
- limit request bodies of the OIDC protocol endpoints to 64 KiB ([7a5eafb](https://github.com/pocket-id/pocket-id/commit/7a5eafb0cca65d035325ba589ccc2ad119f31221) by @stonith404)
- never let a pass-through custom claim replace a claim the policy maps ([d36622a](https://github.com/pocket-id/pocket-id/commit/d36622afebee51c889f99b533cb01a11a3a0c665) by @stonith404)
- ask for the passkey instead of accepting a leftover reauthentication proof at the authorize endpoint ([c18d061](https://github.com/pocket-id/pocket-id/commit/c18d061ea87b340da6b275bb8abaf5bf7713b263) by @stonith404)
- write audit entries even when the client disconnects ([28232ab](https://github.com/pocket-id/pocket-id/commit/28232ab09c0928c19738bb3993c35cd9215c96f3) by @stonith404)
- fail a login code sign-in whose audit entry can't be written ([5f8efc2](https://github.com/pocket-id/pocket-id/commit/5f8efc2df49e0b5cc20570a0e2ff18e55161fdea) by @stonith404)
- strip invalid UTF-8 from user agents before storing them ([b16edd4](https://github.com/pocket-id/pocket-id/commit/b16edd40a5865eb6c14eba32f9d03c7921886545) by @stonith404)
- name frontend page spans after the route instead of the path ([924e99e](https://github.com/pocket-id/pocket-id/commit/924e99efb02c572bd7ca43549ab1964cc66c24d4) by @stonith404)
- escape SCIM resource IDs only once ([dbf8204](https://github.com/pocket-id/pocket-id/commit/dbf8204eaddc1dca54ee3b3c08e2020cc53d13eb) by @stonith404)
- push emptied SCIM groups and leave out members the provider refused ([30599b4](https://github.com/pocket-id/pocket-id/commit/30599b4d32fb0a2f2a8f66c73c8db2c97e46b463) by @stonith404)
- refuse client assertions that expire after the year 9998 ([8322f52](https://github.com/pocket-id/pocket-id/commit/8322f52acc452db95d9c1d0f42d33abfa7bbc21d) by @stonith404)
- refuse a federated credential with an empty public key list ([2840b83](https://github.com/pocket-id/pocket-id/commit/2840b83a6dd8dc42b06c389303fc39c1a9ded35d) by @stonith404)
- bind an interaction to the session that answers its steps instead of to the user ([f5b23fd](https://github.com/pocket-id/pocket-id/commit/f5b23fdacd43cdd8ee5d7b9ceb9ecf3a634a02a7) by @stonith404)
- let a user without an email be updated while emails are required ([560449a](https://github.com/pocket-id/pocket-id/commit/560449a7fb822f88ee0b4855365cf17e9af7d97c) by @stonith404)
- compare email addresses without regard to letter case ([4cebfd5](https://github.com/pocket-id/pocket-id/commit/4cebfd54c312e871b33c6ca47b1d5fe20e5511f4) by @stonith404)
- verify a token's signature before decoding its claims ([a1e6bf0](https://github.com/pocket-id/pocket-id/commit/a1e6bf050ccbe36725b73ab4725520c08ef2b694) by @stonith404)
- revoke the tokens of a code that two requests redeem at the same time ([9725eef](https://github.com/pocket-id/pocket-id/commit/9725eef039a5a2c7c6ff33bcc1b52351c6651af6) by @stonith404)
- revoke refresh tokens added by a refresh that is still committing ([b92e439](https://github.com/pocket-id/pocket-id/commit/b92e439c64e3c9cf7af77ee34f22e2007f5f8f7c) by @stonith404)
- normalize request values before validating them ([2a67cd6](https://github.com/pocket-id/pocket-id/commit/2a67cd6a53d5384d991e97db6ab4752090672b56) by @stonith404)
- only refuse an update for the rule violations it introduces ([7fe918c](https://github.com/pocket-id/pocket-id/commit/7fe918cbe36b0eff1d15014b23f2a27d5215df41) by @stonith404)
- deactivate accounts that may not sign in at SCIM service providers ([dc15bad](https://github.com/pocket-id/pocket-id/commit/dc15badd4cfc7a62d3cf110ec9fc4b227dc1a1f8) by @stonith404)
- show that a signup token without groups gives the default groups ([6780c03](https://github.com/pocket-id/pocket-id/commit/6780c03cd0dddebc4e7dd47f691d7f559ae9d42d) by @stonith404)
- run the upgrade tool on one replica at a time ([84715ab](https://github.com/pocket-id/pocket-id/commit/84715ab200125481f7c4d28445deeaf5bf8ef95d) by @stonith404)
- cancel outdated list requests when a newer one starts ([03a7740](https://github.com/pocket-id/pocket-id/commit/03a77400f8e50aea6802bf11e1ebe443e7812d32) by @stonith404)
- bound the SCIM retry wait and time out outbound requests ([42caf1d](https://github.com/pocket-id/pocket-id/commit/42caf1d73ca5b563c0d416a04487ece6f6529340) by @stonith404)
- make the login code device token a host-only cookie ([5d29aab](https://github.com/pocket-id/pocket-id/commit/5d29aab1fdad0c215c342dba9639baee2f8591c7) by @stonith404)
- validate application configuration updates against the values in effect ([4ee18eb](https://github.com/pocket-id/pocket-id/commit/4ee18eb03a22dc6514fb32f0f53bd8c102513a63) by @stonith404)
- require the SMTP and LDAP password again when its server changes ([c53c622](https://github.com/pocket-id/pocket-id/commit/c53c62266a1b94f7dadfd81b7ee3f1d1cd815cd6) by @stonith404)
- record when the LDAP sync enables a user again ([ef00ed1](https://github.com/pocket-id/pocket-id/commit/ef00ed1a20b7f819aaecbf94ceda27f11f5cd9c8) by @stonith404)
- run one LDAP sync at a time ([05d2b5a](https://github.com/pocket-id/pocket-id/commit/05d2b5a57bc312e6a1706c3181af78bccad261f6) by @stonith404)
- keep line breaks out of email headers ([bc7d89a](https://github.com/pocket-id/pocket-id/commit/bc7d89a06097b17a93d5ee48c5b92938450147f1) by @stonith404)
- refuse a one-time-access-token argument that matches two users ([9dde9d8](https://github.com/pocket-id/pocket-id/commit/9dde9d8cfa6f532b8a9ebcb65373044b3deaea70) by @stonith404)
- only let a browser session change its own email ([df27b8b](https://github.com/pocket-id/pocket-id/commit/df27b8bbcf13d2692ed52ab2b8111fb0d5c6e470) by @stonith404)
- write only the references when saving memberships and allowed groups ([9027b8f](https://github.com/pocket-id/pocket-id/commit/9027b8feedb013c06e27ae6187eaebce498aab61) by @stonith404)
- lock API keys before renewing them and rename passkeys in one statement ([4f537a6](https://github.com/pocket-id/pocket-id/commit/4f537a6ac8ad5f7b88c8570169e8f1117ad9c2fe) by @stonith404)
- load the SCIM sync snapshot without one bind variable per user ([43a4dd7](https://github.com/pocket-id/pocket-id/commit/43a4dd733d79e439988e4ad885bb03ff9bdff127) by @stonith404)
- share one copy of a file among its readers in the database storage ([190d825](https://github.com/pocket-id/pocket-id/commit/190d82583c341118cbefd759994a1f7d504e3ec5) by @stonith404)
- continue the authorization after signing in another way ([d144e36](https://github.com/pocket-id/pocket-id/commit/d144e369eb7c2ecb4f93920750fd84027dbef19c) by @stonith404)
- refuse logout requests of a disabled client ([49dddd5](https://github.com/pocket-id/pocket-id/commit/49dddd514e89e5c5c265906383f4ee5590aa3651) by @stonith404)
- track application assets in the database so every replica serves the latest upload ([59f65bb](https://github.com/pocket-id/pocket-id/commit/59f65bbf9c2ed80db81c7e10d2817bb92b1f9aa8) by @stonith404)
- detect the cluster address of a replica instead of advertising the wildcard address ([\#1937](https://github.com/pocket-id/pocket-id/pull/1937) by @stonith404)
- let an older replica leave the built-in permissions and claim policy of a newer version alone ([7585cf5](https://github.com/pocket-id/pocket-id/commit/7585cf5edf986fe5bbf44d1fba63b05654948b6d) by @stonith404)
- keep the settings of other versions in the app config and apply defaults when reading it ([5096b52](https://github.com/pocket-id/pocket-id/commit/5096b52de256fb6abe45340a4500a8a001472985) by @stonith404)
- refuse to rotate keys while Pocket ID is running ([0ceb02f](https://github.com/pocket-id/pocket-id/commit/0ceb02f031eb911469b08867fb3717ce688101fa) by @stonith404)
- merge concurrent consents into the same record ([92185a7](https://github.com/pocket-id/pocket-id/commit/92185a721c13976e0439fc45b6d68b72d4338b63) by @stonith404)
- lock the owner of custom claims while replacing them ([5fa7ce5](https://github.com/pocket-id/pocket-id/commit/5fa7ce55152f87477339843480d8a683f870afb5) by @stonith404)
- lock the groups a user joins or leaves ([864d754](https://github.com/pocket-id/pocket-id/commit/864d75417e5059a045e79695889f62dc4fa72905) by @stonith404)
- run a manual SCIM sync in the turn of the sync actor ([0095302](https://github.com/pocket-id/pocket-id/commit/0095302ab5770dc799d8a934560b2f9ac926a9fa) by @stonith404)
- refuse to store uploads on the disk of each replica in high-availability mode ([b374e8f](https://github.com/pocket-id/pocket-id/commit/b374e8f319f7177fc0bef0bf76ac5644497d22f7) by @stonith404)
- show the username in the account menu when the display name is empty ([e689814](https://github.com/pocket-id/pocket-id/commit/e689814d58a06b89145834874cdab3f853a94895) by @stonith404)
- drain requests before a replica stops and report liveness while it starts ([0b881ad](https://github.com/pocket-id/pocket-id/commit/0b881ad0a8877e6c353640a8bcc89cbb92506bdb) by @stonith404)
- resume the LDAP and SCIM sync schedules instead of syncing on every replica start ([db55df6](https://github.com/pocket-id/pocket-id/commit/db55df6579465fa18327d1f591ff8c2f9a2492c9) by @stonith404)
- finish the background work of requests before a replica stops ([830cfe3](https://github.com/pocket-id/pocket-id/commit/830cfe3513b239ff239f3d722facb2045d7615cd) by @stonith404)
- share the latest version check between replicas ([f46ae67](https://github.com/pocket-id/pocket-id/commit/f46ae6768ce33f13c0031430c29033e3108c462d) by @stonith404)
- slide in the phone drawer and sheets in Safari ([42f9635](https://github.com/pocket-id/pocket-id/commit/42f963593bf3aea38a44daa1c015c4dc4ecdd8bf) by @stonith404)
- translate the access denied message on the interaction error page ([596321e](https://github.com/pocket-id/pocket-id/commit/596321e625c09c156bb9d894a3a0c5bac947dc90) by @stonith404)
- use forward slashes for upload entries in exports on Windows ([ce94b43](https://github.com/pocket-id/pocket-id/commit/ce94b433d45e022f7f2afaa543327ad25fb3f0e7) by @stonith404)
- show the audit log when it lists a deleted user ([1ba4840](https://github.com/pocket-id/pocket-id/commit/1ba48406712b2d0bdcd068e0219e861071fe9163) by @stonith404)
- show environment variable notices on the configuration page as banners ([5c7b6e0](https://github.com/pocket-id/pocket-id/commit/5c7b6e03211d7297d05d9ebea0e2e9f8b9c74d20) by @stonith404)
- list apps without a launch URL openly when no app can be opened ([f28ee87](https://github.com/pocket-id/pocket-id/commit/f28ee87719d0592ee5c8f94b1ea47c234dc80581) by @stonith404)
- mark the selected appearance option like the other choice cards ([1c6ebfe](https://github.com/pocket-id/pocket-id/commit/1c6ebfe069046a02dba8305d3c3c3abba590f790) by @stonith404)
- serve the stored latest version while it refreshes in the background ([2b3c891](https://github.com/pocket-id/pocket-id/commit/2b3c8916b20f2df30a2654d5807a955b3489dfa2) by @stonith404)
- keep the hash of a link when it asks to sign in first ([31b35f2](https://github.com/pocket-id/pocket-id/commit/31b35f2f1a0285c6a2fce108fed870bbf41916b3) by @stonith404)
- keep setting row icons at the top of rows with long text ([bfe649e](https://github.com/pocket-id/pocket-id/commit/bfe649e583c58be3000b512037d99fda4a5dd857) by @stonith404)
- make enabling LDAP the primary action while it is off ([bf82de5](https://github.com/pocket-id/pocket-id/commit/bf82de5d032183f6c361e11046b70a1a754ba948) by @stonith404)
- require sudo to enrol a passkey when an admin has removed all of theirs ([64b6dea](https://github.com/pocket-id/pocket-id/commit/64b6deaa17bedf1868c28ad1391c893f2d9e2e27) by @stonith404)
- bound SCIM listings so a provider can't page forever or exhaust memory ([309d324](https://github.com/pocket-id/pocket-id/commit/309d3247e0e3c23ffee4596853be784725cfd938) by @stonith404)
- reject signup links while user signups are disabled ([3332057](https://github.com/pocket-id/pocket-id/commit/333205750eb389534f538ca822215e6ff793665b) by @stonith404)
- limit the session duration to between 1 minute and one year ([5267f28](https://github.com/pocket-id/pocket-id/commit/5267f282d14e79324060edfc586c8441a33b5230) by @stonith404)
- delete account data from browser storage once nobody is signed in ([b0f33ca](https://github.com/pocket-id/pocket-id/commit/b0f33ca683240ab3dd6f49412df60e56a5ceb53d) by @stonith404)
- never match javascript: or data: callback URLs against wildcard patterns ([b1f6219](https://github.com/pocket-id/pocket-id/commit/b1f62198ae85089119ad51bc48255b724d70edba) by @stonith404)
- keep S3 listings and deletes inside the storage folder instead of matching keys that share its name ([598ad3c](https://github.com/pocket-id/pocket-id/commit/598ad3ce721e6352853f773e775b976c97b2fe16) by @stonith404)
- show the translated sign-ups closed message for the signup_disabled error ([6b0f302](https://github.com/pocket-id/pocket-id/commit/6b0f30200af333b1030728e9d9fcd1201c7e8fec) by @stonith404)
- build on 32-bit platforms, where the baseline migration version overflowed int ([ccc65b1](https://github.com/pocket-id/pocket-id/commit/ccc65b1f1653d2710144a2e3b652919fe0ca700c) by @stonith404)
- read minified second durations in motion tokens ([b73e012](https://github.com/pocket-id/pocket-id/commit/b73e01240a8353a66b3223679f4c9e18c102d4a6) by @stonith404)
- hide the granted scopes after signing in with the panel layout ([32a848c](https://github.com/pocket-id/pocket-id/commit/32a848c867031061203aa760a52c26ac009b0c89) by @stonith404)
- clarify login code, audit log and device sign-in texts and remove unused strings ([3492cd0](https://github.com/pocket-id/pocket-id/commit/3492cd0598ef83edb45ab23cd6f6fc078d897f12) by @stonith404)
- keep the account page working while the email is not verified yet ([7679ec1](https://github.com/pocket-id/pocket-id/commit/7679ec184d3e82c04bc2923ed96e4a2be20b3118) by @stonith404)
- hide the developers tab until the email is verified ([b76401c](https://github.com/pocket-id/pocket-id/commit/b76401c08235e2b1dcdcafc0c21111083ffc1763) by @stonith404)
- reject unknown members and sort groups stably in the MCP group tools ([d37bdb3](https://github.com/pocket-id/pocket-id/commit/d37bdb3773b8a076fc7092c78a2f108aa6abf620) by @stonith404)
- show an error instead of signing out when Pocket ID is opened over insecure HTTP ([df2b9ec](https://github.com/pocket-id/pocket-id/commit/df2b9eca42bace0fec08f6576ad416df13878e82) by @stonith404)
- make the login code tests pass in CI ([8928949](https://github.com/pocket-id/pocket-id/commit/892894932916aa1472f23ea4d9aae73df324fc48) by @stonith404)
- run the upgrade tool from the cache folder so it works when /tmp is noexec ([9ad7d00](https://github.com/pocket-id/pocket-id/commit/9ad7d000a18c1d3ff7b82b3c8bac74b18e5f7c53) by @stonith404)
- merge custom claims with the same key from several groups ([045f266](https://github.com/pocket-id/pocket-id/commit/045f266249931fa5bc31054b997d748c6b12eb1d) by @stonith404)
- load a user's details again after the group member counts change ([fcebcb4](https://github.com/pocket-id/pocket-id/commit/fcebcb4659b985042236b2e95431800759980d9b) by @stonith404)
- send the login code redirect to same-origin pages outside the app ([f092e6f](https://github.com/pocket-id/pocket-id/commit/f092e6f4d648736a368f4c7855540a308f272b17) by @stonith404)

### Documentation

- point the docs links at the pages of the rewritten docs ([35881c5](https://github.com/pocket-id/pocket-id/commit/35881c539b29259206c4bf82213c840cb8b5a79b) by @stonith404)
- open forms in sheets and pickers in dialogs ([c803e18](https://github.com/pocket-id/pocket-id/commit/c803e188e0bc33d84d6f1330bb7ecbd7b9e2d3f9) by @stonith404)

### Performance Improvements

- drop icons and share root certificates in the FIDO attestation metadata ([85aa0da](https://github.com/pocket-id/pocket-id/commit/85aa0da7cb194d43ebec53e89b23310fe50e7ba1) by @stonith404)

### Other

- build next image for `v*` branches ([3501c9f](https://github.com/pocket-id/pocket-id/commit/3501c9f36507453380f9da71bcaa0aa86b652660) by @stonith404)
- show branch-based version in next builds ([2425fea](https://github.com/pocket-id/pocket-id/commit/2425fea2fc1b5468b7737a3b328f9930664420c6) by @stonith404)
- split the JWT service into feature-owned keys ([3cf63cc](https://github.com/pocket-id/pocket-id/commit/3cf63ccda92ee3ae70f018156d0042fd26cee0ae) by @stonith404)
- move the UI components into a shared @pocket-id/ui package ([eeaaabb](https://github.com/pocket-id/pocket-id/commit/eeaaabbe85d3abb9d9460a10d29dc7383033c0b0) by @stonith404)
- point the e2e export fixture symlink at the backend images ([80533ca](https://github.com/pocket-id/pocket-id/commit/80533ca9389116d3392c845e546ab2fe530863a9) by @stonith404)
- update AAGUIDs ([980b21a](https://github.com/pocket-id/pocket-id/commit/980b21aa2e821d5e74cb602989955136d69c786d) by @pocket-id-bot\[bot\])
- update francis to 0.2.1 ([d675d33](https://github.com/pocket-id/pocket-id/commit/d675d33db8bee30dcaa39f9299d2eb6a45bbf20a) by @stonith404)
- Bump follow-redirects from 1.16.1 to 1.16.2 ([\#1891](https://github.com/pocket-id/pocket-id/pull/1891) by @dependabot\[bot\])
- replace the Lucide icons with Solar ([e9f82ab](https://github.com/pocket-id/pocket-id/commit/e9f82ab5a0cb1d508207833e3ae69edf0cb646b3) by @stonith404)
- shard end-to-end tests across isolated stacks ([865ec86](https://github.com/pocket-id/pocket-id/commit/865ec86e6257e87e4668158c59df2168d2df6eaf) by @stonith404)
- migrate the SQLite test database once per test binary ([5910387](https://github.com/pocket-id/pocket-id/commit/5910387650896c2d2383d4a15236f68fe9113f43) by @stonith404)
- show optional field labels as a subtle Optional caption ([c1fa845](https://github.com/pocket-id/pocket-id/commit/c1fa8459cfb71d9fa6307fa7f8ae648fad32bfd7) by @stonith404)
- accent the selected checkmarks, tab indicator and active nav icons ([02ab042](https://github.com/pocket-id/pocket-id/commit/02ab042ba713fe861677e9f89d893ae6620657c2) by @stonith404)
- remove overwhelming text across the UI ([b61793b](https://github.com/pocket-id/pocket-id/commit/b61793b2101ee14c8846d86e93209c73a37f8891) by @stonith404)
- expect slash-separated paths from filesystem storage listings ([32f2902](https://github.com/pocket-id/pocket-id/commit/32f29022ba8a57b1c3811caba0fc690ccc03064c) by @stonith404)
- Bump the "all-dependencies" group with 4 updates across multiple ecosystems ([\#1902](https://github.com/pocket-id/pocket-id/pull/1902) by @dependabot\[bot\])
- add 15-minute login code expiration ([19e2fe8](https://github.com/pocket-id/pocket-id/commit/19e2fe8dda90415aaeb91521a440f8e9bd2ca8be) by @stonith404)
- migrate users, user groups and OIDC clients into modules ([bb8fbcb](https://github.com/pocket-id/pocket-id/commit/bb8fbcbce3d1d9493a26783d2ef3ee5b95a22982) by @stonith404)
- merge the searchable multi-select into the multi-select ([5e96f5e](https://github.com/pocket-id/pocket-id/commit/5e96f5ea9b8e4634d55da403a58e2dc5dd9cc619) by @stonith404)
- wait for the logout delivery when signing a user out everywhere ([6f63071](https://github.com/pocket-id/pocket-id/commit/6f63071c17ea581632cc5a2cb778435d36cdf802) by @stonith404)
- drop the redundant avatar from the user detail header ([1f7484d](https://github.com/pocket-id/pocket-id/commit/1f7484d294485453e7da59e99cba16dc0c28bc10) by @stonith404)
- tighten the detail header spacing below the title and lift the breadcrumb ([5e666f2](https://github.com/pocket-id/pocket-id/commit/5e666f206de9583e72c91146e815e0a6a9821ecd) by @stonith404)
- send only changed fields in frontend updates ([dc48170](https://github.com/pocket-id/pocket-id/commit/dc48170fcf3f95ac7bf34aaf1cea911d16f6d433) by @stonith404)
- generate the OpenAPI spec with fuego from typed handlers instead of swag annotations ([0f19f04](https://github.com/pocket-id/pocket-id/commit/0f19f0463006c9ac6b336a7fc1763e307d3b7066) by @stonith404)
- strip JPEG and PNG metadata without exifremove ([628bec3](https://github.com/pocket-id/pocket-id/commit/628bec3456e19bbd60253ec45e3094bd3d6bec4b) by @stonith404)
- Bump the "all-dependencies" group with 4 updates across multiple ecosystems ([\#1911](https://github.com/pocket-id/pocket-id/pull/1911) by @dependabot\[bot\])
- Bump glob from 13.0.6 to 13.0.7 ([\#1907](https://github.com/pocket-id/pocket-id/pull/1907) by @dependabot\[bot\])
- move passkey models and DTOs into the webauthn module ([fe9c0f5](https://github.com/pocket-id/pocket-id/commit/fe9c0f5ef489fd17f8cf657adb953a2b6b66db06) by @stonith404)
- migrate custom claims into a module ([ad2b6ca](https://github.com/pocket-id/pocket-id/commit/ad2b6ca2aeac38b9f75c3271dd3621dd63f38108) by @stonith404)
- migrate application assets into a module ([7eb0504](https://github.com/pocket-id/pocket-id/commit/7eb0504eddfae613f7642e7b42930f717e8fa37b) by @stonith404)
- move the application configuration endpoints and DTOs into the appconfig package ([ad2de65](https://github.com/pocket-id/pocket-id/commit/ad2de651ab78f70e30e391417d87cdd5b52a5c60) by @stonith404)
- migrate the e2e test endpoints into a module ([240dd04](https://github.com/pocket-id/pocket-id/commit/240dd04348c9cdae06c639c428d4cb477aa209b5) by @stonith404)
- move export and import into a backup package ([42d8556](https://github.com/pocket-id/pocket-id/commit/42d85562b04c7952731d501f4c9549e8cc55e260) by @stonith404)
- move the remaining cron jobs into the packages they belong to ([979a83c](https://github.com/pocket-id/pocket-id/commit/979a83cbd2fd6201deb3ab0eac25088ac856a824) by @stonith404)
- register the healthcheck route in the router and remove the controller package ([835c4bc](https://github.com/pocket-id/pocket-id/commit/835c4bc88808e4599c5f9277cb14b204f526f6e6) by @stonith404)
- move the database storage model into the storage package ([10389b3](https://github.com/pocket-id/pocket-id/commit/10389b38f0928305dc0a6ea44b60d63e243bb149) by @stonith404)
- remove unused utils ([a43ba39](https://github.com/pocket-id/pocket-id/commit/a43ba39772bba4cebebb24eaf9a0f546f0198cb1) by @stonith404)
- move the authenticator metadata helpers into the webauthn module ([ed65ea2](https://github.com/pocket-id/pocket-id/commit/ed65ea2e78945fd62f6bcd7d3a28e1accfb99ad4) by @stonith404)
- move the IP range helpers into the iplocation package ([e19220f](https://github.com/pocket-id/pocket-id/commit/e19220f4cfdd952e6fa7d3e1145e47ebd0390728) by @stonith404)
- inline the JWT claims helper into the claim mappings preview ([46d6e45](https://github.com/pocket-id/pocket-id/commit/46d6e45fe31d941b5fa33d65d88d4ef404fa287f) by @stonith404)
- move the duration formatting into the one-time access module ([3ef6da7](https://github.com/pocket-id/pocket-id/commit/3ef6da70c358f1d592e5e984bc9c899c168ddb52) by @stonith404)
- move the confirmation prompt into the cmds package ([7641970](https://github.com/pocket-id/pocket-id/commit/7641970683d8eb1c50b610679839a91dc6b8f6d2) by @stonith404)
- create the e2e test module with the other modules ([82d5838](https://github.com/pocket-id/pocket-id/commit/82d5838199d30dee4ca3b286d7b193d65d7a3538) by @stonith404)
- lint the e2e test module ([8cb0fae](https://github.com/pocket-id/pocket-id/commit/8cb0fae5060373f9d7019ccf8eb723adfbf94e77) by @stonith404)
- update e2e tests for OIDC client notes ([05ac954](https://github.com/pocket-id/pocket-id/commit/05ac95461934f1b7a395731fde96d3a8ef599797) by @stonith404)
- remove the app config upgrade code ([f99928c](https://github.com/pocket-id/pocket-id/commit/f99928ce7ff0f2ef0b8452ae746a076fd274b584) by @stonith404)
- remove the signup token upgrade code ([9092d21](https://github.com/pocket-id/pocket-id/commit/9092d21b31f6e89d3e8aceada522f37cac134781) by @stonith404)
- remove the stored file upgrade code ([77a92e8](https://github.com/pocket-id/pocket-id/commit/77a92e84875c69da1fcee227174b573dad7cd3c3) by @stonith404)
- replace golang-migrate with a goose baseline ([f3c4bd5](https://github.com/pocket-id/pocket-id/commit/f3c4bd5631996d911065fd6b9e827b50dfcc4673) by @stonith404)
- default invalid sort directions to ascending for custom sorted columns ([8d8fedb](https://github.com/pocket-id/pocket-id/commit/8d8fedbe4d13547a9cebb39e7cf409b616c42e62) by @stonith404)
- declare public and authenticated routes through the access argument ([89f41e6](https://github.com/pocket-id/pocket-id/commit/89f41e68061539477903c9a07c52ea6a0d0ba1b9) by @stonith404)
- overlap the e2e image build with job setup and start shards in parallel ([05c23e4](https://github.com/pocket-id/pocket-id/commit/05c23e4475e27dcd644f80d805f6dc20d7db5ccb) by @stonith404)
- only accept the status of the current save in the unsaved-changes helper ([db8d798](https://github.com/pocket-id/pocket-id/commit/db8d7980b3904b37677e50c07a89d5b74c51007e) by @stonith404)
- run the e2e suite over HTTPS with device-bound sessions ([db4795c](https://github.com/pocket-id/pocket-id/commit/db4795c1a12da96b2c530857e479926cf276987d) by @stonith404)
- match the typographic apostrophes in the sign-in texts ([691d63b](https://github.com/pocket-id/pocket-id/commit/691d63b5476b3dde9cc09aff23fcf57ff2c27ed5) by @stonith404)
- store UI messages as ICU MessageFormat for real plural forms ([4c12293](https://github.com/pocket-id/pocket-id/commit/4c12293f03bdfeb12499d02850a96359d2ab2636) by @stonith404)
- Bump the "all-dependencies" group with 4 updates across multiple ecosystems ([\#1920](https://github.com/pocket-id/pocket-id/pull/1920) by @dependabot\[bot\])
- fix wrong test path of dependabot ([e23295c](https://github.com/pocket-id/pocket-id/commit/e23295c3a1c4dc4dd34553cdbc5c4d687fa765ef) by @stonith404)
- Bump the "all-dependencies" group with 3 updates across multiple ecosystems ([\#1925](https://github.com/pocket-id/pocket-id/pull/1925) by @dependabot\[bot\])
- update codeowners file with correct maintainer team name ([51fbc2e](https://github.com/pocket-id/pocket-id/commit/51fbc2ed354c0b5c5d93ba1d9184b10adc33b50a) by @kmendell)
- pin upgrade tool v3.2.1 ([a4bed7d](https://github.com/pocket-id/pocket-id/commit/a4bed7d06f0797f967de4e11ddfea0547c47d5cd) by @stonith404)
- update export fixture for session-bound interactions ([73bbe33](https://github.com/pocket-id/pocket-id/commit/73bbe338dd51dc2bb6ccefa02fb66a842b0fef42) by @stonith404)
- wait for device login decisions with a Francis signal instead of polling ([7017935](https://github.com/pocket-id/pocket-id/commit/70179353b1a2ed283b8cce196e6be219242e6d38) by @stonith404)
- bump golangci-lint to v2.15.0 ([9802cec](https://github.com/pocket-id/pocket-id/commit/9802ceccb8bdeb8f190423dbd0240d8eaa884e35) by @stonith404)
- stop bumping group timestamps on membership changes ([ced2027](https://github.com/pocket-id/pocket-id/commit/ced202709334392225dc29a2af8f46874d8eab4a) by @stonith404)
- pin upgrade tool v3.4.0 ([3831433](https://github.com/pocket-id/pocket-id/commit/3831433b9e45f1f344119a3610868f57839e1846) by @stonith404)
- add the application asset rows to the example export ([e7c76c6](https://github.com/pocket-id/pocket-id/commit/e7c76c607cb1013fa83288121806378522cc9b95) by @stonith404)
- include the symlinked application assets in the example import archive ([debe7eb](https://github.com/pocket-id/pocket-id/commit/debe7eba1378e0442507905679583732a7d58d4d) by @stonith404)
- update francis to 0.3.0 ([\#1939](https://github.com/pocket-id/pocket-id/pull/1939) by @ItalyPaleAle)
- take the version only from the backend ([ecb2045](https://github.com/pocket-id/pocket-id/commit/ecb204591b28363b55e4bbae593c435ee5c274d6) by @stonith404)
- remove the spaces and dashes hint from the login code page ([56889ce](https://github.com/pocket-id/pocket-id/commit/56889ce50df931ff425e980222cfa543737a7960) by @stonith404)
- format the Helm chart ([df7a3ac](https://github.com/pocket-id/pocket-id/commit/df7a3ac931396a65b59de1fa752dfbda975aee59) by @stonith404)
- cover the device code switch and scope icons in e2e ([f099885](https://github.com/pocket-id/pocket-id/commit/f099885ed4ba4f85229bfd0294b597b3f207d8ec) by @stonith404)
- upgrade the Pocket ID upgrade tool to v3.5.0 ([aff5cdd](https://github.com/pocket-id/pocket-id/commit/aff5cdd9e3acc68e6a9260de0ac570d894b37a2a) by @stonith404)
- bump engine.io from 6.6.10 to 6.6.13 ([\#1942](https://github.com/pocket-id/pocket-id/pull/1942) by @dependabot\[bot\])
- expect the translated email verification message on the interaction error page ([6f721dc](https://github.com/pocket-id/pocket-id/commit/6f721dc7eb108888f2574e0dbdd74c3125311acd) by @stonith404)
- upgrade the Pocket ID upgrade tool to v3.6.0 ([1674455](https://github.com/pocket-id/pocket-id/commit/16744559f7b840b9fa1c291603b1064182c19673) by @stonith404)
- upgrade the Pocket ID upgrade tool to v3.8.0 ([3e61e17](https://github.com/pocket-id/pocket-id/commit/3e61e17c01d1af6741e2829adbeb99b7380d7bc7) by @stonith404)
- add the user preferences to the example export ([22da0d6](https://github.com/pocket-id/pocket-id/commit/22da0d64cead4029ae6b72a1e654ee50d017af55) by @stonith404)
- start each SMTP sink on a free port so parallel shards don't collide ([7db197f](https://github.com/pocket-id/pocket-id/commit/7db197f1cd9d5897045ae2d8bbfa5356a9dbdf7a) by @stonith404)
- upgrade the Pocket ID upgrade tool to v3.9.0 ([56e84ae](https://github.com/pocket-id/pocket-id/commit/56e84ae4bfbad8723eb2f5ff3a8cf3e0df18b21a) by @stonith404)
- check the sign-up heading instead of the removed passkey hint ([26d408c](https://github.com/pocket-id/pocket-id/commit/26d408c1a91f10b7ceb172a548ad6307951487a4) by @stonith404)
- switch whatwg-url to its new module path ([eceb765](https://github.com/pocket-id/pocket-id/commit/eceb76503aa540de09259cfd596e6ce8293972a6) by @stonith404)
- update dependencies ([7ac5a89](https://github.com/pocket-id/pocket-id/commit/7ac5a89ffc7067e1894051150194211cfb000344) by @stonith404)
- remove the vite peer dependency override ([c75466f](https://github.com/pocket-id/pocket-id/commit/c75466f14f0d80146f77a908d77603ba32146386) by @stonith404)
- reduce the frontend bundle size ([984bead](https://github.com/pocket-id/pocket-id/commit/984bead61f8b596a88bbd07d2d1293e7b4c61858) by @stonith404)
- update major dependencies ([ffc4fda](https://github.com/pocket-id/pocket-id/commit/ffc4fda4882d5dc4c473ff0de2211819b62238fb) by @stonith404)
- cover verifying the email from the account page ([5b21782](https://github.com/pocket-id/pocket-id/commit/5b21782146e013e79cdb4bab4a13f91cc67177cd) by @stonith404)
- upgrade the Pocket ID upgrade tool to v3.10.0 ([28e20f0](https://github.com/pocket-id/pocket-id/commit/28e20f09d0810781db1438c30a31cc22f75f5ecb) by @stonith404)
- ignore the audit log stream cursor when comparing exports ([757f9df](https://github.com/pocket-id/pocket-id/commit/757f9df9515d81e1596017d8f2426f7208b2ae99) by @stonith404)
- mock API errors as problem details ([6b46c18](https://github.com/pocket-id/pocket-id/commit/6b46c18b80878c896e3b8c536e2a8e6410010bab) by @stonith404)
- wait for Postgres to accept TCP connections ([5534279](https://github.com/pocket-id/pocket-id/commit/5534279bc75b020d55428c9c091954d17dd8aab0) by @stonith404)
- upgrade the Pocket ID upgrade tool to v3.11.0 ([f24b296](https://github.com/pocket-id/pocket-id/commit/f24b2961627d3e5a43d9877c2f1e17394656ae17) by @stonith404)
- publish a next Helm chart with every next image ([7c74cb2](https://github.com/pocket-id/pocket-id/commit/7c74cb2cac335016fbfc7e528bb22f6bccc1ff71) by @stonith404)
- derive a separate HS256 key for each kind of internal token ([\#1958](https://github.com/pocket-id/pocket-id/pull/1958) by @ItalyPaleAle)
- upgrade the Pocket ID upgrade tool to v3.12.0 ([6edf0d1](https://github.com/pocket-id/pocket-id/commit/6edf0d1ce9a6b29fd0c926fbf01d5c6e9ad5f984) by @stonith404)
- stop tracking the sign-in again preview page ([97753bf](https://github.com/pocket-id/pocket-id/commit/97753bf1421e7aee7f71d87a1b4f96c8e4cc8116) by @stonith404)
- list groups before admin privileges when adding a user ([d1b61ac](https://github.com/pocket-id/pocket-id/commit/d1b61acdef95d64e48d3daa89950534d9a0d425c) by @stonith404)
- drop the default groups helper text ([c56f539](https://github.com/pocket-id/pocket-id/commit/c56f53979fc5abe20e4c0061f1ebbfbc35cb8f96) by @stonith404)
- wait for audit log entries to settle on the shared Postgres server ([af6d15c](https://github.com/pocket-id/pocket-id/commit/af6d15c3e732330d21c0f43f7e4959202943b397) by @stonith404)
- find the group removal toast by its text in the SCIM spec ([f9db38d](https://github.com/pocket-id/pocket-id/commit/f9db38dcff84777d5928e9a205a4c2a2a1532672) by @stonith404)

</details>

## [2.19.3] - 2026-11-16

> [!NOTE]  
> This is only a patch release. Get ready for Pocket ID v3 with a completely redesigned UI. You can share your feedback about the new UI in [this discussion](https://github.com/pocket-id/pocket-id/discussions/1888).
> 
> If you are using automated updates make sure that you don't use the `latest` image tag, pin it to a major version instead e.g `v2`. This prevents you from potentially updating to a version that has breaking changes.


### Bug Fixes

- require a JSON body to approve a device authorization ([d6a0563](https://github.com/pocket-id/pocket-id/commit/d6a056355a3238b0d0c624d4788e8118dafed7f6) by @stonith404)

### Other

- update vulnerable dependencies ([3a82995](https://github.com/pocket-id/pocket-id/commit/3a829955067567e6dbb30befa56f3070c977a0f7) by @stonith404)

**Full Changelog**: https://github.com/pocket-id/pocket-id/compare/v2.19.2...v2.19.3

## [2.19.2] - 2026-11-03

> [!NOTE]  
> This is only a patch release. Get ready for Pocket ID v3 with a completely redesigned UI. You can share your feedback about the new UI in [this discussion](https://github.com/pocket-id/pocket-id/discussions/1888).
> 
> If you are using automated updates make sure that you don't use the `latest` image tag, pin it to a major version instead e.g `v2`. This prevents you from potentially updating to a version that has breaking changes.

### Other

- remove question issue template ([b023bc3](https://github.com/pocket-id/pocket-id/commit/b023bc3d57adbe1f0bf087c3171d7ced58db9991) by @stonith404)
- bump react-email ([5953b14](https://github.com/pocket-id/pocket-id/commit/5953b14b24a24064317ded4c9c799075b2c0e776) by @stonith404)
- Bump the "all-dependencies" group with 4 updates across multiple ecosystems ([\#1872](https://github.com/pocket-id/pocket-id/pull/1872) by @dependabot\[bot\])
- update vulnerable dependencies ([32c4d7f](https://github.com/pocket-id/pocket-id/commit/32c4d7f7a4853b503752d00163074aa4440ae297) by @stonith404)
- add OSS Scanner Dockerfile and threat model ([166d84f](https://github.com/pocket-id/pocket-id/commit/166d84f8182957e04b2823debdb0190c61e37938) by @stonith404)
- update francis to 0.2.0 ([\#1879](https://github.com/pocket-id/pocket-id/pull/1879) by @ItalyPaleAle)
- Bump the "all-dependencies" group with 3 updates across multiple ecosystems ([\#1887](https://github.com/pocket-id/pocket-id/pull/1887) by @dependabot\[bot\])
- release v2 patches from the v2 branch ([38f5bfb](https://github.com/pocket-id/pocket-id/commit/38f5bfb9c03712b2b8e38e5be4ee518f733c0b8a) by @stonith404)
- update francis to 0.2.1 ([755e9e8](https://github.com/pocket-id/pocket-id/commit/755e9e84a4355517179fb0282e00ebf8117633ce) by @stonith404)

**Full Changelog**: https://github.com/pocket-id/pocket-id/compare/v2.19.1...v2.19.2

## [2.19.1] - 2026-10-22


### Bug Fixes

- bump go to v1.27.3, alpine to 3.24.3 and distroless to debian13 ([ec14aa2](https://github.com/pocket-id/pocket-id/commit/ec14aa22af23324f1820adec1e70fb67c5554156) by @kmendell)

### Other

- Bump vite-plus from 1.1.0 to 1.3.0 ([274977c](https://github.com/pocket-id/pocket-id/commit/274977cf733039f280459de46d2de2e596696d2b) by @kmendell)

**Full Changelog**: https://github.com/pocket-id/pocket-id/compare/v2.19.0...v2.19.1

## [2.18.0] - 2026-10-05

 <img src="https://github.com/stonith404/umpteenth/raw/main/branding/lockup/lockup-on-dark.svg" alt="Umpteenth" width="200">

If you are interested, checkout [Umpteenth](https://github.com/stonith404/umpteenth), a side project I just open-sourced. With Pocket ID for example we are using it to enrich the translation context in Crowdin automatically and very token efficiently.


--- 
### Features

- display passkey setup page for users coming from the login page ([4d2a5e4](https://github.com/pocket-id/pocket-id/commit/4d2a5e423e0038728344c4fef860b88591e1777b) by @stonith404)
- add ability to search and select icons from selfh.st ([\#1807](https://github.com/pocket-id/pocket-id/pull/1807) by @stonith404)
- pin table row actions and add them to details pages ([3e201b5](https://github.com/pocket-id/pocket-id/commit/3e201b5bb254b8acaa7ae8bfafe6584723d685f5) by @stonith404)

### Other

- Bump the "all-dependencies" group with 4 updates across multiple ecosystems ([\#1805](https://github.com/pocket-id/pocket-id/pull/1805) by @dependabot\[bot\])
- add project_id to crowdin.yml ([5560060](https://github.com/pocket-id/pocket-id/commit/556006074cc8e05a753c593669a31aa353a24793) by @stonith404)
- upgrade to SvelteKit 3 ([10efd16](https://github.com/pocket-id/pocket-id/commit/10efd1647c9cc3e83b247d4879587d9d74d80b16) by @stonith404)
- fix vulnerable dependency versions ([c968123](https://github.com/pocket-id/pocket-id/commit/c9681234dd95c1f3e91c83b9ed01f09b44910df1) by @stonith404)
- add vite-plus as node toolchain ([\#1806](https://github.com/pocket-id/pocket-id/pull/1806) by @kmendell)

**Full Changelog**: https://github.com/pocket-id/pocket-id/compare/v2.17.0...v2.18.0

## [2.17.0] - 2026-10-02

## Discussion
We just opened a [discussion](https://github.com/pocket-id/pocket-id/discussions/1802) about the current state of UI and UX of Pocket ID. We would love to get your feedback on it ❤️

## Changelog
### Features

- add FRANCIS_HOST to connect to a standalone Francis runtime ([\#1768](https://github.com/pocket-id/pocket-id/pull/1768) by @ItalyPaleAle)
- add OIDC back-channel logout ([\#1734](https://github.com/pocket-id/pocket-id/pull/1734) by @alecrubin)
- restore old behavior of automatically creating client secret ([d259a15](https://github.com/pocket-id/pocket-id/commit/d259a151318bc4a126d3433386afab591f65f778) by @stonith404)
- redesign OIDC client details page ([e588e3f](https://github.com/pocket-id/pocket-id/commit/e588e3fc5dcbdd666b15e4017bae40602148cd65) by @stonith404)
- add support Cloudflare location headers ([1a91eaa](https://github.com/pocket-id/pocket-id/commit/1a91eaa98c9f6839770c54a93f5f5d0eafb1f290) by @stonith404)
- update authorization animation slightly ([1f67bb7](https://github.com/pocket-id/pocket-id/commit/1f67bb749313d482ff902eabf8b997e1167c97c8) by @stonith404)
- make page transitions smoother and faster ([9c926bd](https://github.com/pocket-id/pocket-id/commit/9c926bd66f96b7667f9c3f78fe8d036504bfa99a) by @stonith404)

### Bug Fixes

- typo in fallback error message in interaction error page ([\#1776](https://github.com/pocket-id/pocket-id/pull/1776) by @samuelQUANSAH)
- handle localStorage not enabled gracefully ([\#1786](https://github.com/pocket-id/pocket-id/pull/1786) by @ItalyPaleAle)
- add 1min grace period to refresh token invalidation ([b2d4fae](https://github.com/pocket-id/pocket-id/commit/b2d4faebf703756f0afdc26cf910b58f9c2557fe) by @stonith404)
- use URI validation message for API resources ([0235984](https://github.com/pocket-id/pocket-id/commit/02359840f21b7c4ee0293fd2125b5bff1a117560) by @stonith404)

### Documentation

- add missing swaggertype ([77a597d](https://github.com/pocket-id/pocket-id/commit/77a597dc4c45da23f783785642f1ad5b56865841) by @stonith404)

### Other

- use Pocket ID as identity for automated commits ([5086ece](https://github.com/pocket-id/pocket-id/commit/5086ece8db13c89f8dba838aa16e7e83c00af8e1) by @stonith404)
- update AAGUIDs ([\#1771](https://github.com/pocket-id/pocket-id/pull/1771) by @pocket-id-bot\[bot\])
- pin all GH Actions to a specific SHA ([\#1772](https://github.com/pocket-id/pocket-id/pull/1772) by @ItalyPaleAle)
- Bump the "all-dependencies" group with 1 update across multiple ecosystems ([\#1780](https://github.com/pocket-id/pocket-id/pull/1780) by @dependabot\[bot\])
- update AAGUIDs ([\#1788](https://github.com/pocket-id/pocket-id/pull/1788) by @pocket-id-bot\[bot\])
- upgrade Francis to 0.1.0 ([\#1787](https://github.com/pocket-id/pocket-id/pull/1787) by @ItalyPaleAle)
- add Vercel OSS Program badge ([fd478ff](https://github.com/pocket-id/pocket-id/commit/fd478ffa81d41e79ead46dfb8a23a4780f52f5c7) by @kmendell)
- bring `database.json` up-to-date ([642ccc8](https://github.com/pocket-id/pocket-id/commit/642ccc80d399af1100bbcf334f29f893a3270f87) by @stonith404)

**Full Changelog**: https://github.com/pocket-id/pocket-id/compare/v2.16.0...v2.17.0

## [2.16.0] - 2026-09-21


### Features

- update the design of the email templates ([3249b0d](https://github.com/pocket-id/pocket-id/commit/3249b0dc8c00220b74e1008f94812cc02f6313c1) by @stonith404)

### Bug Fixes

- loading indicator not visible ([4ba2899](https://github.com/pocket-id/pocket-id/commit/4ba28992ff496caa20b6abe6f614eeb1fa777469) by @stonith404)
- login with Yubikey not working in some Safari browsers ([4858db3](https://github.com/pocket-id/pocket-id/commit/4858db3bb4cf6619cad8682da61f0e793f24874c) by @stonith404)

### Other

- upgrade git cliff version ([98f9e39](https://github.com/pocket-id/pocket-id/commit/98f9e39785ae913d65ab3ad3523feaf907d3686e) by @stonith404)
- update francis to rc7 ([\#1769](https://github.com/pocket-id/pocket-id/pull/1769) by @ItalyPaleAle)
- include frontend dependencies in SBOM ([5a1c6f0](https://github.com/pocket-id/pocket-id/commit/5a1c6f0547f779175107d31ea13d4f24000a1a65) by @stonith404)
- include SBOMs for binaries ([8fe53ed](https://github.com/pocket-id/pocket-id/commit/8fe53ed42c522717c8c69612cc700e195b8ab2ea) by @stonith404)
- replace local release script with action ([ba246e6](https://github.com/pocket-id/pocket-id/commit/ba246e61465378bc11571fcc77ca01c936fda174) by @stonith404)

**Full Changelog**: https://github.com/pocket-id/pocket-id/compare/v2.15.0...v2.16.0

## [2.15.0] - 2026-09-20

### Features

- show admin UI warning for SQLite on networked filesystem ([#1713](https://github.com/pocket-id/pocket-id/pull/1713) by @ItalyPaleAle)
- list allowed groups when hovering over allowed group count ([#1671](https://github.com/pocket-id/pocket-id/pull/1671) by @kmendell)
- add explicit public keys for federated client credentials ([#1702](https://github.com/pocket-id/pocket-id/pull/1702) by @ItalyPaleAle)
- use HS256 for Pocket ID's own session tokens + fixes ([#1733](https://github.com/pocket-id/pocket-id/pull/1733) by @ItalyPaleAle)
- replace individual save buttons with single "unsaved changes bar" ([#1757](https://github.com/pocket-id/pocket-id/pull/1757) by @stonith404)
- include passkey icons based on AAGUID ([#1756](https://github.com/pocket-id/pocket-id/pull/1756) by @michaelbeaumont)

### Bug Fixes

- Update de.json Translation ([#1705](https://github.com/pocket-id/pocket-id/pull/1705) by @tw-)
- show long login code button regardless where the user is coming from ([059d45d](https://github.com/pocket-id/pocket-id/commit/059d45d50ed9e6b1229295ab9ccb9d566d3910fe) by @stonith404)
- make sorting of strings case insensitive ([3657012](https://github.com/pocket-id/pocket-id/commit/3657012f93e442327bdf11a36bd31acc26410803) by @stonith404)
- trim values loaded from _FILE env vars in AppConfig ([#1741](https://github.com/pocket-id/pocket-id/pull/1741) by @ItalyPaleAle)
- serve bundled logo if no custom logo is set ([#1748](https://github.com/pocket-id/pocket-id/pull/1748) by @ItalyPaleAle)
- add missing `await` to catch redirect invalid URL errors ([fd99a6b](https://github.com/pocket-id/pocket-id/commit/fd99a6b74207d1291bfd975c33d632d2f5ed9fd0) by @stonith404)
- limit JPG and PNG pixels to prevent decompression bomb ([5cbacd8](https://github.com/pocket-id/pocket-id/commit/5cbacd81e67f8bb7340f01d0416524f4d48adb78) by @stonith404)
- show more user friendly error page for authorize interaction failures ([81cb290](https://github.com/pocket-id/pocket-id/commit/81cb290bed57b7fc84b9102262ff3192ce9fae3e) by @stonith404)
- don't auto submit OAuth device codes ([43c0b79](https://github.com/pocket-id/pocket-id/commit/43c0b797fd7f3914b759a173a4518bed399e8de7) by @stonith404)
- prevent PAR requirement bypass via conflicting request parameters ([2084dff](https://github.com/pocket-id/pocket-id/commit/2084dffd8d4a569d86f058376a1caa72a8755571) by @stonith404)
- German translations for client secrets ([#1759](https://github.com/pocket-id/pocket-id/pull/1759) by @darioackermann)
- preserve AAGUID icon hashes on Windows ([b816360](https://github.com/pocket-id/pocket-id/commit/b8163605acbdcf08772dc77582fcb48be1158906) by @stonith404)
- default profile picture empty if username contains only one char ([4edfaf6](https://github.com/pocket-id/pocket-id/commit/4edfaf622a8f7c05b19f3fb4cc07cbe6984c7df9) by @stonith404)

### Documentation

- update AI Usage Policy ([d9e9df9](https://github.com/pocket-id/pocket-id/commit/d9e9df9960714f588ec65201afdde1cef26b0b9a) by @stonith404)
- update PR template ([cad8b68](https://github.com/pocket-id/pocket-id/commit/cad8b68abc3eecd56a22a84aa897fe54c8deae66) by @stonith404)



### Other

- Bump the "all-dependencies" group with 2 updates across multiple ecosystems ([#1711](https://github.com/pocket-id/pocket-id/pull/1711) by @dependabot[bot])
- add Hungarian language files ([dd2fc67](https://github.com/pocket-id/pocket-id/commit/dd2fc67c87c098632e7b915b6079b202df5d6f55) by @stonith404)
- Bump the "all-dependencies" group with 3 updates across multiple ecosystems ([#1725](https://github.com/pocket-id/pocket-id/pull/1725) by @dependabot[bot])
- update Go to `v1.27.0` ([f235104](https://github.com/pocket-id/pocket-id/commit/f235104aed02ea5aa2ff3e05c03fc151b34e0191) by @stonith404)
- update golangci-lint version ([6ff9a5b](https://github.com/pocket-id/pocket-id/commit/6ff9a5ba7eb995a8db166ebfb119799325085a8e) by @stonith404)
- update Francis to rc.2 ([#1728](https://github.com/pocket-id/pocket-id/pull/1728) by @ItalyPaleAle)
- upgrade jwx to v4 ([#1730](https://github.com/pocket-id/pocket-id/pull/1730) by @ItalyPaleAle)
- Bump google.golang.org/grpc from 1.83.0 to 1.83.1 in /backend ([#1736](https://github.com/pocket-id/pocket-id/pull/1736) by @dependabot[bot])
- update Francis to rc.5 ([#1738](https://github.com/pocket-id/pocket-id/pull/1738) by @ItalyPaleAle)
- Bump the "all-dependencies" group with 3 updates across multiple ecosystems ([#1739](https://github.com/pocket-id/pocket-id/pull/1739) by @dependabot[bot])
- update Francis to rc.6 ([#1745](https://github.com/pocket-id/pocket-id/pull/1745) by @ItalyPaleAle)
- Bump adm-zip from 0.6.0 to 0.6.1 ([#1747](https://github.com/pocket-id/pocket-id/pull/1747) by @dependabot[bot])
- update AAGUIDs ([#1751](https://github.com/pocket-id/pocket-id/pull/1751) by @github-actions[bot])
- Bump the "all-dependencies" group with 2 updates across multiple ecosystems ([#1742](https://github.com/pocket-id/pocket-id/pull/1742) by @dependabot[bot])
- update vulnerable packages ([1ee34fd](https://github.com/pocket-id/pocket-id/commit/1ee34fddea9bfe1f08709387ec3186a792707c29) by @stonith404)
- upgrade alpine packages on image build ([d2c2cda](https://github.com/pocket-id/pocket-id/commit/d2c2cdaa5d7f87541dcee69d7f6c57ad22a8bf09) by @stonith404)
- Bump the "all-dependencies" group with 2 updates across multiple ecosystems ([#1760](https://github.com/pocket-id/pocket-id/pull/1760) by @dependabot[bot])
- fix type checks ([c22003f](https://github.com/pocket-id/pocket-id/commit/c22003f6deff96482192d055a5e1c96e5991fcad) by @stonith404)
- Bump go.opentelemetry.io/otel/exporters/zipkin from 1.44.0 to 1.45.0 in /backend ([#1765](https://github.com/pocket-id/pocket-id/pull/1765) by @dependabot[bot])
- update backend dependencies ([6060c6e](https://github.com/pocket-id/pocket-id/commit/6060c6e12e62bfe2474f78caace77a205f73d498) by @stonith404)

**Full Changelog**: https://github.com/pocket-id/pocket-id/compare/v2.14.0...v2.15.0

## [2.14.0] - 2026-08-30

> [!TIP]
> Check out our first [YouTube video](https://youtu.be/JjoXz2u5r3Y) about how to protect your MCP servers with Pocket ID.

### Features

- add animated logo as default logo ([0c9a03e](https://github.com/pocket-id/pocket-id/commit/0c9a03e5193b52ff752134f7df39a24fae19dae2) by @stonith404)
- hide apps without launch url on My Apps page ([3ca9a55](https://github.com/pocket-id/pocket-id/commit/3ca9a55c7135d785bc6089fa33dc6d8287fd3f59) by @stonith404)
- support multiple client secrets per OIDC client ([#1679](https://github.com/pocket-id/pocket-id/pull/1679) by @ItalyPaleAle)
- serve RFC 8414 authorization server metadata ([#1685](https://github.com/pocket-id/pocket-id/pull/1685) by @jfroy)
- allow admins to auto grant APIs to CIMD clients ([#1692](https://github.com/pocket-id/pocket-id/pull/1692) by @stonith404)
- improve tooltip design ([6a441b1](https://github.com/pocket-id/pocket-id/commit/6a441b1f9b139b41f33e70e06f4eb2ae7303cb28) by @stonith404)
- reduce one time access code length for better UX ([a487c78](https://github.com/pocket-id/pocket-id/commit/a487c7855056b126b7b109f30ba7452c4539b04e) by @stonith404)

### Bug Fixes

- improve validation of app config variables ([9e637d5](https://github.com/pocket-id/pocket-id/commit/9e637d5aec178adb757cfdc961236f92731c16f3) by @stonith404)
- wrong loading indicator shown on device page ([2f43ce4](https://github.com/pocket-id/pocket-id/commit/2f43ce41fe2d19365585453aa1d6d1528c73bee6) by @stonith404)
- ignore unsupported grant types in client ID metadata documents ([#1682](https://github.com/pocket-id/pocket-id/pull/1682) by @ItalyPaleAle)
- don't show "show hidden apps" if none available ([03498e2](https://github.com/pocket-id/pocket-id/commit/03498e2f511eb91e1fea442be781b252828520c7) by @stonith404)
- ignore trailing slash in resources ([9421d43](https://github.com/pocket-id/pocket-id/commit/9421d43f8ecab0f3d245d79196cb2f33818c8054) by @stonith404)
- update de.json Translation ([#1699](https://github.com/pocket-id/pocket-id/pull/1699) by @tw-)
- remove unnecessary information from oidc client details ([900346a](https://github.com/pocket-id/pocket-id/commit/900346a1c38b1d7b6d9897b7aa3cb9182f7dafed) by @stonith404)

### Documentation

- change logo image in README.md ([76f6b24](https://github.com/pocket-id/pocket-id/commit/76f6b249f26fb8d8b3215f519c6d39a311415606) by @stonith404)
- add error responses to openapi spec ([#1684](https://github.com/pocket-id/pocket-id/pull/1684) by @aclerici38)

### Other

- Bump the "all-dependencies" group with 3 updates across multiple ecosystems ([#1668](https://github.com/pocket-id/pocket-id/pull/1668) by @dependabot[bot])
- update francis to beta 21 ([#1669](https://github.com/pocket-id/pocket-id/pull/1669) by @ItalyPaleAle)
- migrate LDAP sync to an actor ([#1651](https://github.com/pocket-id/pocket-id/pull/1651) by @ItalyPaleAle)
- bump pnpm to v11.20.0 ([#1670](https://github.com/pocket-id/pocket-id/pull/1670) by @kmendell)
- remove unnecessary curl dependency from Dockerfile ([987d1a8](https://github.com/pocket-id/pocket-id/commit/987d1a8b599eadaad32a4c68c9bcf25f12eeab2f) by @stonith404)
- update Francis to beta 22 ([#1676](https://github.com/pocket-id/pocket-id/pull/1676) by @ItalyPaleAle)
- update AAGUIDs ([#1678](https://github.com/pocket-id/pocket-id/pull/1678) by @github-actions[bot])
- move `iss` param handling to Fosite ([1bb21c5](https://github.com/pocket-id/pocket-id/commit/1bb21c5d73d6942a9c6959f8be4e7fbe93e2eb29) by @stonith404)
- fix flaky update application image e2e test ([#1690](https://github.com/pocket-id/pocket-id/pull/1690) by @ItalyPaleAle)
- move API key cleanup job to actor ([#1687](https://github.com/pocket-id/pocket-id/pull/1687) by @ItalyPaleAle)
- Bump the "all-dependencies" group with 4 updates across multiple ecosystems ([#1693](https://github.com/pocket-id/pocket-id/pull/1693) by @dependabot[bot])
- use fix version for `github.com/italypaleale/go-kit` ([07580d9](https://github.com/pocket-id/pocket-id/commit/07580d9f9fc2ac457da7a7ba3d325068afffc6f2) by @stonith404)
- update AAGUIDs ([#1696](https://github.com/pocket-id/pocket-id/pull/1696) by @github-actions[bot])
- move remaining database cleanup jobs to actors ([#1698](https://github.com/pocket-id/pocket-id/pull/1698) by @ItalyPaleAle)
- migrate SCIM sync to actor + add tests ([#1680](https://github.com/pocket-id/pocket-id/pull/1680) by @ItalyPaleAle)

**Full Changelog**: https://github.com/pocket-id/pocket-id/compare/v2.13.0...v2.14.0

## [2.14.0] - 2026-08-30

> [!TIP]
> Check out our first [YouTube video](https://youtu.be/JjoXz2u5r3Y) about how to protect your MCP servers with Pocket ID.

### Features

- add animated logo as default logo ([0c9a03e](https://github.com/pocket-id/pocket-id/commit/0c9a03e5193b52ff752134f7df39a24fae19dae2) by @stonith404)
- hide apps without launch url on My Apps page ([3ca9a55](https://github.com/pocket-id/pocket-id/commit/3ca9a55c7135d785bc6089fa33dc6d8287fd3f59) by @stonith404)
- support multiple client secrets per OIDC client ([#1679](https://github.com/pocket-id/pocket-id/pull/1679) by @ItalyPaleAle)
- serve RFC 8414 authorization server metadata ([#1685](https://github.com/pocket-id/pocket-id/pull/1685) by @jfroy)
- allow admins to auto grant APIs to CIMD clients ([#1692](https://github.com/pocket-id/pocket-id/pull/1692) by @stonith404)
- improve tooltip design ([6a441b1](https://github.com/pocket-id/pocket-id/commit/6a441b1f9b139b41f33e70e06f4eb2ae7303cb28) by @stonith404)
- reduce one time access code length for better UX ([a487c78](https://github.com/pocket-id/pocket-id/commit/a487c7855056b126b7b109f30ba7452c4539b04e) by @stonith404)

### Bug Fixes

- improve validation of app config variables ([9e637d5](https://github.com/pocket-id/pocket-id/commit/9e637d5aec178adb757cfdc961236f92731c16f3) by @stonith404)
- wrong loading indicator shown on device page ([2f43ce4](https://github.com/pocket-id/pocket-id/commit/2f43ce41fe2d19365585453aa1d6d1528c73bee6) by @stonith404)
- ignore unsupported grant types in client ID metadata documents ([#1682](https://github.com/pocket-id/pocket-id/pull/1682) by @ItalyPaleAle)
- don't show "show hidden apps" if none available ([03498e2](https://github.com/pocket-id/pocket-id/commit/03498e2f511eb91e1fea442be781b252828520c7) by @stonith404)
- ignore trailing slash in resources ([9421d43](https://github.com/pocket-id/pocket-id/commit/9421d43f8ecab0f3d245d79196cb2f33818c8054) by @stonith404)
- update de.json Translation ([#1699](https://github.com/pocket-id/pocket-id/pull/1699) by @tw-)
- remove unnecessary information from oidc client details ([900346a](https://github.com/pocket-id/pocket-id/commit/900346a1c38b1d7b6d9897b7aa3cb9182f7dafed) by @stonith404)

### Documentation

- change logo image in README.md ([76f6b24](https://github.com/pocket-id/pocket-id/commit/76f6b249f26fb8d8b3215f519c6d39a311415606) by @stonith404)
- add error responses to openapi spec ([#1684](https://github.com/pocket-id/pocket-id/pull/1684) by @aclerici38)

### Other

- Bump the "all-dependencies" group with 3 updates across multiple ecosystems ([#1668](https://github.com/pocket-id/pocket-id/pull/1668) by @dependabot[bot])
- update francis to beta 21 ([#1669](https://github.com/pocket-id/pocket-id/pull/1669) by @ItalyPaleAle)
- migrate LDAP sync to an actor ([#1651](https://github.com/pocket-id/pocket-id/pull/1651) by @ItalyPaleAle)
- bump pnpm to v11.20.0 ([#1670](https://github.com/pocket-id/pocket-id/pull/1670) by @kmendell)
- remove unnecessary curl dependency from Dockerfile ([987d1a8](https://github.com/pocket-id/pocket-id/commit/987d1a8b599eadaad32a4c68c9bcf25f12eeab2f) by @stonith404)
- update Francis to beta 22 ([#1676](https://github.com/pocket-id/pocket-id/pull/1676) by @ItalyPaleAle)
- update AAGUIDs ([#1678](https://github.com/pocket-id/pocket-id/pull/1678) by @github-actions[bot])
- move `iss` param handling to Fosite ([1bb21c5](https://github.com/pocket-id/pocket-id/commit/1bb21c5d73d6942a9c6959f8be4e7fbe93e2eb29) by @stonith404)
- fix flaky update application image e2e test ([#1690](https://github.com/pocket-id/pocket-id/pull/1690) by @ItalyPaleAle)
- move API key cleanup job to actor ([#1687](https://github.com/pocket-id/pocket-id/pull/1687) by @ItalyPaleAle)
- Bump the "all-dependencies" group with 4 updates across multiple ecosystems ([#1693](https://github.com/pocket-id/pocket-id/pull/1693) by @dependabot[bot])
- use fix version for `github.com/italypaleale/go-kit` ([07580d9](https://github.com/pocket-id/pocket-id/commit/07580d9f9fc2ac457da7a7ba3d325068afffc6f2) by @stonith404)
- update AAGUIDs ([#1696](https://github.com/pocket-id/pocket-id/pull/1696) by @github-actions[bot])
- move remaining database cleanup jobs to actors ([#1698](https://github.com/pocket-id/pocket-id/pull/1698) by @ItalyPaleAle)
- migrate SCIM sync to actor + add tests ([#1680](https://github.com/pocket-id/pocket-id/pull/1680) by @ItalyPaleAle)

**Full Changelog**: https://github.com/pocket-id/pocket-id/compare/v2.13.0...v2.14.0

## [2.9.0] - 2026-06-29


### Bug Fixes

- issues with loading new font ([#1496](https://github.com/pocket-id/pocket-id/pull/1496) by @MelvinSnijders)
- PAR parameters not respected by authorize page ([3d9d4de](https://github.com/pocket-id/pocket-id/commit/3d9d4de61940747c64f4a5a4ba24010be2a2fbb6) by @stonith404)
- add responsive css for api/user/group/client page add buttons ([#1508](https://github.com/pocket-id/pocket-id/pull/1508) by @James18232)
- load Gloock font from static path instead of inline ([89b4abb](https://github.com/pocket-id/pocket-id/commit/89b4abb8b5cc71b62f458f966f2778259b167838) by @stonith404)
- update terminology from public key code exchange to proof key co… ([#1515](https://github.com/pocket-id/pocket-id/pull/1515) by @maxwassiljew)
- callback URL validation not validated if prompt=none ([8a75774](https://github.com/pocket-id/pocket-id/commit/8a7577497131229badb35cb4b3a4227b1300afff) by @stonith404)
- passkey card not rounded ([84678c3](https://github.com/pocket-id/pocket-id/commit/84678c3a7bfa1f601261943f03aa935626fe54a2) by @stonith404)

### Documentation

- add AI Usage Policy to CONTRIBUTING.md ([fea933b](https://github.com/pocket-id/pocket-id/commit/fea933b62d6a2899bf1e46fc75dab8b6bca81a0f) by @stonith404)
- add PR template ([bf9f76b](https://github.com/pocket-id/pocket-id/commit/bf9f76bbd5b8d49dabda74f1c3de5120ea5db698) by @stonith404)
- add "needs more upvotes" label as default ([fc42f62](https://github.com/pocket-id/pocket-id/commit/fc42f6211d410ea8db75018292df8f311078a7fe) by @stonith404)
- fix link to watchtower repo ([#1500](https://github.com/pocket-id/pocket-id/pull/1500) by @wollew)

### Features

- add support for Pushed Authorization Requests (RFC9126) ([#1404](https://github.com/pocket-id/pocket-id/pull/1404) by @Zenithar)

### Other

- fix linter issues ([4f97cd4](https://github.com/pocket-id/pocket-id/commit/4f97cd4188b6028e955c8dc62e122ec409b32db3) by @stonith404)
- update AAGUIDs ([#1511](https://github.com/pocket-id/pocket-id/pull/1511) by @github-actions[bot])
- run svelte check and unit tests in breaking branches ([83b45f6](https://github.com/pocket-id/pocket-id/commit/83b45f682dc89b2019b1812157157f431dfd3ad7) by @stonith404)
- run formatter ([2726ddd](https://github.com/pocket-id/pocket-id/commit/2726ddd0c23ab6ae22f307bf8d377fdfd73e1c14) by @stonith404)
- bump vite from 8.0.13 to 8.0.16 ([#1521](https://github.com/pocket-id/pocket-id/pull/1521) by @dependabot[bot])
- npm dependabot not run from root ([c0d96a0](https://github.com/pocket-id/pocket-id/commit/c0d96a0b1349d7dd0dec65c78dcdc2e043713ff8) by @stonith404)
- fix wrong assertion ([effd2a1](https://github.com/pocket-id/pocket-id/commit/effd2a146f9b85d8bf1df203b4970aafc7ae24f8) by @stonith404)
- Bump the "all-dependencies" group with 4 updates across multiple ecosystems ([#1523](https://github.com/pocket-id/pocket-id/pull/1523) by @dependabot[bot])

**Full Changelog**: https://github.com/pocket-id/pocket-id/compare/v2.8.0...v2.9.0

