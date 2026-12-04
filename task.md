# Task List: BDC Central Command & Theater Updates

- [x] Build & deploy 24/7 Watchdog Daemon (`bdc_watchdog_daemon.py`) to `BDC-CC`
- [x] Add pause-flag fail-safe check to `Start_Watchdog_Silent.vbs`
- [x] Restrict Auto Gift Codes to active sync token accounts only
- [x] Display eligible vs. skipped gift code counts on dashboard & matrix
- [x] Remodel Central Command header into 2-row layout with dedicated Nav Bar
- [x] Lock Brian's Theater Schedule (`theater_manager.mjs`) to current month only (`eventKey === currentKey`)
- [x] Consolidate `🚀 Apps ▾` into cascading per-app submenus and remove all nav/settings duplicates
- [x] Re-organize 4 Dashboard Hubs cleanly (`Social`, `Whiteout Survival`, `Theater/GTA/Hogwarts`, `Core System`)
- [x] Run Tkinter GUI verification test and sync updated files to `BDC-CC`
- [x] Bump BDC Central Command to `v1.1.39`, execute Clean House across all nodes, and rebuild transfer zip
- [x] Add game section dividers (`Brian's Theater`, `GTA / Los Santos`, `Hogwarts`) inside Hub 3 card and bump to `v1.1.40`

# Task List: BDC Live Web Dashboard v10.3.0 Rollover

- [x] Audit repository for active `10.2.164` references and inspect existing uncommitted changes
- [x] Create formal implementation plan and initialize v10.3.0 rollover checklist
- [x] Clean house in `backups/` (strict 2-backup retention) and create pre-change project backup
- [x] Add strict `.99` patch/minor rollover rule under `## Automatic Versioning & Deployments` in `GEMINI.md`
- [x] Update active version strings/cache keys to `10.3.0` in `index.html`, `demo-bento.html`, `New.html`, and `sw.js`
- [x] Update `VERSION.json` (`version`, `lastUpdated`, prepended `latestChanges`) and prepend App Store style `CHANGELOG.md` entry (<= 10 words/bullet)
- [x] Run `scripts/verify_version_sync.mjs` and real headless Chrome (`puppeteer-core`) verification across `index.html`, `demo-bento.html`, and `New.html` (`375px`, `768px`, `1280px`)
- [x] Verify clean process/server shutdown, confirm uncommitted changes preserved (no commit/push), and close all tasks

# Task List: Finalize, Verify, Backup & Push BDC Live v10.3.0

- [x] Inspect `git status`, `git diff`, `CHANGELOG.md`, `GEMINI.md`, `VERSION.json`, HTML/SW files, and `backups/`
- [x] Create formal `implementation_plan.md` and initialize live `task.md` checklist
- [x] Merge duplicate `[1.1.47]` sections in `CHANGELOG.md` with App Store bullets (`<= 10` words) while keeping `[10.3.0]` and preserved notes
- [x] Update `GEMINI.md` to reference `\\BDC-CC` exclusively (never retired `\\DESKTOP-1CC6J72`) and keep `.99` rollover cap rule
- [x] Update `scripts/test_v10_3_0_rollover.mjs` assertions for merged `CHANGELOG.md` and `\\BDC-CC` `GEMINI.md` rules
- [x] Clean house (verify zero stray temp scripts/logs/`__pycache__`) and enforce strict 2-backup retention in `backups/`
- [x] Run `scripts/verify_version_sync.mjs` and headless Chrome (`puppeteer-core`) pre-delivery verification across `index.html`, `demo-bento.html`, and `New.html` (`375px`, `768px`, `1280px`)
- [x] Verify clean server/browser/process shutdown (zero lingering background processes)
- [x] Mark all tasks complete, commit with `v10.3.0 : Rolled BDC Live to 10.3.0 and added .99 rollover rule` + `Mini Summary:`, push to `origin main`, and confirm clean `git status`

# Task List: Fix BDC Live & Central Command Theater RSVP Counter Bug (v1.1.48 / v10.3.1)

- [x] Inspect root causes in Central Command (`v1.1.47`) and BDC Live (`index.html`, `New.html`, `demo-bento.html`)
- [x] Create formal `implementation_plan.md` and initialize `task.md`
- [x] Clean house and maintain strictly <= 2 backups before editing (local & `\\BDC-CC`)
- [x] Fix Central Command RSVP calculation (`sync_rsvp`, `off_next` override, `sync_schedule`) and bump to `v1.1.48`
- [x] Fix BDC Live `resolveUpcomingRsvp()` in `index.html` (and parity in `New.html` / `demo-bento.html`) and bump to `v10.3.1`
- [x] Update `VERSION.json`, `sw.js`, `BDC_Central_Command/CHANGELOG.md`, and root `CHANGELOG.md` (App Store style <= 10 words/bullet)
- [x] Run automated Python verification suite for Central Command `v1.1.48` (`active_ev + upcoming_ev + 🎟️ reaction` + GUI/engine checks)
- [x] Run `scripts/verify_version_sync.mjs` and automated headless Chrome (`puppeteer-core`) tests across `index.html`, `demo-bento.html`, and `New.html` (`375px`, `768px`, `1280px`)
- [x] Execute full Central Command Clean House Protocol across local and `\\BDC-CC` (and rebuild `\\BDC-CC\Users\Brian\Downloads\BDC_Central_Command_Transfer_Package.zip`, never touching `\\DESKTOP-1CC6J72`)
- [x] Close all background processes/servers, commit with `v10.3.1 : ...` + `Mini Summary:`, push to `origin main`, and check `\\BDC-CC` restart status

# Task List: Wire `theaterSync/ticketCounts` into BDC Live RSVP Counter (v10.3.2)

- [x] Inspect `index.html`, `New.html`, `demo-bento.html`, `sw.js`, `VERSION.json`, `CHANGELOG.md`, and `backups/`
- [x] Create formal `implementation_plan.md` and initialize `v10.3.2` checklist in `task.md`
- [x] Clean house in `backups/` (maintain strictly <= 2 backups) and create pre-change backup before editing
- [x] Wire `THEATER_STATE.ticketCounts` caching and `resolveUpcomingRsvp()` lookup/combination in `index.html`, `New.html`, and `demo-bento.html`
- [x] Bump BDC Live from `v10.3.1` to `v10.3.2` across `VERSION.json`, `index.html`, `demo-bento.html`, `New.html`, `sw.js`, and `CHANGELOG.md` (<= 10 words/bullet)
- [x] Run `scripts/verify_version_sync.mjs` and automated headless Chrome (`puppeteer-core`) verification (`index.html`, `New.html`, `demo-bento.html` at 375/768/1280px)
- [x] Clean up all background processes/servers, commit (`v10.3.2 : ...` + `Mini Summary:`), push to `origin main`, and close all tasks
