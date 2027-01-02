# Changelog

## 1.4.2 — 2027-01-02

The largest update of DevArt Utils since 1.4.1: safer page caching, a new leftover shortcode cleaner, protected settings and credentials, clearer AI explanations and many fixes found by independent code reviews.

### New

- Leftover shortcode finder and cleaner in DevArt Tools: search article and module text, preview, then delete or replace leftover plugin shortcodes, with optional restore copies.
- Used-shortcode inventory with counts, progress bar, pause, resume and cancel.
- Shared AI library: provider web search with citations, vision input, image generation and editing, and per-model capability flags.
- Restore of any kept .htaccess backup, up to 1 MB.
- Unclear shortcode matches are left for manual review, including when a matching name's opening uses another form, and a field that mixes a recognised tag with an ambiguous tag and a closing tag stays unchanged.
- An unchecked item stays unchanged and does not block Apply for the other items.

### Clearer screens

- Explain findings answers in plain language: whether action is needed, up to three points with why they matter and what to do, and one limit.
- Google Analytics, Search Console and Combined pages show the dates of each reporting period.
- Orphan Images lists every file that quarantine skipped, with the reason, 50 per page.
- The dashboard warns when debug headers are enabled.

### Security and privacy

- Guest pages with a system message, HTTP authentication or an unexpected cache plugin error are sent as no-store.
- Cache rule changes now require the Utils rules permission or Super User; the create, edit, edit state and delete permissions alone no longer allow them.
- Settings are never overwritten when they cannot be read, and a replaced key, token or Google file takes over only after the save.
- Concurrent settings changes no longer revert each other.
- External requests are size limited while they download, and require the PHP cURL extension.
- Export and delete actions send no token in the URL, and CSV exports are protected against formula cells.
- Google Analytics cache files cannot be read over HTTP, and Search Console query text stays out of stored explanations when query storage is off.

### Cache and Cloudflare

- Auto clean also covers frontend edits, Featured changes, category saves and batch moves.
- Clean Cache uses the configured cache path and never follows symlinked cache folders.
- Cache rules match paths more strictly; invalid rules are rejected and an empty match no longer matches every URL.
- Public pages that only carry the Joomla CSRF token option stay cacheable, and form detection is more accurate and faster on large pages.
- Scheduled URL purge removes duplicates before its limit and reports what it skipped.

### Maintenance tools

- Orphan Images keeps paths with spaces or punctuation, reads quoted YAML paths, and marks changed or unverified scans as incomplete.
- Quarantine items that need manual review show both file locations and safe, confirmed actions.
- Asset Repair handles resolvable dangling parents and blocks repair on a second root or a parent cycle.
- Deleting a cache rule from its row no longer deletes other selected rules with it, and the enable and disable buttons in the rules list, refused in 1.4.1, now work.

### AI reliability

- A temporary provider overload (HTTP 503) is now retried automatically within the same time limit, following the wait the provider asks for.
- One administrator action counts as one daily-limit unit; unsupported capabilities fail closed.

### Upgrade notes

- Requires Joomla 6.0+, PHP 8.3+ and the PHP cURL extension.
- If a user group managed cache rules without the Utils rules permission, grant it that permission.
- Explanations created with an earlier version are not shown; press Explain findings again.
- Install or update using the full pkg_devartutils package only.
- Other DevArt products must vendor only the verified built lib_devartai.zip.

## 1.4.1 — 2026-12-28

### Shared AI library

- `lib_devartai` is product-neutral. Public connection messages use `LIB_DEVARTAI_*` keys. Utils maps those keys so Test connection, Refresh models and Explain findings keep the existing Utils messages.
- The library does not read Utils settings, Utils tables or Utils classes. Utils keeps its own provider, model, key, daily limit and usage ledger.
- The library has its own recorded version. The Utils package records the shipped library version. A newer library upgrades on install. An older package does not downgrade a newer installed library.
- Utils uninstall keeps `libraries/devartai` when another installed DevArt product still needs it, and removes the library only when no remaining installed DevArt product needs it.
- Shared library install and uninstall fail closed when the installed version or another product dependency cannot be verified.
- The verified library artifact ships `SharedLibraryGuard.php`. Consuming packages mark `devartai-consumer` and load that guard.
- If the library is missing, Utils Settings and the rest of the product continue, and only AI actions stay unavailable.
- Completion can request plain text or a lower token limit. Utils Explain findings still requests JSON.
- Other products must later vendor only the verified built `lib_devartai.zip`, not Utils `source/`. See `docs/lib-devartai-integration.md`.
- Joomla 6 remains the supported platform. This release does not claim Joomla 7 support.

## 1.4.0 — 2026-12-28

This release contains every suite change after the published 1.3.6 package.

### Upgrade notes

- Install or update with the full `pkg_devartutils` package only.
- Requires Joomla 6.0+ and PHP 8.3+.
- `core.manage` is component entry only. On upgrade from 1.3.6, groups that already had `core.manage` keep dashboard, diagnostics, cache preview and Google Analytics realtime. Settings, Cloudflare tools, cache rules, analysis pages, AI settings and Explain findings must be granted explicitly.
- After update, run Cloudflare Security analysis, Traffic analysis and Search analysis once to store a sourced snapshot.
- After update, run Cloudflare Security analysis once more if the cache login card must be refreshed.

### Analysis

- Cloudflare Security analysis stores a read-only snapshot and does not change Cloudflare WAF, IP, country or cache rules.
- Cloudflare Security analysis reports country and firewall-rule changes, treats complex cache expressions as review findings, and confirms login bypass only for documented cache-then-bypass rules, the configured cookie name, or `devart_cf_logged_in=1`. An exact `/administrator` path is not treated as administrator coverage.
- Cloudflare Security analysis uses 24-hour GraphQL firewall totals when the zone plan allows it, and keeps the 200-event sample on Free zones. A failed or truncated sample is not used as a comparable baseline.
- Google Analytics Traffic analysis stores a read-only snapshot with period totals, channel, country and device rows, landing pages, engagement, average session duration, the previous completed week, and a daily series in the property timezone.
- Search Console analysis stores a read-only snapshot of clicks, impressions, CTR, average position, top searches, top pages and a daily series on Pacific finalized dates. Page URLs keep encoded reserved characters and drop only a real query string.
- Combined analysis compares the latest stored Traffic, Search Console and Cloudflare snapshots, opens from the dashboard, and does not collect new remote data.
- Analysis pages show bars from stored runs. A taller bar stays informational. Opening a page reads stored data and does not contact Cloudflare or Google.
- Unavailable periods stay unavailable and are not treated as zero. A failed daily report leaves the chart empty. Stored runs without a source identity are not shown as the current result after a zone, property or site change.
- Settings can stop storing Search Console query text. Turning that off also removes query text already stored. History is kept for a configurable number of days and at most 14 runs. Clear analysis history uses `devartutils.clearadvisorhistory`.
- Analysis permissions are separate: `devartutils.cloudflareadvisor`, `devartutils.gaadvisor`, `devartutils.gscadvisor` and `devartutils.combinedadvisor`. Existing Cloudflare or Google Analytics tools permissions do not open those pages.

### AI connection and Explain findings

- Settings can store an OpenAI, Anthropic, Gemini, Mistral, DeepSeek, Grok or Kimi API key. The AI connection stays off by default. Kimi uses `api.moonshot.ai`. Grok uses `api.grok.com`.
- Connect tests the key before storing it. Test can check a typed key without saving it. Save does not store a typed AI key. Refresh models caches the last list and never runs when Settings opens.
- AI keys are stored encrypted, shown only as a mask, and managed with `devartutils.aisettings`. Failed Settings saves do not keep AI or Cloudflare secrets in the session or password fields.
- The daily AI limit, default 20, reserves a slot before each provider request and blocks new calls if the usage ledger is unavailable. Test, Refresh models and Explain findings report the same provider error categories. Failed calls are logged without the API key, prompt, response body or provider error message.
- Explain findings is optional, uses `devartutils.aiexplain`, and never runs when an analysis page opens. It returns observations and recommendations from the stored snapshot. Rules still decide the analysis.
- Search Console explanations keep query text redacted when query storage is off. A stored explanation is bound to the analysis run, payload hash and prompt version. A stale snapshot or an older prompt marks it not current.
- Explain findings sends stored cleaned findings. It does not send the independent site name or host fields. Stored Search Console page URLs and the Cloudflare zone name can still identify the site. Query text is sent only when query storage is on.
- A new explanation is rejected when a required field is incomplete, invalid or too long. The previous valid explanation stays in place. Comparison text such as percentages and positions is kept.
- The AI provider connection lives in the shared `lib_devartai` library. Package uninstall removes that library by the installed element `devartai`.
- The analysis prompt orders confirmed findings by supplied severity, likely impact and evidence strength. Combined analysis texts describe stored Cloudflare security events.

### Cache, Cloudflare and Google

- Cache rule publish, unpublish, save and delete require Cache Rules permission or the matching core action. `core.manage` alone cannot mutate rules.
- Enabled cache rules use stable `priority ASC, id ASC` order. TTL, SWR and SIE are whole seconds from 0 to 31536000. Bulk publish or unpublish invalidates the runtime rule cache after a partial store failure.
- Responses that already declare no-cache, max-age=0, s-maxage=0 or Vary: Cookie fail closed to no-store. CSRF inspection exceptions and unreadable bodies also fail closed. CSRF HTML inspection is skipped when the request is already not publicly cacheable.
- CSRF token detection reads exact `name` and `value` attributes, including quoted attributes that contain `>`.
- Joomla Clean Cache treats a cache-controller `clean()` result of `false` as a failure and continues with the remaining groups. Clean Cache keeps the current secret administrator query so a hidden `/administrator` URL still completes the purge.
- Deep clean keeps the purge lock, reports partial or failed results, and stops at a time or file budget.
- Google Analytics OAuth access tokens are stored encrypted. Replacing or removing the Google JSON also clears cached Search Console tokens. Package update removes leftover plaintext Google Analytics OAuth token JSON files from cache.
- Outbound HTTP uses `Joomla\Http\HttpFactory`, sends an explicit User-Agent, and applies Joomla proxy settings when a proxy is enabled. The proxy password is never logged.
- Dashboard RSS keeps the last valid feed after a remote error or invalid XML, and shares a deadline with other dashboard remote calls.

### Permissions, Settings and administrator messages

- Saving Joomla component Options updates suite component permissions and keeps the exact stored suite component settings. Settings warns when the DevArt Utils Options plugin is disabled.
- robots.txt, ads.txt and .htaccess views require `core.admin` on DevArt Tools. Tools grants still open the hub and ordinary diagnostics.
- `.htaccess`, `robots.txt`, `ads.txt`, Favicon install, Asset Repair and Orphan Images stay `core.admin` only.
- Administrator Cloudflare, Clean Cache, Settings, cache-rule save, rules import and delete messages are translated. Technical exception text stays in the Joomla log.
- ACL Diagnostics user, group, component and asset suffix filters apply to the permission report.
- Tools instructions describe Google Analytics setup and Search Console setup, including the shared service account JSON.

### Administrator tools, Asset Repair and Orphan Images

- `.htaccess` save and restore stop without changing the live file when the required backup cannot be created. The editor warns about Apache vs nginx and can restore the newest timestamped backup.
- Asset Repair can delete finished jobs older than 90 days. Active, paused and recovery jobs stay, and the latest analysis and latest orphan repair jobs are always kept. Action Log entries include the acting user account link. A healthy screen hides the real repair queue button and shows the preflight reason when that button is disabled.
- Orphan Images adds a `core.admin` scan with selectable sources, pause, resume, cancel, CLI, CSV export, unused galleries, missing references, duplicates and filename variants. The scan is read-only until an administrator quarantines files.
- Orphan Images can quarantine and restore no-reference files after a complete scan with every available source and the generic database sweep. Permanent delete is available after 30 days, with recheck and confirmation. An administrator can skip the retention wait with a warning. There is no automatic delete.
- Orphan Images scan, progress, inventory, template CSS, gallery references, quarantine storage and uninstall were hardened so a large site scan can finish, keep case-distinct filenames, and keep quarantined files outside the web root.

### Platform

- Administrator layouts load from the fixed administrator component path. Section styles and the cache rule form scripts load through WebAssetManager.
- Remaining PHP files declare `strict_types=1`. Database queries set row limits on the query object. Administrator views load model data with `getModel()`. Cache rule save and delete throw translated or generic exceptions.
- Unused legacy component entry files are removed on package update. Schema markers keep Maintenance Database aligned with the package version.

## 1.3.6 — 2026-12-16

- Absolute administrator form/JS URLs for Clean Cache and Utils admin forms (custom admin entry paths without `index.php`)
- Diagnostics live-probe hardening (`live_site` path preserved for subdirectory installs; purge-host allowlist only — never request Host; notice when no trusted base; no redirects; URL/port cap; POST + CSRF); IPv6 literal host normalization
- GZIP CSRF re-scan size bounds with fail-closed no-store when the body cannot be inspected (decode failure, missing gzdecode, or compressed body over the scan limit)
- Package update preserves deliberately disabled plugins
- Auto-clean bulk state change uses batched stub/category queries; PurgeLog cleanup once per request; ParamsHelper memo
- `.htaccess` unique timestamped backups (keep 5; no same-second overwrite)
- Settings warns when stored Cloudflare credentials cannot be decrypted
- DatabaseInterface / getInput / getLanguage / strict_types hardening on com_devartutils admin src
- Replace deprecated `$db->getQuery(true)` with `$db->createQuery()` across the suite

## 1.3.5 — 2026-12-13

- Relicensed first-party code to GNU GPL version 3 or later (`GPL-3.0-or-later`)
- Ship the full GPL-3.0 license text in the repository, package ZIP, and every inner extension ZIP
- Administrator dashboard hubs for GitHub, JED and Demo (open in a new browser tab)
- Dashboard note inviting ratings on JED and a star on GitHub
- GitHub repository and update/changelog URLs renamed from `joomla-devart-utils` to `devart-utils`
- Installer migrates the package update site to the new GitHub URL and keeps a single `#__update_sites` row for `pkg_devartutils`
- SQL update markers `1.3.4.sql` and `1.3.5.sql` so Maintenance Database matches the manifest version

## Template 1.1.0 — 2026-08-04

- Restored generic documentation placeholders for new product bootstrap.
- Added Joomla production-series and workspace awareness to `scripts/validate.php`.
- Added PHP minimum, compatibility targets, and extension checks to validation.
- Added stronger package and extension naming validation.
- Made `scripts/build.php` validation-first with a source integrity guard.
- Preserved the original simple template architecture.

Product change history for bootstrapped repositories begins below this template
section.

## 1.3.4 — 2026-10-28

### Added

- Administrator module **DevArt Shortcuts** (`mod_devartutils_shortcuts`): Joomla-style quickicon grid for a fixed allowlist of DevArt admin screens (Comments, Article Tools subs, News/Slider/Widgets/RSS/Elements lists, Forms Submissions, Live Blogs, Polls, GA Realtime, Galleries, Events, Business, Video, Documents)
- Per-button optional custom title; missing/disabled target components render as grayed tiles
- Module installs published on the administrator Home quickicon position (`icon`, same as System / 3rd Party / Notifications); configuration is module params only (not Utils Tools)

### Fixed

- Empty shortcut list no longer makes the module invisible on Administrator Home (Atum `well` chrome hides modules with empty content); show a configure hint instead
- Saved shortcut buttons now render on Home (Joomla Registry returns nested subform rows as objects; they were previously skipped)
- News/Slider/Widgets/RSS/Elements shortcuts open a specific Item ID (edit screen), not the admin list
- Comments shortcut shows a pending-approval badge, uses the Home Notifications `danger` colour when count > 0, and links to the pending filter
- Shortcut links use administrator Route without xhtml double-encoding (broken &amp; sent users back to Home)
- News shortcut uses existing `icon-file-alt`; pending Comments count uses core `quickicon-amount` (not nested in icon font size)

## 1.3.3 — 2026-10-08

### Improved

- Auto clean on content save also covers DevArt Events, Business and Video (same Settings toggle): scoped Joomla cache clear + Cloudflare purge for item, listing, primary category and homepage on save / state / delete

### Fixed

- Auto-clean before-save/before-delete skip work when the setting is off; purge path no longer mutates the live content item; per-request cache-clean coalesce comments clarified (not cross-request throttle)

## 1.3.2 — 2026-10-08

### Fixed

- Upgrade path adds missing `#__devartutils_purge_log.user_id` for sites that created the table before that column existed (`CREATE TABLE IF NOT EXISTS` never altered it)
- Cloudflare host/URL purge success is no longer misreported as failure when only purge-history logging fails; schema is ensured at runtime with one retry

## 1.3.1 — 2026-10-07

### Security

- Migrate legacy plaintext Cloudflare API tokens into SecureStorage; AEAD (libsodium / AES-GCM) with per-install isolation
- Cache headers only for guest GET/HEAD HTML 200; logged-in always private no-store; fail-closed on rules/params load failure
- Preserve private/no-store and CDN private/no-store; form.token detection (including spaced attributes); Vary merge / Vary:* no-store
- Form-token scan runs last on `onAfterRender` and re-checks size-capped GZIP bodies when a later plugin injects a token form

### Fixed / Improved

- Newsroom auto-clean: save / state / delete purge article + previous URL + optional home/category; throttle; shared Cloudflare deadline and chunking
- Bulk purge no longer silently truncates article URLs (extras soft-capped; partial Cloudflare purge warned in admin)
- Cloudflare CDN SWR/SIE headers; logged-in + Remember Me bypass cookie docs; required Cloudflare Cache Rules in Settings
- Diagnostics edge-HIT-on-private warning; `Factory::getConfig` replaced with application config access
- Documented first-visit Set-Cookie cold-path limitation (T10) in Cloudflare setup guide

## 1.3.0 — 2026-10-07

### Added

- Suite package `pkg_devartutils` consolidating Utils, Administrator Tools, Favicon, Asset Repair, and related plugins
- Cache / Cloudflare / GA hubs; package-only update channel; 15-locale language packs
- Scheduled Cloudflare URL purge task plugin

### Changed

- First public suite release since 1.2.10 (intermediate 1.2.11–1.2.46 builds were not published)
- PHP 8.3+ / Joomla 6+ only; legacy `pkg_devartbackendtools` superseded

## 1.2.20 — 2026-08-24

### Changed

- Matched Cache and Cloudflare hub cards to Article Tools styling and improved responsive admin tables

## 1.2.19 — 2026-08-24

### Changed

- Refined Cloudflare hub button styling (Authors-style colors), removed Firewall Rules, and added Security Events plus Security Center Insights to Cloudflare Analytics

## 1.2.18 — 2026-08-24

### Changed

- Added Cloudflare admin submenu hub with Clear Cache, Cloudflare Analytics and Cloudflare Rules views, plus read-only Page Rules and Firewall rules

## 1.2.17 — 2026-08-24

### Changed

- Added Cache admin submenu hub with links to Cache Rules, Cache Diagnostics and Cache Preview, plus Back toolbar buttons on those views

## 1.2.16 — 2026-08-24

### Changed

- Added automatic Vary response headers for multilingual sites and logged-in cache mode to reduce incorrect edge language or session caching

## 1.2.15 — 2026-08-24

### Security

- Hardened debug response headers by stripping control characters from DevArt Cache diagnostic values
- Restricted Settings save POST handling to an explicit field allowlist

### Fixed

- Injected the Clean Cache toolbar script before the final closing body tag instead of replacing every body marker

## 1.2.14 — 2026-08-24

### Changed

- Cached enabled cache rules and component params in the frontend DevArt Cache plugin (1-minute TTL) with invalidation on rule and settings changes
- Preserved original query-string order and encoding when stripping tracking parameters for URL rule matching

## 1.2.13 — 2026-08-24

### Changed

- Added full administrator language packs for 15 locales across the component and system plugins
- Added repository i18n tooling to export, translate, validate, and build locale files with format-specifier protection

## 1.2.12 — 2026-08-24

### Security

- Hardened cache clean return URL handling to reject external open redirects
- Secured cache rules export with CSRF token validation and ACL checks
- Enforced ACL checks on cache rules import, delete, reorder, and selected export actions
- Restricted Google Analytics OAuth token requests to the official Google HTTPS endpoint
- Hardened filesystem cache cleanup to stay within allowed cache roots and skip symlink targets

### Fixed

- Reduced cache cleanup debug log exposure by logging relative cache paths instead of absolute filesystem paths

## 1.2.11 — 2026-08-24

### Security

- Secured the GA Realtime AJAX refresh endpoint with administrator client check, CSRF token validation, and ACL enforcement
- Fixed uninstall data retention so `keep_data_on_uninstall` is honored by the installer script

### Fixed

- Removed manifest uninstall SQL that always dropped DevArt Utils tables regardless of the keep-data setting
- Added `devartutils.garealtime` ACL action for granular GA Realtime access control

## 1.2.10 — 2026-05-04

### New

- Added visual section headers across DevArt Utils administrator pages
- Added Disclaimer / Limitation of Liability section in Settings
- Added optimized database index for cache rules matching

### Changed

- Improved administrator UI consistency across Cache Rules, Diagnostics, Preview, Cloudflare and Settings pages
- Improved submenu page presentation and visual organization
- Optimized cache rules database access for future scalability
- Improved installer upgrade handling for existing Joomla installations
- Improved media asset handling inside package installation
- Improved compatibility across Plesk and Virtualmin environments

### Performance

- Added optimized database index for faster rules lookup performance
- Reduced overhead for future large rule sets and high-traffic environments
- Prepared groundwork for additional cache rule optimizations in future versions

## 1.2.9

- Added GPL license declarations in all XML manifest files
- Added GPL license headers in all PHP files
- Ensured full compliance with Joomla Extensions Directory (JED) requirements
- Improved package structure and consistency for distribution

## 1.2.8

- Moved the Joomla update server feed to GitHub for more reliable extension updates
- Updated package metadata and manifests to use the GitHub-based update XML
- Prepared future DevArt Utils releases to be delivered directly from GitHub Releases

## 1.2.7

- Fixed incomplete Joomla cache clearing that caused frontend content to not update immediately
- Fixed DevArt Clean Cache not clearing all cache groups consistently across installations
- Fixed cases where Page Cache / full HTML cache remained active after purge actions
- Implemented deep Joomla cache cleaning covering all cache layers and cache groups
- Enhanced dashboard layout with top banner and improved structure

## 1.2.6

- Fixed administrator Settings save inconsistencies introduced after recent security hardening changes
- Fixed stale Yes / No toggle states being displayed after saving component settings
- Fixed Cloudflare connection status showing incorrect values on some installations
- Fixed System Check reporting Cloudflare token as missing while encrypted credentials existed
- Fixed debug headers state not always reflecting the currently saved configuration
- Fixed administrator cache conflicts by enforcing hard exclusion for /administrator paths in the DevArt Cache plugin
- Reworked internal parameter loading to improve consistency across Settings, Cloudflare, Diagnostics and plugins

## 1.2.5

- Fixed Cloudflare Cache Rules panel returning empty results after recent security hardening changes
- Fixed Cloudflare Cache Rules retrieval by restoring the correct Cloudflare cache settings endpoint
- Fixed Cloudflare rules visibility regression affecting previously working installations

## 1.2.4

- Fixed Joomla Page Cache plugin detection on Joomla 6 installations
- Fixed Cloudflare Zone Domain and Purge Scope Host values being overwritten by unrelated Settings saves
- Fixed Cloudflare configuration inconsistencies affecting some multi-site and migrated installations
- Fixed stale administrator form state after Cloudflare Connect / Disconnect actions
- Improved Cloudflare Connect workflow to reuse the stored encrypted token when updating zone or purge host values

Verification status belongs in `PROJECT_STATUS.md` and must record only
confirmed Joomla testing.
