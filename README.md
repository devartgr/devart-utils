# DevArt Utils

Joomla 6 administrator suite for cache control, Cloudflare integration, Google Analytics 4 dashboards, diagnostics, and built-in administrator tools.

![Joomla](https://img.shields.io/badge/Joomla-6.x-blue)
![PHP](https://img.shields.io/badge/PHP-8.3%2B-green)
![Release](https://img.shields.io/badge/Version-1.4.2-orange)
![License](https://img.shields.io/badge/License-GPL--3.0--or--later-red)

---

## Overview

DevArt Utils is the original DevArt Joomla extension. The suite package (`pkg_devartutils`) provides:

- `com_devartutils` — Cache, Cloudflare, GA4, Settings, and Tools hub
- `com_devarttools` — Administrator Tools hub (diagnostics, root text files)
- `com_devartfavicon` — Favicon Creator (accessed via Tools)
- `com_devartassetrepair` — Asset Table Repair (accessed via Tools)
- `mod_devartutils_shortcuts` — Administrator Home shortcuts (quickicons on `icon`)
- `plg_system_devartcache` — frontend cache header control
- `plg_system_devartcleancache` — administrator toolbar cache purge
- `plg_task_devartassetrepair` — Scheduled Tasks integration
- `plg_task_devarturlpurge` — Scheduled Tasks Cloudflare URL/host purge
- `plg_console_devartassetrepair` — Joomla console integration

Public download and update metadata:

https://github.com/devartgr/devart-utils

---

## Version 1.4.2

The largest update of DevArt Utils since 1.4.1: safer page caching, a new leftover shortcode cleaner, protected settings and credentials, clearer AI explanations and many fixes found by independent code reviews.

- **New:** leftover shortcode finder and cleaner in DevArt Tools: search article and module text, preview, then delete or replace leftover plugin shortcodes, with optional restore copies; used-shortcode inventory with counts, progress bar, pause, resume and cancel; shared AI library: provider web search with citations, vision input, image generation and editing, and per-model capability flags.
- **Clearer screens:** Explain findings answers in plain language: whether action is needed, up to three points with why they matter and what to do, and one limit; Google Analytics, Search Console and Combined pages show the dates of each reporting period; Orphan Images lists every file that quarantine skipped, with the reason, 50 per page.
- **Security and privacy:** guest pages with a system message, HTTP authentication or an unexpected cache plugin error are sent as no-store; cache rule changes now require the Utils rules permission or Super User; the create, edit, edit state and delete permissions alone no longer allow them; settings are never overwritten when they cannot be read, and a replaced key, token or Google file takes over only after the save.
- **Cache and Cloudflare:** auto clean also covers frontend edits, Featured changes, category saves and batch moves; Clean Cache uses the configured cache path and never follows symlinked cache folders; cache rules match paths more strictly; invalid rules are rejected and an empty match no longer matches every URL.
- **Maintenance tools:** Orphan Images keeps paths with spaces or punctuation, reads quoted YAML paths, and marks changed or unverified scans as incomplete; quarantine items that need manual review show both file locations and safe, confirmed actions; Asset Repair handles resolvable dangling parents and blocks repair on a second root or a parent cycle.
- **AI reliability:** a temporary provider overload (HTTP 503) is now retried automatically within the same time limit, following the wait the provider asks for; one administrator action counts as one daily-limit unit; unsupported capabilities fail closed.

The full list is in [CHANGELOG.md](CHANGELOG.md).

## Version 1.4.1

DevArt Utils 1.4.1 prepares the shared `lib_devartai` library for other DevArt products. The library is product-neutral, keeps Joomla 6 support, records its own version, and is not removed on Utils uninstall while another installed DevArt product still needs it. Install and uninstall fail closed when the library state cannot be verified. Utils keeps its own AI settings, keys, daily limit and usage ledger. Integration rules are in `docs/lib-devartai-integration.md`.

## Version 1.4.0

DevArt Utils 1.4.0 is an earlier public release for Joomla 6 / PHP 8.3+. It contains every suite change after the published 1.3.6 package.

### AI Explain findings

Explain findings is optional and stays off until an administrator stores a provider API key. Supported providers are OpenAI, Anthropic, Gemini, Mistral, DeepSeek, Grok and Kimi. Opening an analysis page never calls a provider.

When Explain findings is pressed, the request sends the stored cleaned analysis findings, security rule names and, when query storage is on, Search Console query text. It does not send the independent site name or host fields. Stored Search Console page URLs and the Cloudflare zone name can still identify the site. Rules still decide the analysis. AI only explains the stored findings.

See `CHANGELOG.md` for the full public changelog.

---

## Requirements

- Joomla 6.0+
- PHP 8.3.0+ on the web server
- PHP cURL extension (for Cloudflare, Google, AI providers, diagnostics and the news feed)
- PHP 8.3+ CLI for validation and build scripts

No Joomla 3/4/5 compatibility. No PHP 7.x or PHP 8.0–8.2 compatibility.

---

## Repository Layout

- `AGENTS.md` — shared DevArt repository standards and project-specific rules
- `PROJECT_STATUS.md` — operational milestone and verification status
- `CHANGELOG.md` — product change history
- `TEMPLATE_VERSION.md` — template version (not the product version)
- `source/` — the only development source
- `builds/` — development packages generated by the build script
- `releases/` — official packages moved manually by the user
- `archive/` — structural placeholder only; historical ZIP checkpoints were moved off-repo and are not kept in the repository
- `scripts/` — shared validation and packaging infrastructure
- `docs/` — architecture, technical baseline, and bootstrap documentation
- `qa/` — Joomla installation and functional QA
- `update.xml` / `changelog.xml` — published update channel metadata (copied to repo root on build)

Generated packages are never development sources.

---

## Validate and Build

```shell
php scripts/validate.php
php scripts/build.php
```

The build script runs validation first, packages only declared extensions, never
overwrites an existing build, writes a SHA-256 checksum file, and publishes
`update.xml` and `changelog.xml` to the repository root.

---

## Documentation

- `docs/architecture.md` — repository and product architecture
- `docs/cloudflare-cache-setup.md` — **required** Cloudflare settings for HTML cache + frontend login
- `docs/current-state.md` — technical baseline and known limitations
- `docs/new-product-checklist.md` — repository initialization workflow
- `docs/jed-submission-notes.md` — JED submission notes
- `qa/checklist.md` — Joomla installation and functional QA

Cloudflare HTML edge cache and Joomla frontend login only work together when
operators configure Respect Existing Headers plus the logged-in / Remember Me
bypass Cache Rule. See `docs/cloudflare-cache-setup.md`.

---

## Update Channel

- Releases: https://github.com/devartgr/devart-utils/releases
- Update stream: https://raw.githubusercontent.com/devartgr/devart-utils/main/update.xml
- Changelog: https://raw.githubusercontent.com/devartgr/devart-utils/main/changelog.xml
- Site: https://devart.gr

---

## License

GNU General Public License version 3 or later (`GPL-3.0-or-later`).

DevArt is not affiliated with or endorsed by the Joomla! Project or Open Source Matters, Inc.
Joomla! is a registered trademark of Open Source Matters, Inc.
