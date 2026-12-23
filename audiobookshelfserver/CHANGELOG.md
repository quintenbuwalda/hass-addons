## [3.0.1] - 2026-12-23

### Fixed

- Server startup crash writing router base path #5876 by @mikiher in #5877

### Updated

- Add library access check to batch scan and batch quick match to match the other batch endpoints
- Client version bump [v1.1.0](https://github.com/audiobookshelf/audiobookshelf-client-react/releases/tag/v1.1.0)


**Full Changelog**: https://github.com/advplyr/audiobookshelf/compare/v3.0.0...v3.0.1

## [3.0.0] - 2026-12-21

#### Breaking change: Legacy auth tokens are removed. See https://github.com/advplyr/audiobookshelf/discussions/4460 for details.

### Added

- New web client (See [audiobookshelf-client-react](https://github.com/audiobookshelf/audiobookshelf-client-react) repo)
  - New unified e-reader
  - Redesigned mini player and new fullscreen player
  - New light and black themes
  - More mobile-friendly
  - Better accessibility, including keyboard navigation and aria labels
  - Playlist and collection pages support grid and list view
  - Podcast latest page is infinite scroll
  - New library item edit modal (details, cover, chapters, match)
  - Podcast home page supports selecting episodes and running bulk actions

### Updated

- The server requires the React client to start (See the [readme](https://github.com/advplyr/audiobookshelf/blob/master/readme.md#run-from-source) to build your own)
- The user legacy API token has been removed. Use API keys instead
- `ROUTER_BASE_PATH` sets the base path for the server and the web client. The default is `/audiobookshelf`, the same as v2. Set `ROUTER_BASE_PATH=` to use no base path
- Links to Vue client pages, including bookmarks and the website links of existing RSS feeds, redirect to the matching pages

### Fixed

- Socket events sent only to users who can access them by @mikiher in #5848
- Server crash on logout when the cookie is invalid
- Library item cover endpoint serving a file that is not a supported image type
- Ebook cover extractor using a file whose extension is not a supported image type
- Local session sync not checking that the user can access the item's library
- Non-root users able to delete root API keys

### Internal

- Remove the Vue client by @mikiher in #5858 #5871
- Workflow to build, test, and publish Debian packages by @mikiher in #5781

**Full Changelog**: https://github.com/advplyr/audiobookshelf/compare/v2.39.0...v3.0.0

## [2.39.0] - 2026-12-13

#### Important: New authentication system was added in [v2.26.0](https://github.com/advplyr/audiobookshelf/releases/tag/v2.26.0). See https://github.com/advplyr/audiobookshelf/discussions/4460 for details.

### Added

- API: Podcast episode batch get, update, delete, and download endpoints by @mikiher in #5799

### Fixed

- Server crash during quick match when a series or book link already exists #4775 #5215 by @mikiher in #5710
- Server crash when adding a book that is already in the collection, including batch add by @mikiher in #5716
- Upload reporting success when a file was not written, and silently replacing an existing file #5745 by @mikiher in #5772
- API cache storing a response that was invalidated while the request was still running #5787 by @mikiher in #5788
- Collections list returning books the user cannot access
- Server crash on share endpoints when the start time or current time is invalid
- Cover search socket event crashing on an invalid payload
- Non-admin users able to sync another user's playback session
- Playlist endpoints accepting an item from another library, or a podcast episode from a different podcast
- Series endpoints accessible without access to the series library
- Get series endpoint returning a series when the user cannot access any of its books
- Non-root admin able to unlink the root user from OpenID
- E-reader device updates allowed without the create e-reader permission
- Author image and library item cover endpoints accepting an id that is not a UUID
- RSS feed endpoints accepting a slug that contains a null byte

### Updated

- Failed logins use one server-wide limit, and failed password changes are limited per user. Refresh and OpenID routes are no longer rate-limited by @mikiher in #5705
- Uploads can add files to an existing item folder, and overwrite existing files only when requested #5745 by @mikiher in #5772
- Path exists check uses the same rules as upload by @mikiher in #5772
- Author descriptions are sanitized before they are stored or returned by @mikiher in #5748
- HTML sanitizer strips encoded tags
- API: Media progress updates only apply progress fields
- Faster expanded podcast loading for batch, playlist, in-progress, and library download requests by @mikiher in #5799
- More strings translated
  - German by cebo29

### Internal

- Pin Node.js 24 in `.nvmrc`, `package.json` engines, and GitHub workflows
- Add SECURITY.md

**Full Changelog**: https://github.com/advplyr/audiobookshelf/compare/v2.38.0...v2.39.0

## [2.38.0] - 2026-11-18

#### Testers needed: Help us test Audiobookshelf version 3 using the [v3](https://github.com/advplyr/audiobookshelf/pkgs/container/audiobookshelf/1579171039?tag=v3) docker image tag. [See new client repo](https://github.com/audiobookshelf/audiobookshelf-client-react)

#### Important: New authentication system was added in [v2.26.0](https://github.com/advplyr/audiobookshelf/releases/tag/v2.26.0). See https://github.com/advplyr/audiobookshelf/discussions/4460 for details.

### Fixed

- Server crash when scanning a book that lists the same author more than once #5319 by @mikiher in #5691
- Server crash during a library scan when a series or book link already exists by @mikiher in #5714
- Server crash when saving a book if a series or author link already exists (e.g. series names containing emoji) #5692 by @mikiher in #5715
- Server crash on logout when OpenID is not configured
- iTunes match splitting credentials out of an author name into a separate author #2661 #1022 by @mikiher in #5694
- Unauthenticated multipart uploads leaving temp files on disk by @mikiher in #5686
- Non-admin users able to access another user's playback session
- Media progress endpoints not checking library item access
- Library list including every library when access to all libraries is off and the allow list is empty
- Empty tag allow list treated as access to every book, podcast, and series
- Collection socket events sent to every connected user
- `rss_feed_open` and `rss_feed_closed` socket events not checking library access
- `notifications_updated` socket event sent to all users
- Local login throwing when username or password is not a string

### Updated

- Removing a book from a collection requires update permission instead of delete permission
- Podcast episode description and subtitle from audio file tags are sanitized
- Library scan error log includes the item title and folder by @mikiher in #5691
- More strings translated
  - Basque by Aoxiang
  - Czech by petr-prikryl
  - Danish by Kasper B, Mario
  - Estonian by @husjon
  - German by cebo29
  - Hindi by Qazi Hanzala Qadri
  - Hungarian by ugyes
  - Italian by Nicholas Martini
  - Japanese by koichiro hatsuse
  - Latvian by Ēriks Remess
  - Norwegian Bokmål by @husjon
  - Persian by Abbas
  - Polish by @TheMatrixan; Artur
  - Slovak by @misko903; misko903
  - Swedish by @husjon
  - Vietnamese by @husjon

### Internal

- Github workflow for building Docker images with the v3 tag


**Full Changelog**: https://github.com/advplyr/audiobookshelf/compare/v2.37.2...v2.38.0

## [2.37.2] - 2026-10-24

#### Important: New authentication system was added in [v2.26.0](https://github.com/advplyr/audiobookshelf/releases/tag/v2.26.0). See https://github.com/advplyr/audiobookshelf/discussions/4460 for details.

### Fixed

- File copy and move fails with EPERM on some systems (e.g. TrueNAS) #5637 by @nichwall in #5668
- RSS feed cover images not updating after cover change #5306 by @SharonZhu0122 in #5418
- Audible search when API returns null products #5176 by @boqiaok in #5430
- Upload crash when multipart form repeats file fields by @rtainaan in #5437
- Debian package ships `audiobookshelf.service` with executable bit causing systemd warnings on install/upgrade #5629

### Updated

- `ROUTER_BASE_PATH` env variable normalized (leading slash, no trailing slash)
- Docker image rebuilt with Node.js 24.22.1 (October 2026 security release)

### Internal

- Server init rejects creating a second root user
- Dev container updated to Node.js 24

## New Contributors
* @rtainaan made their first contribution in https://github.com/advplyr/audiobookshelf/pull/5437
* @boqiaok made their first contribution in https://github.com/advplyr/audiobookshelf/pull/5430

**Full Changelog**: https://github.com/advplyr/audiobookshelf/compare/v2.37.1...v2.37.2

## [2.37.1] - 2026-09-30

#### Important: New authentication system was added in [v2.26.0](https://github.com/advplyr/audiobookshelf/releases/tag/v2.26.0). See https://github.com/advplyr/audiobookshelf/discussions/4460 for details.

### Fixed

- Debian install EACCES error #5613
- Clean up abandoned OIDC mobile login sessions #5604 by @SharonZhu0122 in #5606

### Updated

- OIDC callback cookie expiration extended to 10 minutes & redirect to login when expired #5614
- More strings translated
  - Estonian by @lupusaesticus
  - Lithuanian by @Haya25
  - Portuguese (Brazil) by @AgenteGabrielofc

**Full Changelog**: https://github.com/advplyr/audiobookshelf/compare/v2.37.0...v2.37.1

## [2.37.0] - 2026-09-29

#### Important: New authentication system was added in [v2.26.0](https://github.com/advplyr/audiobookshelf/releases/tag/v2.26.0). See https://github.com/advplyr/audiobookshelf/discussions/4460 for details.

#### Important: Node.js version updated to 24

### Added

- API keys can authenticate websocket connections by @Vito0912 in #4974

### Fixed

- Server crash decoding invalid filter groups
- Server crash when collapsing sub-series and sorting by author name #4993
- Get series for library endpoint not checking the series belongs to that library

### Updated

- Audible match results now set the explicit flag #5535 by @SharonZhu0122 in #5575
- Server, Docker image, and build scripts now use Node.js 24 by @nichwall in #5578
- API: Library item cover update requires the cover path to be a file already on that library item
- API: Cover and author image cache endpoints require a valid id and positive width/height by @Vito0912
- More strings translated
  - Czech by @CZDanol
  - Norwegian Bokmål by @Mediokris
  - Spanish by @JnBenites
  - Swedish by Daniel Nylander

### Internal

- Initial TypeScript compilation for the server by @nichwall in #5510
- Add ESLint for the server and run it in the unit test workflow in #5578
- Fix ReferenceErrors under strict mode when scanning library directories by @binyaminyblatt in #5586


## New Contributors
* @binyaminyblatt made their first contribution in https://github.com/advplyr/audiobookshelf/pull/5586
* @SharonZhu0122 made their first contribution in https://github.com/advplyr/audiobookshelf/pull/5575

**Full Changelog**: https://github.com/advplyr/audiobookshelf/compare/v2.36.1...v2.37.0

## [2.36.1] - 2026-09-17

#### Important: New authentication system was added in [v2.26.0](https://github.com/advplyr/audiobookshelf/releases/tag/v2.26.0). See https://github.com/advplyr/audiobookshelf/discussions/4460 for details.

### Fixed

- Collapse series not working when filters are enabled #2807 #3049 by @schummar in #5280
- Podcast rescan emitting stale episodes on `item_updated` by @mikiher in #5409
- Updating or deleting a narrator in one library applying the change to all libraries
- Author endpoints not checking user can access the author's library
- Share endpoints not sending 404 status
- Upload endpoint not handling directory creation errors
- sqlite3 bindings not installing when using npm v12 #5412 by @Vito0912 in #5429

### Updated

- Comic book extractor file path sanitization by @Vito0912
- Auth settings PATCH sanitizes `authLoginCustomMessage` HTML
- API: Settings PATCH endpoint only accepts a fixed set of general settings (auth settings must go through the auth-settings endpoint)
- API: Cover endpoints only allow `webp`, `jpeg` and `png` as optional format param
- API: Library item media update no longer accepts `ebookFile`, `chapters` and `audioFiles` in request body
- More strings translated
  - Belarusian by @pavel-miniutka
  - Bengali by @ShamiaAkterShanta
  - Chinese (Simplified Han script) by @FiendFEARing
  - Chinese (Traditional Han script) by @JBlond @violawang0401-cloud
  - Croatian by Igor Dobrača
  - Czech by @kuci-JK
  - Danish by Kim Josefsen
  - Dutch by @Kwintenc
  - Finnish by @JBlond
  - French by Charlie, J. Lavoie
  - German by @VoltKraft; J. Lavoie, Zarakkas
  - Greek by J. Lavoie
  - Hungarian by @ugyes
  - Italian by @lollos78; J. Lavoie
  - Lithuanian by @Haya25 @PovilasID
  - Polish by @MarcinKlejna @TheMatrixan
  - Portuguese (Brazil) by @AgenteGabrielofc
  - Russian by @vmakeev

### Internal

- Restore the mount prefix when handing requests to Next.js by @mikiher in #5507
- Github workflow to generate translator credits for release notes by @nichwall in #5558

## New Contributors
* @schummar made their first contribution in https://github.com/advplyr/audiobookshelf/pull/5280

**Full Changelog**: https://github.com/advplyr/audiobookshelf/compare/v2.36.0...v2.36.1

## [2.36.0] - 2026-08-30

#### Important: New authentication system was added in [v2.26.0](https://github.com/advplyr/audiobookshelf/releases/tag/v2.26.0). See https://github.com/advplyr/audiobookshelf/discussions/4460 for details.

### Added

- Logout all devices button on account page (in #5395)
- Auth sessions table on account page w/ ability to logout of individual sessions (in #5400)

### Fixed

- Weak protocol validation for OIDC post-login callback URL by @mikiher in #5386
- User delete endpoint allowing for root account deletion by @mikiher in #5370
- API and websocket authentication allowing refresh tokens by @mikiher in #5387
- Bulk library item download endpoint not checking access on individual items by @mikiher in #5388
- Manual podcast episode match not setting the enclosure url #5317 by @mikiher in #5318

### Updated

- Changing user password invalidates all auth sessions (in #5393)
- Extend refresh token grace period to 10 minutes and allow `REFRESH_TOKEN_GRACE_PERIOD` env variable override #5281 by @DanielAshley in #5376
- API: New GET endpoints `/api/me/progress`, `/api/me/bookmarks`, `/api/me/bookmarks/:libraryItemId` by @Vito0912 in #5363
- API: Add all minified fields to expanded library item JSON by @mikiher in #5341
- API: Server settings now include `timeZone` for server timezone (for giving accurate cron job next schedule date)
- API: `/logout` endpoint now supports `?allDevices=1` query param to delete all other sessions and rotate current (in #5395)
- API: New endpoint GET `/api/me/sessions` to get all auth sessions (in #5400 and #5405)
- API: New endpoint DELETE `/api/me/sessions/:id` to delete an auth session (in #5405)
- New socket event `authors_num_books_updated` is emitted during a scan when author book count changes by @mikiher in #5354
- Socket event `author_added` is now emitted during scans by @mikiher in #5354
- UI/UX: Update outdated help links for new docs site by @francisrath in #5336
- More strings translated
  - Chinese (Simplified Han script) by @FiendFEARing
  - Danish by @MikkelOlesen @hhjuhl
  - Greek by @no1ta
  - Icelandic by @axelbjornsson
  - Portuguese (Brazil) by @AgenteGabrielofc
  - Tamil by @TamilNeram

### Internal

- Read AllowedDevOrigins from dev.js into ALLOWED_DEV_ORIGINS env var by @mikiher in #5291
- Setup internal-api file upload passthrough for next.js by @mikiher in #5325
- Readme update about frontend rewrite by @nichwall in #5407

## New Contributors
* @DanielAshley made their first contribution in https://github.com/advplyr/audiobookshelf/pull/5376
* @francisrath made their first contribution in https://github.com/advplyr/audiobookshelf/pull/5336

**Full Changelog**: https://github.com/advplyr/audiobookshelf/compare/v2.35.1...v2.36.0

<!-- https://developers.home-assistant.io/docs/add-ons/presentation#keeping-a-changelog -->
## 1.2.3
- Update to AudioBookShelf Version 2.32.1

## 1.2.2
- Update to AudioBookShelf Version 2.31.0

## 1.2.1
- Added additional options ACCESS_TOKEN_EXPIRY and REFRESH_TOKEN_EXPIRY

## 1.2.0
- Added Share folder access based on user request.

## 1.1.0
### Breaking Changes
- The old default configuration left the metatdata folder in nonpersistant storage and will be cleared on update. I was not aware this would happen when using the default metadata path mapping as I use the media folder for all of my mappings. this will include backups, author images, and any other items in the metadata folder.
- Please update your configuration to map the metadata to /config/metadata and your backups to /backup/audiobookshelfserver if you were using the default mapping. You will need to manually delete the author images and run quick match to fix them.
- My apologies to those of you who are impacted. This is my first addon and I'm still learning how it all works.

### Bug Fixes
- Fixed a bug when updating that caused the metadata folder to be cleared.
- Fixed a bug that would have caused backups in the old default location to be cleared on update.

### Default Config Changes
- Moved the default metadata folder path to /config/metadata from /metadata.
- Moved default backup path out of the metadata folder to /backup/audiobookshelfserver

### Access Changes
- Added RW access to the backup folder in home assistant.


## 1.0.5
- Update to AudioBookShelf Version 2.30.0


## 1.0.4
- Update to AudioBookShelf Version 2.29.0


## 1.0.3
- screwing up all the versioning.
- removed image option so addon version does not have to match audiobookshelf container version.
- Added additional config options.
- Updated Readme to better describe config options.


## 2.28.0
- Updated version to match Audiobookshelfs version.
- Fixed addon so it can be installed from the repo. Original development was done locally and had an issues with pulling the wrong base Audiobookshelf image version.
- There was probably a better way to fix it but it works now.
- Going forward i will keep the version number of the addon matched to Audiobookshelf.


## 1.0.1
- Initial release
