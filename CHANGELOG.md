## [10.3.7] - 2026-12-26
- Escaped untrusted fields across tickets, roster, and feeds.
- Replaced all interpolated inline onclick handlers with safe listeners.
- Hardened toast helpers against HTML script injection.
- Added safe URL scheme validation on repository links.
- Staged public-only assets inside GitHub Pages deploy workflow.
- Synced New.html and web dashboard cache to v10.3.7.

## [10.3.6] - 2026-12-24
- Updated GateKeeper default pool cap to 3,060 daily calls.
- Added per-key status chips inside AI Quota inspector modal.
- Showed active key marker and live 429 pool status.
- Upgraded web dashboard suite cleanly to version 10.3.6.

## [10.3.5] - 2026-12-23
- Redesigned AI Quota tab with four project micro-cards.
- Rebuilt AI Quota modal comparing projects side by side.
- Wired bot_status ai_projects_status with legacy fallback merge.
- Auto-zeroed stale project counts across PST midnight rollovers.
- Added Local GPU and Discord card modal footer.
- Added non-blocking Gemini telemetry to Theater and FunFact.
- Upgraded web dashboard suite cleanly to version 10.3.5.
- Verified layouts via headless Chrome across three viewports.

## [10.3.4] - 2026-12-23
- Added Row 3 AI Quota tab and inspector modal.
- Wired AI vision telemetry into existing bot status listener.
- Clarified daily Today labels across Firebase Quotas micro-cards.
- Made Firebase modal subtitles and health badge live dynamic.
- Upgraded web dashboard suite cleanly to version 10.3.4.
- Passed headless Chrome tests across desktop, tablet, mobile.

## [Watchdog 1.1.2] - 2026-12-20
- Moved daily Solitaire runner into pure Python Watchdog.
- Kept Solitaire un-suspended behind windows using HWND_BOTTOM.
- Eliminated PC Matic PowerShell script blocking popup.
- Auto-closes Solitaire after 20 minutes to save memory.

## [10.3.3] - 2026-12-09
- Prioritized active running bots over background per-bot cooldown holds.
- Guarded GateKeeper status and Bot Radar against active-bot cooldowns.
- Fixed Platform Health Audit status counting and error reporting.
- Upgraded web dashboard suite cleanly to version 10.3.3.
- Passed all automated headless Chrome verification test suites.

## [10.3.2] - 2026-12-03
- Wired per-movie ticketCounts into live Theater RSVP counter.
- Combined Event Tickets, Button Tickets, and Discord RSVPs cleanly.
- Prevented double-counting using per-movie maximum RSVP resolution.
- Upgraded web dashboard suite cleanly to version 10.3.2.
- Passed all automated headless Chrome verification test suites.

## [10.3.1] - 2026-12-03
- Fixed live Theater RSVP count during active movie screenings.
- Prevented stale zero schedule entries from hiding live RSVPs.
- Upgraded web dashboard suite cleanly to version 10.3.1.
- Passed all automated headless Chrome verification test suites.

## [1.1.48] - 2026-12-03
- Preserved Discord ticket emoji RSVPs while another movie plays.
- Synced combined RSVP counts across official schedule overrides.
- Included combined target event RSVPs inside live schedule items.
- Upgraded BDC Central Command suite to version 1.1.48.

## [10.3.0] - 2026-12-03
- Rolled web dashboard suite cleanly to version 10.3.0.
- Applied strict .99 patch rollover versioning policy.
- Synchronized cache keys, previews, and version registry metadata.
- Passed all automated headless Chrome verification suites.

## [1.90.17] - 2026-12-13
- Fixed bulk ticket booking crash (`newlyBookedCount` undefined error).
- Eliminated duplicate Theater Manager process on BDC-Command server.

## [1.1.47] - 2026-12-03
- Built Google Tasks Engine directly inside Central Command GUI.
- Added dark Google Tasks Studio panel with quota countdown.
- Removed standalone Tasks daemon and black console windows.
- Auto-greys Sorting Hat Quiz button during server restarts.
- Re-enables Sorting Hat Quiz button upon server recovery.
- Upgraded BDC Central Command suite to version 1.1.47.

## [10.2.164] - 2026-12-03
- Restored top MultiTimer board in Option A Bento preview.
- Upgraded web dashboard suite to version 10.2.164.
- Passed all automated headless Chrome verification suites.

## [10.2.163] - 2026-12-03
- Fixed Google Tasks quota limits across daemon and dashboards.
- Added Tasks daemon cache, mutex, and midnight backoff.
- Fixed Firebase bandwidth 401 errors with public read rules.
- Added standalone Option A Bento preview with Social Matrix.
- Upgraded web dashboard suite to version 10.2.163.
- Passed all automated headless Chrome verification suites.

## [10.2.162] - 2026-12-01
- Fixed stale live status hiding next scheduled theater movie.
- Merged Season Planner slate and published months cleanly.
- Replaced corrupted 36 movie count using official archive records.
- Calculated live theater open duration dynamically from launch date.
- Fixed next movie day countdown rounding for upcoming screenings.
- Upgraded web dashboard engine to version 10.2.162.
- Passed all automated headless Chrome test suites.

## [10.2.161] - 2026-11-20
- Added policy distinguishing bot cooldowns from true server crashes.
- Replaced offline banner with live amber cooldown countdown timer.
- Updated Gatekeeper server pill to show resting cooldown state.
- Synced Bot Operations Radar with parked cooldown server status.
- Upgraded web dashboard engine to version 10.2.161.
- Passed all automated headless Chrome test suites.

## [1.1.46] - 2026-11-27
- Fixed #bot-status config IDs so master status flips properly.
- Added live pinned status cards to Sorting Hat and Ticket Desk.
- Parallelized all Discord status updates for instant reboot sync.

## [1.90.16] - 2026-11-27
- Removed redundant dropdown from Theater schedule marquee message.
- Kept single clean Tickets button row with Box Office status.

## [1.1.45] - 2026-11-27
- Fixed Win32 shutdown hook resolving root window handle properly.
- Prioritized shutdown parameters so Discord updates before reboot exit.
- Added shutdown hook logging and live SendMessageW verification test.
- Upgraded BDC Central Command suite to version 1.1.45.

## [1.1.44] - 2026-11-27
- Added Windows reboot hook marking Theater Box Office offline.
- Auto-disables ticket buttons instantly when server restarts or shuts down.
- Upgraded BDC Central Command suite to version 1.1.44.

## [1.90.15] - 2026-11-27
- Added live online/offline Box Office status to theater schedule.
- Auto-disables Discord ticket buttons during server reboots or maintenance.
- Fixed Node v20 WebSocket fallback so ticket interactions respond.
- Added cloud dead-man's switch detecting hard server crashes automatically.

## [1.1.42] - 2026-11-17
- Added atomic Windows mutex preventing duplicate Central Command windows.
- Fixed daemon restart script race condition with Watchdog service.
- Upgraded BDC Central Command suite to version 1.1.42.

## [1.1.41] - 2026-11-17
- Deduplicated theater telemetry pushes to eliminate redundant database writes.
- Targeted official schedule endpoint to stop full database downloads.
- Cached theater sync responses to reduce polling bandwidth drain.
- Throttled Gatekeeper Discord sync to 15-minute background intervals.
- Cached gift code history to eliminate repetitive downloads.
- Purged abandoned debug dump from Brian's Theater database.
- Upgraded BDC Central Command suite to version 1.1.41.

## [10.2.160] - 2026-11-12
- Connected real-time Firebase RTDB telemetry to bandwidth deck.
- Instant WebSocket updates without manual page refreshes.
- Added live cloud endpoint fetch with static cache fallback.
- Fixed outdated bandwidth metrics on hosted web dashboard.
- Upgraded web dashboard engine to version 10.2.160.
- Passed all automated headless browser test suites.

## [10.2.159] - 2026-11-09
- Reduced API queue poll traffic with smart adaptive backoff.
- Shallow database checks prevent downloading empty request payloads.
- Calibrated Discord Gatekeeper report to 15-minute sync interval.
- Reduced Ticket Alert Communicator background polling frequency.
- Upgraded Central Command desktop suite to version 1.1.36.
- Prevented monthly Firebase database quota overage and lockouts.

## [10.2.158] - 2026-11-09
- Added Firebase Bandwidth Sentinel dual-tab deck to Row 3.
- Instant toggle between Google Tasks and Firebase quota meters.
- Live project gauges for Realtime Database and Hosting egress.
- Added 9-project Firebase fleet inspector modal with live tables.
- Automated midnight Discord DM picture report generator deployed.
- High-resolution dark-mode infographic card rendered via Chrome.
- Direct 1-click Discord DM dispatch from dashboard header.
- Upgraded web dashboard engine to version 10.2.158.
- Passed all automated browser and DOM test suites.

## [10.2.157] - 2026-11-01
- Fixed Google Tasks live sync engine and real-time updates.
- Defined global task counts renderer across all dashboard pages.
- Connected local daemon sync directly to dashboard task widgets.
- Added automatic OAuth token refresh for Google Tasks API.
- Recorded task list IDs for 1-click Google Tasks workspace.
- Added Google Tasks background daemon watchdog to Central Command.
- Upgraded web dashboard engine to version 10.2.157.
- Passed all automated browser and DOM test suites.

## [10.2.156] - 2026-10-16
- Added in-box audio toggle button to Court Stream box.
- Enabled 1-click dynamic audio unmuting directly inside feed.
- Added autoplay and fullscreen permission directives to stream iframes.
- Automated audio muting when opening fullscreen modal view.
- Protected in-box audio controls with click propagation isolation.
- Upgraded web dashboard engine to version 10.2.156.
- Passed all automated browser and DOM test suites.

## [10.2.155] - 2026-10-16
- Fixed upcoming movie attendance number in Brian's Theater box.
- Synced live RSVP counts dynamically from schedule array.
- Matched upcoming feature titles with live attendance records.
- Guarded attendance count against stale central command overwrites.
- Updated theater heartbeat loop to keep attendance synchronized.
- Upgraded web dashboard engine to version 10.2.155.
- Passed all automated browser and DOM test suites.

## [10.2.154] - 2026-10-14
- Moved all ticket descriptions and notes inside detail popup.
- Removed all raw message snippets from table cells.
- Removed inline resolution notes from all table views.
- Rendered clean FontAwesome Note button in details column.
- Updated card deck view with clean Note popup button.
- Unified ticket detail popups across all support desk pages.
- Upgraded web dashboard engine to version 10.2.154.
- Passed all automated browser and DOM test suites.

## [10.2.153] - 2026-10-14
- Added clean Note label under Ticket Alerts details column.
- Added full message popup modal for ticket descriptions.
- Compacted long messages with concise text preview snippets.
- Mirrored wosBDC clean note popup and readability UX.
- Integrated ticket resolution notes into the detail view.
- Added escape key and overlay click modal dismissal.
- Upgraded web dashboard engine to version 10.2.153.
- Passed all automated browser and DOM test suites.

## [10.2.152] - 2026-10-11
- Sandboxed timer iframe to block top navigation blanking redirects.
- Added persistent dark styling to html and body elements.
- Implemented global error boundary and unhandled rejection watchdogs.
- Throttled bot radar DOM mutations to eliminate memory thrashing.
- Cached bot active times to stop excessive disk writes.
- Safeguarded auto refresh engine against local and invalid URLs.
- Upgraded web dashboard engine to version 10.2.152.
- Passed all automated browser and DOM test suites.

## [10.2.151] - 2026-10-07
- Ported full Whiteout Survival Bot Radar into popup modal.
- Added dual-compartment active runner and cooldown hold queue.
- Added Alliance Bot Fleet and Account Login Safety grid.
- Renders all 17 alliance bot cards with live telemetry.
- Shows individual bot instance badges and login safety indicators.
- Live 1-second countdown timer and relative activity stamps.
- Upgraded web dashboard engine to version 10.2.151.
- Passed all automated browser and DOM test suites.

## [10.2.150] - 2026-10-07
- Restored continuous real-time listeners for live roster database.
- Connected real-time gift code and alts database listeners.
- Restored live token status badges and expiry countdowns.
- Unified Gatekeeper metrics calculation with Central Command counters.
- Updated modal and dashboard to refresh on tab focus.
- Upgraded web dashboard engine to version 10.2.150.
- Passed all automated browser and DOM test suites.

## [10.2.149] - 2026-10-07
- Added dedicated Bot Radar popup modal for fleet operations.
- Added Bot Radar button to Gatekeeper Roster modal header.
- Cleaned up Roster modal for focused chief and token auditing.
- Direct one-click Bot Radar launch from Gatekeeper bot bar.
- Interactive modal toggle between Roster and Bot Radar.
- Upgraded web dashboard engine to version 10.2.149.
- Passed all automated browser and DOM test suites.

## [3.9.6] - 2026-10-06
- Added Google Sign-In with official branded authentication button.
- Removed traditional email and password login form fields.
- Added automatic popup with seamless redirect fallback support.
- Enforced authorized administrator email account verification gatekeeper.
- Added session header bar with clean user sign-out.
- Bumping Cloud Admin portal engine to version 3.9.6.

## [10.2.148] - 2026-10-02
- Added bot fleet progress counter badge to Gatekeeper card.
- Displaying active account index over total roster count.
- Added dynamic fleet progress badge in Gatekeeper telemetry modal.
- Synchronized badge styling across active and cooldown bot states.
- Upgraded web dashboard engine to version 10.2.148.
- Synchronized all web assets and service workers to 10.2.148.
- Passed all automated browser and DOM test suites.

## [1.1.28] - 2026-10-01
- Added headless Chrome bridge for reliable Reddit intel scraping.
- Bypassed datacenter access blocks on community weekly updates.
- Updated Halloween event week intel for October first.
- Podium vehicle updated to verified Lampadati Cinquemila.
- Prize ride updated to verified Vapid Dominator GTT.
- Added triple rewards for Halloween Survivals and Slasher.
- In-place briefing rewrite updated in Discord weekly channel.
- Upgraded Central Command desktop engine to version 1.1.28.
- Enforced clean house protocol across all project paths.

## [1.65.0] - 2026-09-30
- Added dynamic Season Intermission mode when schedule concludes.
- Rendered high resolution gold Season Intermission graphic marquee.
- Display upcoming month lineup announcement on Discord marquee.
- Updated auditorium closed spotlight announcement in alerts channel.
- Added interactive portal and title suggestion action buttons.
- Gracefully removed empty reservation menus during intermission periods.
- Synchronized Season Intermission state across all machines.
- Enforced clean house and strict two-backup retention.

## [1.1.27] - 2026-09-24
- Upgraded Los Santos Weekly live scraper with flair queries.
- Added resilient proxy fallbacks for instant live intel updates.
- Updated podium vehicle to verified Ocelot Penetrator.
- Updated prize ride vehicle to Pegassi Zorrusso.
- Displaying free Elysian Island Nightclub and double rewards.
- Full bonus and discount parsing across weekly briefing feeds.
- Synchronized web portal and desktop datasets to active week.
- Upgraded Central Command desktop control center to version 1.1.27.
- Synchronized latest release files and shortcuts across all machines.

## [1.1.26] - 2026-09-24
- Redesigned Los Santos Weekly to rewrite messages in-place.
- Keeping channel spotless with strictly one active briefing message.
- Added in-place message rewriting for weekly reset holding notices.
- Ingested verified September twenty-fourth Nightclubs Week event intel.
- Displaying free Elysian Island Nightclub and double rewards.
- Removed obsolete date filters preventing fresh Thursday data ingestion.
- Upgraded Central Command desktop control center to version 1.1.26.
- Synchronized latest release files and shortcuts across all machines.

## [10.2.147] - 2026-09-20
- Permanently eliminated infinite auto-reload loops across dashboard.
- Enforced strict single-reload guard for each version release.
- Added fifteen-minute cooldown protection between automatic reloads.
- Shielded local environments from remote git version mismatches.
- Upgraded web dashboard engine to version 10.2.147.
- Synchronized all web assets and service workers to 10.2.147.

## [10.2.146] - 2026-09-20
- Optimized Realtime Database listeners to save 95% network bandwidth.
- Converted full alliance roster tree streams to single fetches.
- Converted user profile database streams to on-demand loads.
- Prevented redundant background broadcasts to active browser sessions.
- Upgraded web dashboard engine to version 10.2.146.

## [1.1.25] - 2026-09-20
- Built dedicated 24/7 background gateway daemon for HouseKeeper.
- Added auto-reconnect with exponential backoff and heartbeat recovery.
- Automated HouseKeeper daemon auto-launch inside Central Command startup.
- Added Restart HouseKeeper Bot command to settings menu.
- Integrated Brian's Theater Manager Bot permanent background service.
- Automated background calendar sync runs continuously every fifteen minutes.
- Added one-click theater sync command to apps menu.
- Added theater bot restart control to settings menu.
- Graceful background daemon process termination on application shutdown.
- Centralized daemon execution logging to dedicated theater service log.
- Resolved Discord interactive button timeout for Brian's Theater Bot.
- Multi-source token resolution hardened across environment variables and configs.
- Replaced stale Gatekeeper webhook with active Alliance Gatekeeper channel.
- Restored general notification webhooks with active moderator channel webhook.
- Synchronized headless browser rendering libraries across all host environments.
- Reconciled full Sorting Hat oracle suite across all deployment folders.
- Verified all bots and webhooks with automated end-to-end audit.
- Updated Central Command desktop control center to version 1.1.25.
- Cleaned house and synchronized shortcuts across desktop environments.
- Added chronological version sorting to guarantee newest version launch.
- Created silent launcher eliminating command prompt popups on boot.
- Automated Task Scheduler installer with twenty-second network readiness delay.
- Switched task scheduler setup from legacy XML to native PowerShell.
- Added interactive terminal pause so setup results remain visible.
- Added clean task uninstaller script for hassle-free removal.
- Synchronized all auto-start launcher scripts across local and remote.

## [10.2.145] - 2026-09-20
- Autonomous self-updating engine updates smoothly hands-free.
- Zero mouse or keyboard interaction required for updates.
- Eliminated all blocking update banners and click prompts.
- Automatic 5-second countdown refreshes and purges obsolete cache.
- Pauses reload countdown automatically while user is typing.
- Synchronized all web assets and service workers to 10.2.145.

## [10.2.144] - 2026-09-20
- Disabled forced page reloads for seamless background updates.
- Preserves fullscreen display and uninterrupted stream playback.
- Replaced intrusive update banner with discrete corner status pill.
- Prevents infinite reload loops and keyboard click lockouts.
- Built automated version sync validator for future proofing.
- Synchronized all web and cache versions to 10.2.144.

## [10.2.143] - 2026-09-20
- Purged internal tools and daemons from public repo.
- Removed legacy test scripts and duplicate web dashboards.
- Secured client API key strings against automated scanning.
- Strengthened gitignore rules to protect internal assets.
- Production web assets streamlined for optimal deployment.

## [10.2.142] - 2026-09-18
- Connected real-time GTA Weekly Status telemetry from Firebase database.
- Added subtle toaster alert for pending weekly event intel.
- Added warning toaster banner for event intel ingestion errors.
- Automatically dismisses toaster alert once weekly intel is synced.
- Upgraded web dashboard engine to version 10.2.142.

## [1.1.24] - 2026-09-18
- Separated The Sorting Hat onto its own dedicated bot.
- Reserved HouseKeeper bot exclusively for server caretaker operations.
- Self-contained Sorting Hat engine bundled directly into Central Command.
- Full offline server resiliency when main workstation is powered off.
- Synchronized latest ceremony quiz, house dialogue, and 4K assets.
- Automatic daemon process supervision with zero broken pipe crashes.
- Updated Central Command desktop control center to version 1.1.24.
- Cleaned house and synchronized shortcuts across desktop environments.

## [1.1.23] - 2026-09-18
- Added 3-layer Watchdog alerting for Los Santos Weekly Manager.
- Desktop floating toast alerts on sync or dispatch failures.
- Dedicated GTA Weekly category added to persistent Alert Center.
- Color-coded status pills display real-time live health badges.
- Dialog header shows last check timestamp and diagnostics.
- Automated Discord holding notice deploys when intel is pending.
- Holding notices automatically purge upon verified briefing delivery.
- Published live telemetry schema for BDClive portal toaster alerts.
- Upgraded Central Command desktop control center to version 1.1.23.
- Cleaned house and synchronized shortcuts across desktop environments.

## [1.1.22] - 2026-09-18
- Upgraded Los Santos Weekly Manager with Stale Prevention Gate.
- Fixed data ingestion loop and cloud synchronization failures.
- Verified active Gunrunners Week bonuses, discounts, and showroom cars.
- Added free Grapeseed Bunker and Dominator ASP podium vehicle.
- Multi-source community scraper prevents rate limit blocks.
- Added one-click Fetch and Dispatch button to manager dialog.
- Automatically purges previous briefings before posting active updates.
- Upgraded Central Command desktop control center to version 1.1.22.
- Cleaned house and synchronized shortcuts across desktop environments.

## [10.2.141] - 2026-09-16
- Hard-blocked infinite auto-refresh loops with permanent reload flags.
- Removed commit message regex parsing from update detector.
- Update banners now check official version registry exclusively.
- Prevented background commit titles from triggering reload countdowns.
- Upgraded web dashboard engine to version 10.2.141.

## [10.2.139] - 2026-09-16
- Completely disconnected Google Tasks sync from Google Apps Script.
- Eliminated cloud UrlFetch quota limits and periodic script errors.
- Background Python daemon pushes directly to Firebase database.
- Manual sync button queries local daemon with zero quota.
- Automated trigger self-deletion permanently stops failing cloud executions.
- Upgraded web dashboard engine to version 10.2.139.

## [10.2.138] - 2026-09-16
- Built embedded local HTTP server for zero-latency manual sync.
- Continuous thirty second background polling keeps tasks real-time.
- Instant dual-engine sync queries local daemon before cloud fallback.
- Bypassed quota exhausted Google Apps Script for reliable updates.
- Integrated background task daemon auto-start into Central Command launcher.
- Upgraded web dashboard engine to version 10.2.138.

## [10.2.137] - 2026-09-15
- Built direct Google Tasks API sync daemon with zero quotas.
- Fixed Google Apps Script quota exhaustion with smart response caching.
- Real Google Tasks numbers now synchronize directly to Firebase.
- Eliminated frozen counts by correcting hidden task query filtering.
- Calibrated My Tasks count to live authentic Google total.
- Upgraded web dashboard engine to version 10.2.137.

## [10.2.136] - 2026-09-15
- Instant live task sync triggers immediately upon dashboard load.
- Automatically syncs tasks whenever returning to the dashboard tab.
- Shortened foreground task auto-sync interval to sixty seconds.
- Live Google Tasks counts refresh dynamically without manual intervention.
- Resolved update alert loop by syncing internal version constant.
- Added automatic loop guard preventing repeated refresh cycles.
- Updated web dashboard engine to version 10.2.136.

## [1.1.21] - 2026-09-15
- Bundled full Hogwarts Sorting Hat suite inside Central Command.
- Server runs 100% self-contained without needing remote PC.
- Direct Node process spawning eliminates network path script errors.
- Automatically writes real-time daemon logs to dedicated file.
- Bundled complete 4K house crests and ceremony assets.
- Upgraded Central Command desktop control center to version 1.1.21.
- Cleaned house and synchronized shortcuts across desktop environments.

## [1.1.20] - 2026-09-15
- Added Hogwarts Sorting Hat daemon supervisor to Central Command.
- Live status badge with Start, Restart, and Stop controls.
- Added one-click button to re-render 4K banquet card.
- Puppeteer generates and posts 4K standings to Great Hall.
- Broadcasts public ceremony sorting proclamations to Great Hall.
- Mentions sorted students with color-coded house herald embeds.
- Attaches official high-resolution 4K house crests to announcements.
- Automatically refreshes pinned standings card after every sorting.
- Linked Unsorted onboarding role to automated ceremony redirection.
- Moved Sorting Hat channel directly into Hogwarts Castle category.
- Deployed permanent Sorting Ceremony station card in Sorting Hat.
- Configurable auto-start daemon toggle when Central Command boots up.
- Dedicated Hogwarts Control Center modal dialog with house radar.
- Background watchdog updates daemon status badge in real time.
- Upgraded Central Command desktop control center to version 1.1.20.
- Cleaned house and synchronized shortcuts across desktop environments.

## [1.1.19] - 2026-09-15
- Grouped Alliance token health report by Chief and attached fleet.
- Compact two-column fleet grid displays alts side by side.
- Summary banners highlight active and action-required accounts per Chief.
- Action Required section prominently isolates broken tokens at top.
- Email report height reduced by sixty percent for admins.
- Upgraded Central Command desktop control center to version 1.1.19.
- Cleaned house and synchronized shortcuts across desktop environments.

## [1.1.18] - 2026-09-15
- Added live Hogwarts House standings widget to Central Command.
- Added one-click button to sync houses directly to Discord.
- Scans guild member roles across all four Hogwarts houses.
- Patches pinned Great Hall Discord leaderboard embed in real time.
- Integrated Hogwarts sync into Sweeps and Apps menu dropdowns.
- Upgraded Central Command desktop control center to version 1.1.18.
- Cleaned house and synchronized shortcuts across desktop environments.

## [1.1.17] - 2026-09-15
- Filters banned and departed players from token health scans.
- Excludes non-active members from email action required alerts.
- Added dedicated badge and section for excluded departed accounts.
- Ensures Gatekeeper expired counter only tracks active alliance members.
- Upgraded Central Command desktop control center to version 1.1.17.
- Cleaned house and synchronized shortcuts across desktop environments.

## [1.1.16] - 2026-09-14
- Automatically deletes previous weekly briefings before posting new updates.
- Keeps gta weekly channel clean with zero duplicate clutter.
- Captures and tracks message IDs for future release replacements.
- Automated live Google Tasks sync every sixty seconds in background.
- Pushes fresh Google Tasks counts directly to Firebase database.
- Added manual sync button to Central Command settings menu.
- Upgraded Central Command desktop control center to version 1.1.16.
- Cleaned house and synchronized shortcuts across desktop environments.

## [10.2.135] - 2026-09-14
- Added interactive one-click Google Tasks live sync button.
- Calibrated total task counter to count on-screen categories.
- Cleaned up task box layout for maximum visual clarity.
- Live task sync age badge shows real-time freshness.
- Periodic auto-sync keeps tasks fresh during active dashboard sessions.
- Updated web dashboard engine to version 10.2.135.

## [1.1.15] - 2026-09-14
- Fixes stale cloud data locking Los Santos weekly manager.
- Discovers active Discord webhook for the gta weekly room.
- Automatically posts new weekly briefings upon Thursday resets.
- Added one-click Fetch & Dispatch button in manager dialog.
- Upgraded Central Command desktop control center to v1.1.15.
- Cleaned house and synchronized shortcuts across desktop environments.

## [1.1.14] - 2026-09-14
- Cross-references official theater schedule before picking upcoming screening.
- Prevents missing Discord events from skipping scheduled movies.
- Prioritizes verified screening start dates over distant events.
- Upgraded Central Command desktop control center to v1.1.14.
- Cleaned house and synchronized shortcuts across desktop environments.

## [10.2.134] - 2026-09-14
- Synchronized upcoming movie titles with accurate countdown timers.
- Prioritizes official theater schedule over distant Discord calendar.
- Fixed movie title and countdown decoupling on dashboard.
- Updated web dashboard engine to version 10.2.134.

## [1.0.68] - 2026-09-13
- Discovers current portal build version dynamically for quick templates.
- Quick template button automatically inserts up-to-date release tags.
- Upgraded BDC Ticket Alert Communicator desktop app to v1.0.68.

## [10.2.133] - 2026-09-13
- Added live bot execution status directly to Gatekeeper card.
- Live ticking countdown timer shows remaining cooldown rest seconds.
- Shows active running bot name and routine task phase.
- Displays standby and halted states across fleet radar components.
- Updated web dashboard engine to version 10.2.133.

## [1.1.13] - 2026-09-13
- Auto-starts sync engine on boot without manual button clicks.
- Broadcasts real-time heartbeat telemetry to Firebase every fifteen seconds.
- Emits instant shutdown beacon when closing Central Command gracefully.
- Added Windows Startup auto-launch shortcut for seamless reboot recovery.
- Upgraded Central Command desktop control center to version 1.1.13.
- Cleaned house and synchronized shortcuts across desktop environments.

## [10.2.132] - 2026-09-13
- Added Central Command status badge to Gatekeeper widget header.
- Instant visual alert triggers if Central Command goes offline.
- Added live Central Command status badge to Gatekeeper radar.
- Combined multi-system alerts detect Hub, Server, and CC states.
- Updated web dashboard engine to version 10.2.132.

## [1.1.12] - 2026-09-07
- Added automated Snapchat Business portal subscriber scraper.
- Uses isolated browser profile for quiet background data extraction.
- One-time login keeps session cookies active for sweeps.
- Auto-syncs extracted follower metrics across LAN and Firebase.
- Added 1-click scraper launcher button inside Token Manager.
- Added Snapchat portal scraper commands across application menus.
- Upgraded Central Command desktop control center to version 1.1.12.
- Cleaned house and synchronized shortcuts across desktop environments.

## [1.1.11] - 2026-09-07
- Added standalone Fast PC Token Manager desktop GUI tool.
- Instant portal links open credential dashboards in fast browser.
- Host server automatically detects and hot-reloads updated credentials.
- Triggered automatic token health audit upon credentials update.
- Added manual token reload command to Settings menu.
- Upgraded Central Command desktop control center to version 1.1.11.
- Cleaned house and synchronized shortcuts across desktop environments.

## [1.1.10] - 2026-09-07
- Decoupled GitHub Pipeline discovery from Central Command engine.
- Removed background auto-discovery daemon from desktop application.
- Upgraded Central Command desktop control center to version 1.1.10.
- Cleaned house and synchronized shortcuts across desktop environments.

## [1.1.09] - 2026-09-07
- Added instant Chief list reload to gift redemption matrix.
- Filtered banned and departed accounts from redemption matrix table.
- Delivery progress bar dynamically tracks active alliance chiefs.
- Added right-click context menu to mark accounts left or banned.
- Added live Chief roster reload to Central Command menu bar.
- Upgraded Central Command desktop control center to version 1.1.09.
- Cleaned house and synchronized shortcuts across desktop environments.

## [10.2.131] - 2026-09-07
- Excluded banned and departed accounts from Gatekeeper chief counts.
- Reconciled active roster to exactly thirty-six live chiefs.
- Added dedicated Left and Banned modal filter tabs.
- Prevented inactive accounts from skewing game sync counters.
- Updated web dashboard engine to version 10.2.131.

## [1.1.08] - 2026-09-07
- Added add dates to promo codes in Redemption Matrix.
- Rendered formatted date badges beside codes in matrix catalog.
- Active codes in Gatekeeper report now show formatted dates.
- Upgraded Central Command desktop control center to version 1.1.08.
- Cleaned house and synchronized shortcuts across desktop environments.

## [1.1.07] - 2026-09-07
- Sorted active promo perks by recency in Gatekeeper report.
- Newest active codes now display immediately with accurate claims.
- Upgraded Central Command desktop control center to version 1.1.07.
- Cleaned house and synchronized shortcuts across desktop environments.

## [10.2.130] - 2026-09-07
- Added live Bot Hub and Server status to Gatekeeper.
- Instant visual alert triggers if Bot Server goes offline.
- Instant visual alert triggers if Bot Hub goes offline.
- Added full Bot Operations Radar panel inside Gatekeeper modal.
- Live cooldown timer counts down during automation breaks.
- Gatekeeper card border glows red during emergency bot halts.
- Updated web dashboard engine to version 10.2.130.

## [10.2.129] - 2026-09-06
- Connected Cinema Box to dedicated Brian's Theater database.
- Live movie and TV counts now sync in real time.
- Central Command dual-patches both databases with authenticated sync.
- Repaired MoviesTracker to stream from dedicated theater database.

## [1.1.06] - 2026-09-06
- Added dual database patch for Brian's Theater and livecounters.
- Cleaned house across local and remote desktop distribution folders.

## [10.2.128] - 2026-09-05
- Added 3x triple and 4x quad pipeline ticker modes.
- Upgraded density switcher to select between 1x, 2x, 3x, 4x.
- Displays up to four active repositories simultaneously with zero overflow.
- Automatically remembers chosen density preference across browser sessions.

## [10.2.127] - 2026-09-05
- Restored strict 1-hour max active pipeline window.
- Pipeline no longer shows repos pushed 2+ hours ago.
- Old repos cleanly show "All Pipelines Up to Date."

## [10.2.126] - 2026-09-05
- Added Brian's Theater to GitHub Pipeline auto-discovery system.
- Added 1-click Launch button for web applications in pipeline.
- Synchronized organization auto-discovery with live Firebase database listener.
- Updated default repository catalog with Brian's Theater project.
- Upgraded web dashboard to version 10.2.126.

## [1.1.05] - 2026-09-05
- Universal GitHub API integration auto-discovers all member repositories.
- Added background auto-discovery sweep every 5 minutes.
- Added manual GitHub auto-discovery sweep trigger to Central Command.
- Bundled discovery daemon directly into Central Command distribution package.
- Purged superseded version files across local and network drives.
- Synchronized desktop shortcuts and transfer package for v1.1.05.

## [10.2.125] - 2026-09-05
- Added toggle to hide and show Twitch studio chat.
- Stream player automatically expands to full width when hidden.
- Added quick collapse button inside stream chat header.
- Added right-edge mini tab to restore chat with click.
- Added keyboard shortcut C to toggle chat visibility.
- Automatically remembers your chat visibility preference across visits.
- Updated Twitch broadcast studio engine to version 10.2.125.

## [10.2.124] - 2026-09-05
- Separated followers, views, and tasks into dedicated tracking boxes.
- Added dedicated tasks added, completed, and net delta tracking.
- Fixed movie reviews being mistakenly classified as view metrics.
- Prevented task counters from polluting follower and view statistics.
- Added dedicated tasks filter button in activity log toolbar.
- Added test buttons for simulating adding and completing tasks.
- Added distinct purple badge styling for task activity items.

## [10.2.123] - 2026-09-05
- Separated follower and views tracking into dedicated KPI boxes.
- Added dedicated follower gains, losses, and net change tracking.
- Added dedicated views gains, losses, and net change tracking.
- Added instant filter buttons for followers only and views only.
- Added test buttons for simulating follower and view changes.
- Filtered task counters out of follower activity change logs.
- Added color-coded badges to differentiate followers and views.

## [1.1.04] - 2026-09-04
- Eliminated duplicate Gatekeeper report messages in Discord alerts channel.
- Purged older duplicate message and restored single live report.
- Added multi-tier cloud-first message ID resolution via Firebase.
- Automated channel-wide duplicate message detection and instant cleanup sweep.
- Added resilient 404 recovery before posting new messages.
- Upgraded Central Command desktop application to version 1.1.04.
- Cleaned and deployed shortcuts and transfer packages across systems.

## [1.1.03] - 2026-09-04
- Added 1-tap Discord Event RSVP link to movie cards.
- Dynamically links directly to active scheduled movie event.
- Added automatic emoji reaction RSVP tracking in Discord channel.
- Merged emoji reactions and event attendees into confirmed list.
- Automatically adds ticket reaction to movie alert cards.
- Upgraded Central Command desktop application to version 1.1.03.
- Cleaned and deployed shortcuts and transfer packages across systems.

## [10.2.122] - 2026-09-04
- Synchronized Brian's Theater box with Discord and Central Command.
- Prioritized live Central Command nextTitle over outdated static schedule.
- Both dashboard and Central Command now show Neighbors upcoming.

## [1.1.02] - 2026-09-04
- Built dynamic multi-event schedule push in Central Command.
- Upgraded Central Command desktop engine to version 1.1.02.
- Cleaned and deployed shortcuts and transfer packages across systems.

## [1.1.01] - 2026-09-04
- Separated Now Playing and Up Next cards in Central Command.
- Displays live movie title alongside upcoming feature and RSVPs.
- Updated Central Command desktop application to version 1.1.01.
- Cleaned and synchronized desktop shortcuts and deployment packages.

## [10.2.121] - 2026-09-04
- Fixed Brian's Theater box showing currently playing movie in Up Next.
- Added live movie auto-detection with remaining runtime countdowns.
- Properly separated active movies from upcoming scheduled features.

## [10.2.120] - 2026-09-03
- Fixed Twitch popup embed restrictions for bdclive.github.io domain.
- Added multi-channel studio switcher supporting BrianDivaCox and Javaggz.
- Created dedicated Live_Java broadcast deck with dual stream view.
- Added 1-click Mine and Java launch buttons on dashboard.

## [10.2.119] - 2026-09-03
- Restored real-time GitHub Pipeline WebSocket stream and live ticker.
- Prevented idle pipeline states by displaying all tracked repositories.
- Upgraded multi-organization discovery including BDCvault, bdclive, and wosbdc.

## [10.2.118] - 2026-09-03
- Replaced cluttered Grand Totals buttons with clean Options dropdown.
- Unified Follower Log, Glow Test, and Audio controls.
- Added auto-closing dropdown menu with cyber-glass styling.

## [10.2.117] - 2026-09-03
- Added Follower Activity & Change History Log modal.
- Displays timestamps, gains, losses, and net follower delta.
- Added 45-second persistent change badge to platform cards.
- Lengthened follower glow animation to 3.5 seconds.
- Added floating follower activity notification toast banners.
- Fixed Tasks Box total to show displayed categories sum.

## [10.2.116] - 2026-09-02
- Added Google Tasks 13-category live breakdown modal.
- Shows all lists including Movie Reviews and Photos Needed.
- Added 1-click links to open individual task lists.

## [10.2.115] - 2026-09-02
- Unified update alert banner states into single cohesive engine.
- Guaranteed hands-free 5-second countdown on all update alerts.
- Added distinct cloud deployment progress indicator badge.

## [10.2.114] - 2026-09-02
- Fixed Task Box Total to show all 72 tasks.
- Synchronized real-time Google Tasks updates across all lists.
- Added neon glow pulses to Task Box upon changes.

## [10.2.113] - 2026-09-02
- Added 1-click Test Glow Wave across all 9 platforms.
- Added individual platform glow and chime test buttons.
- Added 1-click Test Glow button in Grand Totals header.
- Simulates live +1 follower change and neon glow pulse.

## [10.2.112] - 2026-09-02
- Restored hands-free 5-second auto-refresh countdown timer.
- Auto-refreshes updates without needing mouse click.
- Pauses countdown automatically while actively typing in forms.
- Preserves and restores active popup modals across updates.

## [10.2.111] - 2026-09-02
- Added celebratory ascending Web Audio chime for follower gains.
- Added gentle descending chime for follower count losses.
- Added bright neon glow pulse on updated follower cards.
- Integrated Follower Chimes audio toggle button and test preview.
- Follower audio and pulse synchronized across all 9 platforms.

## [1.1.00] - 2026-09-02
- Added automatic comma formatting to all numbers in GUI.
- Formatted social followers, view counts, and stream statistics.
- Formatted server request counts, queues, and system telemetry.
- Formatted GTA matrix payouts and grinder financial metrics.
- Added dynamic Thursday-to-Thursday GTA weekly event calculation.
- Added active weekly dates to Gaming Hub dashboard card.
- Added multi-tiered cloud sync for live GTA Online updates.
- Automated periodic background checks for weekly Los Santos updates.
- Added live Furnace Upgrades section to Gatekeeper Discord report.
- Dynamically displays detected furnace upgrades and chief names.
- Synchronized live maintenance audit timestamps in Gatekeeper report.
- Added 30-day dynamic recency filter for member signups.
- Removed obsolete hardcoded signups fallback from Gatekeeper report.
- Accurately displays newest signups with date and stable status.
- Synchronized September 3-10 GTA Online weekly event data.
- Updated podium vehicle to Declasse Impaler SZ.
- Updated LS Car Meet prize ride to Karin Woodlander.
- Added automatic cloud refresh on Thursday rollover detection.
- Filtered banned and departed members across all systems.
- Excluded banned accounts from maintenance sweeps and audits.
- Excluded banned accounts from Gatekeeper reports and upgrades.
- Purged ghost duplicate numeric entries from live roster.
- Deployed Central Command v1.1.00 across all systems.

## [1.0.99] - 2026-09-02
- Fixed false upgrade detection on accounts with Unknown level.
- Synchronized live furnace levels for all alliance alt accounts.
- Enforced strict valid level comparison before triggering upgrade emails.
- Deployed Central Command v1.0.99 across all systems.

## [1.0.98] - 2026-08-24
- Fixed mojibake encoding in live Century Games bridge.
- Fixed Unknown furnace levels for pre-Fire Crystal accounts.
- Enforced UTF-8 encoding across all bridge subprocess streams.
- Sanitized chief names across email reports and Firebase.
- Fixed Apps Script default email dispatching bug.
- Throttled automated token scan emails to 24 hours.
- Deployed Central Command v1.0.98 across all systems.

## [1.0.97] - 2026-08-22
- Maintenance sweep now hits live Century Games API.
- Added token-authenticated bridge route for accurate data.
- Added public unsigned player-info fallback (no token needed).
- Sweep logs now show live source per chief (🔑🌐💾).
- Furnace upgrades and name changes now auto-detected.

## [10.2.110] - 2026-08-22
- Fixed JavaScript variable scope in dashboard popup modal.
- Added animated toast notifications for 1-click Game ID copying.
- Added smooth vertical scrolling to modal container layout.
- Verified zero console errors across all dashboard views.

## [10.2.109] - 2026-08-22
- Synchronized in-dashboard ticket modal with all standalone desk features.
- Defaulted in-dashboard ticket popup to Open Queue on load.
- Added floating multi-select bulk actions inside dashboard modal.
- Added table and card deck density switcher to modal.
- Added 1-click resolution notes dialog inside dashboard modal.
- Enlarged popup modal typography and row padding for readability.

## [10.2.108] - 2026-08-22
- Scaled up typography and font sizes for human eyes.
- Increased table row spacing and badge readability.
- Enlarged KPI metric values and card layouts.
- Expanded form inputs and action buttons for easier tapping.

## [10.2.107] - 2026-08-22
- Defaulted Ticket Desk to Open Queue on initial load.
- Added streamlined 3-tab layout for active and archived tickets.
- Added floating multi-select bulk actions bar for tickets.
- Added compact table and visual card deck view switcher.
- Added 1-click Game ID copy and resolution notes modal.

## [10.2.106] - 2026-08-22
- Added dedicated full-page Ticket Alerts and Support Desk.
- Added standalone clean URL path for ticket desk.
- Integrated live audio synthesizer and telemetry controls.
- Added fullscreen desk launcher button in ticket modal.

## [10.2.105] - 2026-08-22
- Added direct deep-linking for ticket popup modal.
- Added automatic hash and URL parameter popup launcher.

## [1.0.96] - 2026-08-21
- Added Commander Brian account badges and top-row sorting.
- Added live real-time member and Game ID search bar.
- Sanitized character nicknames across all alliance roster views.

## [1.0.95] - 2026-08-21
- Added interactive Gift Code and Alliance Redemption Matrix.
- View exact Chiefs and Alts claiming each gift code.
- Added live delivery progress bars and timestamps per account.
- Added 1-click re-delivery and code status toggle buttons.

## [1.0.94] - 2026-08-21
- Added rich Alert Center cards for gift code deliveries.
- Added instant alerts for expired and discarded codes.
- Optimized Century Games claim parser for all response types.
- Auto-aborts sweeps on expired codes to prevent spam.

## [1.0.93] - 2026-08-21
- Fixed gift code JSON decode error handling and validation.
- Added resilient API fallbacks for Century Games server responses.
- Updated gift code API hostnames across background services.

## [1.0.92] - 2026-08-21
- Added 100% automated Alliance-wide gift code delivery.
- Auto-claims all active promo codes for entire roster.
- Delivers gift rewards directly to in-game mailboxes.
- Added manual 1-click Alliance delivery trigger.

## [1.0.91] - 2026-08-21
- Integrated real-time WoSTools gift code API database.
- Added auto-discovery for live community-reported reward codes.
- Enrolled 6 new active gift codes automatically.
- Preserved case-sensitive promo codes during redemption.

## [1.0.90] - 2026-08-20
- Fixed literal newline escape character in log output.
- Ensured every log entry prints on clean separate lines.
- Stripped repetitive prefix brackets for cleaner activity logs.

## [1.0.89] - 2026-08-20
- Added clean word-wrap so logs never cut off.
- Added smart auto-pause when scrolling up through history.
- Added mousewheel scrolling support across activity log feed.
- Polished activity feed layout with clean category badges.

## [1.0.88] - 2026-08-20
- Added live real-time CPU usage and RAM telemetry tracking.
- Added live CPU and memory load progress bars.
- Integrated system resource dashboard in Core System hub.

## [1.0.87] - 2026-08-20
- Updated all Discord channel labels to #wos-alerts.
- Added Alert Center notifications for Whiteout furnace upgrades.
- Fixed false upgrade counts when session tokens expire.

## [1.0.86] - 2026-08-20
- Added Verified Active Tokens table to email health report.
- Added token expiration days countdown for all active Chiefs.
- Polished email summary tables with green active status indicators.

## [1.0.85] - 2026-08-20
- Added live error counter on Web API Server card.
- Added instant visual error warnings for API health.

## [1.0.84] - 2026-08-20
- Added dynamic host storage and drive space telemetry tracking.
- Added Storage & Disk Analyzer app with progress bars.
- Added automated low-disk space alerts for host computers.
- Integrated live disk storage status into Core System hub.

## [1.0.83] - 2026-08-20
- Added automated GUI verification suite testing all four tabs.
- Fixed webhook resolution method in Los Santos engine.
- Verified full rendering of all input fields and buttons.

## [1.0.82] - 2026-08-20
- Fixed widget packing order so paste buttons never disappear.
- Enhanced high-contrast text inputs with vivid blue focus outline.
- Optimized dialog dimensions for full-screen and laptop visibility.

## [1.0.81] - 2026-08-20
- Added top banner shortcut directly to #gta-weekly broadcaster.
- Added direct 1-click room setup and paste actions.
- Terminated stale background GUI processes for clean updates.

## [1.0.80] - 2026-08-20
- Redesigned Action Bar with prominent Save, Test, and Dispatch.
- Expanded dialog dimensions for clear button layout.
- Grouped Discord controls into a single intuitive control bar.

## [1.0.79] - 2026-08-20
- Fixed keyboard focus across all GTA manager input fields.
- Added direct 1-click paste button for webhook URLs.
- Unlocked full editing inside the weekly message preview box.
- Added instant focus capture upon opening dialog windows.

## [1.0.78] - 2026-08-20
- Added dedicated #gta-weekly Discord channel targeting and broadcaster.
- Added customizable bot display name and avatar picture controls.
- Added quick avatar presets for GTA V and Customs.
- Added instant Discord connection test ping button.
- Integrated GTA webhook management into Central Command token manager.

## [1.0.77] - 2026-08-20
- Added Los Santos Weekly Manager with Thursday reset countdown.
- Added Grinder's Profit Matrix with tier-ranked payouts and hourly rates.
- Added interactive 2-Hour Grind Session payout calculator.
- Added 1-click Discord weekly briefing and matrix broadcaster.
- Added live podium car status and force-fetch sweeps.

## [1.0.76] - 2026-08-20
- Scaled up all metric and hub fonts for high visibility.
- Added structured Smart Activity Console with rich color tags.
- Added quick category filters for game, social, and discord.
- Added log action bar with pause scroll and copy.
- Enhanced window geometry with comfortable card padding and spacing.

## [1.0.75] - 2026-08-20
- Added categorized BDC Alert Center popup with custom tabs.
- Added floating cyber-glass toast banner notifications with auto-dismiss.
- Integrated System Tray background minimization with right-click controls.
- Added master and per-category notification mute toggle switches.
- Integrated crash watchdog with automatic Web API server recovery.
- Added live ticket alert notifications from Communicator desk.
- Added live alerts for discovered gift codes and upgrades.

## [1.0.74] - 2026-08-20
- Consolidated 18 cluttered boxes into 4 clean Command Hubs.
- Added live Last Update timestamps across all engine cards.
- Added real-time countdown timers for all upcoming scheduled runs.
- Unified social media counters with clear follower and view labels.
- Streamlined Whiteout Survival automation telemetry into one dedicated panel.
- Enhanced Discord deck with scheduled event and attendee tracking.
- Grouped core API server health and host system uptime.

## [10.2.98] - 2026-08-19
- Synced client app version constant to eliminate update prompt.
- Resolved recurring update notification banner on dashboard load.

## [10.2.97] - 2026-08-19
- Shifted timer clocks up to eliminate top empty gap.
- Trimmed timer box height to fit clocks snugly.

## [10.2.96] - 2026-08-19
- Reverted timer stage container height to standard.
- Restored master deck padding baseline.

## [10.2.95] - 2026-08-19
- Shaved timer stage box height for compact view.
- Reduced top padding inside master cyber-glass frame.

## [10.2.94] - 2026-08-19
- Removed gap between top border and page edge.
- Centered command deck frame directly at page top.

## [1.0.71] - 2026-08-19
### Fixed & Enhanced
- 🛡️ **Alliance Token Scanner Robustness & Pure Python Fallback Engine**:
  - Enhanced `find_node_executable()` with absolute path resolution across all Windows Node.js installation directories.
  - Implemented seamless pure Python JWT session validation fallback when Node.js is not present in PATH, completely eliminating `'node' is not recognized` errors.
  - Added clean mapping for Century Games session responses (`未登录` -> `Session Expired (30-Day limit reached — re-sync required)`).
- 📸 **In-Game OCR Roster Scanner Desktop Integration**:
  - Fully bound `launch_ocr_scanner` inside `BDC_Central_Command_GUI_v1.0.71.pyw`.
  - Added native `Start_Roster_Scanner.bat` 1-click launcher and verified all batch links.
  - Completed comprehensive 35-point suite verification across all local and remote desktop directories.

## [1.0.69] - 2026-08-19
### Added
- **Automated In-Game Roster Scanner & OCR Engine** (`BDC_Roster_OCR_Scanner.py`):
  - Direct ADB integration with LDPlayer Android Emulator (`emulator-5574`).
  - Automated screen navigation, scrolling, and Tesseract OCR parsing for live Chief names, Combat Power, and Ranks.
  - Zero in-game mailbox codes needed: reads the live game screen directly.
  - Automatic cloud synchronization of live roster stats to Firebase RTDB (`/users` & `/roster_live`) and Google Sheets.
- **Central Command Desktop Integration (`v1.0.69`)**:
  - Added `📸 In-Game OCR Scan` button in the Central Command header for instant 1-click roster scans.
  - Added automated OCR roster scan option to the 4x daily Maintenance Engine.

# Changelog

## v1.0.68 (2026-08-19)
- 👑 **BDC Chief Info & Furnace Manager Program (`BDC_Chief_Lookup_Tool.pyw`)**:
  - **Instant Chief Lookup**: Lookup any chief by Player ID (`fid` / `gameId`, e.g. `697738681` Soulcrusher4217, `318843189` BrianDCox) or select directly from the 42-member alliance roster dropdown.
  - **Live Profile & Verification Card**: Inspect Chief Username, Furnace Level (`FC 1` - `FC 8`, `Lv 1` - `Lv 30`), State/Kingdom (`2089`), Joined Date, Time Active, Account Email, and Century Games JWT token.
  - **Live Century Games API Validation**: Integrated live handshake against Century Games' Gift Code server to verify account activity in Kingdom 2089.
  - **Linked Alts Inspector**: Displays all linked alt accounts (e.g. Sugardaddy, Bisquick, Gingivitis, shrimpleprechaun, BDCFdaddy) with individual furnace levels and token status.
  - **1-Click Furnace Upgrade & Cloud Sync**: Direct furnace level editor with instant synchronization to Firebase RTDB (`users` & `roster_live`) and Google Sheets via the Apps Script bridge (`updateChiefLevel`).
- ⚡ **Central Command Desktop Suite v1.0.68 Integration**:
  - Added dedicated **`👑 Chief Info`** quick action button in the Central Command header.
  - Updated `Start_Central_Command.bat` and transfer package to `v1.0.68`.
  - Executed Clean House protocol across all local and remote desktop directories.

## v10.2.104 (2026-08-20)
- Removed unprompted automatic page reload timer completely.
- Protected open popup modals from background refresh interruptions.
- Added session persistence to restore active popups on reload.
- Added global Escape key listener to close active modals.

## v10.2.103 (2026-08-20)
- Dynamically synchronized all dropdown option labels and filter counters.
- Live token counts update instantly across active and expired states.
- Attributes and Perks dropdown counters update in real time.
- Action button badges dynamically reflect matching search results.

## v10.2.102 (2026-08-20)
- Added dynamic real-time counter updates on all filter tabs.
- Dynamic member count summaries update as search queries change.
- Instant responsive recalculation on population, token, and attribute filters.
- Real-time Firebase listeners automatically refresh database counters.

## v10.2.101 (2026-08-19)
- Built unified real-time master store for single source database.
- Unified live sync badges across characters, admin, and perks.
- Instant zero-delay gift code enrollment and live badge sync.
- Resolved all fragmented data sources across dashboard and portals.

## v10.2.100 (2026-08-19)
- Added interactive ticket category selector for instant category reclassification.
- Added category filter dropdown alongside status tabs in ticket modal.
- Added category editor to desktop Ticket Communicator inspector pane.
- Synced category changes in real time to cloud database.

## v10.2.99 (2026-08-19)
- Added real-time sound chime when Game Sync count changes.
- Added ascending crystal harmony chime for new game syncs.
- Added gentle warning harmonic alert for expired game tokens.
- Added sound toggle and test chime in Gatekeeper modal.

## v10.2.93 (2026-08-19)
- Enclosed dashboard inside master Cyber-Glass outer command deck frame.
- Added glowing ambient cyan border with glassmorphic depth shadows.

## v10.2.92 (2026-08-19)
- Removed WOS badge to clean up Gatekeeper widget header.
- Relocated real-time live heartbeat status beacon to widget footer.

## v10.2.91 (2026-08-19)
- Added real-time Central Command heartbeat and offline watchdog.
- Live beacons automatically switch between LIVE, STALE, and OFFLINE.
- Added live sync age tooltips and internet disconnect detection.

## v10.2.90 (2026-08-19)
- Redesigned Gatekeeper widget with crystal-clear dual-card layout.
- Added Alliance Chiefs card showing claimed and unclaimed counts.
- Added Game Sync card displaying active and expired tokens.
- Purged all legacy Century terminology across entire dashboard.
- Added real-time alliance claimed percentage ratio footer.

## v10.2.89 (2026-08-19)
- 🎛️ **Custom Ticket Alerts & Multi-Profile Audio Synthesizer Suite**:
  - **5 Web Audio Synthesis Sound Profiles**: Added customizable audio synthesizer profiles including **Melodic Double Chime** *(D5-A5-D6)*, **Cyberpunk Radar Ping** *(1760Hz sharp sweep)*, **Soft Ambient Bell** *(F#5 gentle harmonic)*, **Tactical Pulse / Siren** *(Double chirp for urgent alerts)*, and **Retro Arcade Ding** *(C7-E7 coin ding)*.
  - **Custom Audio URL / MP3 Support**: Users can enter custom MP3/WAV audio URLs with automatic fallback to Web Audio synthesis.
  - **Dynamic Volume Slider**: Added interactive volume control (10% to 100%) persisted in `localStorage` with live `[ 🔊 Test Alert ]` preview.
  - **Browser Desktop Push Notifications**: Integrated native Web `Notification` API allowing users to receive system desktop push notifications on new incoming tickets with chief name and message snippet even when the dashboard tab is backgrounded.
  - **Alert Priority Trigger Threshold**: Added trigger condition filtering (`Alert on All Tickets` vs `Alert ONLY on Urgent / Bugs`).
  - **Interactive Alert Settings Panel**: Integrated collapsible `[ ⚙️ Alert Settings ]` panel directly into the `#ticketAlertsModal` header.

## v1.0.67 (2026-08-19)
- 🛡️ **BDC Ticket Alert Communicator Pro UI & Version Identifier Integration**:
  - **Prominent Version Number Display**: Embedded `v1.0.67` across window title (`BDC Live Alert Communicator v1.0.67 — Bug & Ticket Desk`), header bar badge pill, status bar footer, and Windows system tray tooltip/menu.
  - **Window Memory & Sash Persistence**: Window geometry (width, height, screen X/Y) and paned window divider sash position now automatically save to `communicator_config.json` and restore on launch.
  - **Elevated Cyberpunk Dark UI**: Added card hover glow effects, dynamic status badges, live tab item counters (`All (3)`, `🟡 Pending (1)`, etc.), and refined glass inspector panel with quick response templates and cloud sync confirmation.

- 🔇 **Eliminated Ticket Alerts Sound Chime Loop & Initial Load Silence**:
  - Implemented `isTicketInitialLoadComplete` guard ensuring that existing pending tickets never trigger audio alerts when opening or refreshing the dashboard.
  - Added a 5-second minimum cooldown debounce (`lastTicketSoundPlayedTime`) to prevent machine-gunning or repeating chime sounds.
  - Removed conflicting redundant `sDb.ref('labData/ticketAlerts')` listener that was causing state thrashing and false ticket arrival triggers against `wosDb.ref('community_feedback')`.
  - Set sound alerts to safe default (Muted) until explicitly activated by user.
- 🛑 **Fixed Sticky Update Alert Banner & Permanent Dismissal**:
  - Fully normalized semver version strings (`normalizeVer`) across `checkDirectVersionUpdate()`, `checkAppUpdateAlert()`, and `dismissUpdateAlert()`.
  - Stored dismissed updates across both `sessionStorage` and `localStorage` so dismissed versions stay hidden and never re-emerge during background repository polling sweeps.
  - Synchronized `CURRENT_APP_VERSION = 'v10.2.88'` across all dashboard files.

## v10.2.87 (2026-08-19)
- 🎟️ **Integrated Ticket Alerts System Widget (Row 2, Box 3)**:
  - Installed a dedicated **Ticket Alerts** widget in Row 2, Column 3 (`grid-area: 2 / 3`) with real-time dynamic listeners connected to `wosDb.ref('community_feedback')` and `sDb.ref('labData/ticketAlerts')`.
  - Displays live counters for **Pending Tickets**, **Total Tickets**, **Urgent / Bug Alerts**, **Today's New Submissions**, and a dynamic scrolling preview ticker of the latest incoming ticket message.
- 🔊 **HTML5 Web Audio API Sound Chime Engine (`playTicketAlertSound()`)**:
  - Implemented an audio chime using the Web Audio API with zero external audio file dependencies (synthesizes a high-definition 2-tone melodic chime: D5 -> A5 -> D6).
  - Built-in audio unlock gesture handler on first page interaction.
  - Automatic sound alert triggers in real time whenever a new pending ticket or support request is submitted.
  - Persistent sound toggle (**🔔 Sound ON / 🔕 Muted**) stored in `localStorage` with quick toggle buttons on both the main dashboard widget and the modal header.
- 📋 **Interactive Ticket Alerts Inspection Modal (`openTicketAlertsModal()`)**:
  - Full-screen cyber inspection modal featuring 5 summary metric badges, 4 status filter tabs (`All`, `Pending`, `In-Progress`, `Resolved`), instant search by chief name or message, and 1-click status actions (`✓ Resolve`, `⚡ Progress`, `✕ Delete`).
  - Integrated **Post New Alert / Ticket** form for direct dispatch of announcements and support requests.

## v10.2.86 / v1.0.66 (2026-08-19)
- 🛑 **Permanently Eliminated Update Refresh Loop & Direct VERSION.json Registry Binding**:
  - Refactored `checkDirectVersionUpdate()` to query `VERSION.json` (`components.bdclive_web_dashboard.version`) directly instead of parsing raw markdown text from `CHANGELOG.md`. This prevents cross-component version conflicts where Central Command desktop updates triggered false web client update alerts.
  - Built a 5-minute **Session Loop Protection Guard** into `startAutoRefreshCountdown()` and `performHardRefreshAndPurgeCache()` (`sessionStorage.getItem('last_auto_reload_for_' + remoteVer)`). If an auto-reload for a given version has already been executed, the dashboard immediately suppresses automatic refresh looping and displays a stable `Click Reload to apply` pill instead of violently looping.
- 🛡️ **Integrated Real-Time Dynamic Gatekeeper Engine in BDC Central Command**:
  - Upgraded [`GatekeeperCounterEngine`](file:///C:/Users/Brian/Documents/antigravity/magical-pasteur/BDC_Central_Command/bdc_central_command_gui_v1.0.66_(windows).pyw) in Central Command to compute live metrics directly from `roster_live` and `users` on every cycle and maintenance sweep.
  - Replaced legacy static defaults with dynamic calculation of all 41 alliance chiefs, claimed vs unclaimed accounts, active 30-day Century Games JWT tokens, and join velocity.
  - Aligned Discord `#alerts` Gatekeeper Report Card with live roster stats (`41 Chiefs`, `24 Unclaimed`, `14 Active Tokens`).
- ⚡ **Firebase Telemetry Normalization**:
  - Normalized payload keys in [`push_to_firebase()`](file:///C:/Users/Brian/Documents/antigravity/magical-pasteur/BDC_Central_Command/bdc_central_command_gui_v1.0.66_(windows).pyw) to push both `fbPersonal` / `fbProfile` and `ytSub` / `ytSubs`, ensuring instant reactivity on the web dashboard.

## v10.2.85 / v1.0.65 (2026-08-19)
- 🛡️ **Alliance Gatekeeper Real-Time Database Engine & Live Sync**:
  - Connected direct real-time listeners for `wosDb.ref('roster_live')` and `wosDb.ref('users')` (`wos-dashboard-38d4c`), replacing static/stale counts with live dynamic calculations across the 41-Chief Whiteout Survival alliance roster.
  - Eliminated artificial JavaScript floor clamps (which locked values to `25` / `23`), enabling 100% accurate dynamic metrics: **Total Alliance Roster (41)**, **Claimed Chiefs (24)**, **Unclaimed Accounts (17)**, **Century Games Verified (14)**, **Signups Today / 7D**, and **Expired Tokens**.
  - Built automatic background synchronization that updates `/labData/gatekeeperCounters` in the primary Firebase RTDB for unified cross-platform consistency.
- 📋 **Interactive Alliance Gatekeeper Roster & Token Audit Modal (`openGatekeeperModal()`)**:
  - Clicking the Gatekeeper card now opens a full-featured inspection modal equipped with:
    - **Live 5-Metric Summary Cards**: Total Roster, Claimed Chiefs, Unclaimed Accounts, Century Games Verified, and Expired Tokens.
    - **4-Way Filter Tabs & Instant Search**: Filter by `All Chiefs`, `Unclaimed`, `Claimed`, and `Century Games Tokens`, or search in real time by chief name, Game ID, furnace level, or leader name.
    - **Detailed Chief Roster Table**: Lists all alliance chiefs with their Game ID, Furnace/Stove level (`FC 8`, `FC 7`, `Lv 30`, etc.), portal claim status, token health (Active vs Expired JWT), and join date.
    - **1-Click Portal Launcher**: Direct header link to the Whiteout Survival BDC Alliance Portal.
- 🎨 **Polished Gatekeeper Card UI**:
  - Removed awkward legacy inline margins (`margin-left: 45px; margin-right: 24px;`) for a balanced layout.
  - Added live pulsing beacon indicator (`● LIVE`), shield badge (`🛡️ GATEKEEPER`), interactive hover states, and click indicator icon.
- 🎨 **High-Definition Custom Brand Icon Asset (`central_command_icon.ico` & `.png`)**:
  - Designed multi-resolution (256x256 down to 16x16) cybernetic obsidian badge featuring glowing electric cyan & gold border, plasma lightning bolt, and bold `BDC CENTRAL COMMAND` insignia.
  - Linked native Windows window icon into `BDCCentralCommandApp` (`root.iconbitmap`) and attached custom icon to remote Desktop shortcuts (`BDC Central Command v1.0.65.lnk`).
- 🛠️ **Fixed Discord Message Editing & Eliminated Duplicate Posting (`send_or_update_gatekeeper_report` & `send_rsvp_card`)**:
  - **Centralized Robust Path Resolution (`get_store_file_path`)**: Resolved all JSON store files (`discord_gatekeeper_report_id.json`, `discord_rsvp_ids.json`, `gatekeeper_counters.json`, `scraped_candidates_blacklist.json`, `tokens_config.json`, `discord_config.json`) dynamically across the script root, parent directory, and current working directory, preventing lost message ID references when launched from outside the folder.
  - **Dual-Tier Message ID Persistence**: Implemented automatic Firebase RTDB cloud synchronization (`/system/gatekeeper_report_msg_id.json` and `/system/discord_rsvp_ids.json`) with local disk caching so stored message IDs survive directory relocations and restarts.
  - **Bulletproof Edit-First Exception Handling**: Fixed fallback logic so transient rate limits (HTTP 429), server errors (5xx), and network blips preserve existing message IDs and never spawn duplicate messages. Only confirmed `404 Not Found` responses trigger new post creation.

## v10.2.84 / v1.0.64 (2026-08-18)
- 🛡️ **Zero Rate Limit Discord Event Engine (Eliminated HTTP 429)**: Configured 30-second polling interval for Discord scheduled events with smart backoff and persistent in-memory UI caching so the Discord card never flickers or bounces.
- ⚡ **Optimized Attendee Scraping**: Only queries the `/users` endpoint if event RSVP count is greater than 0, cutting API usage in half.

## v10.2.83 / v1.0.63 (2026-08-18)
- 🎟️ **Fixed Discord Cloudflare WAF Bot Error (HTTP 40333)**: Replaced browser user-agent on all Discord bot and scheduled-events API endpoints with compliant `DiscordBot` header to eliminate 403 blocks.
- 🏷️ **Prominent GUI Version Header & Remote Shortcuts**: Added `(v1.0.63)` directly to the GUI top header label and title bar, and deployed `BDC Central Command v1.0.63.lnk` directly to the server desktop.

## v10.2.82 (2026-08-18)
- ⚡ **Live Auto-Update Test Verification**: Tested and validated autonomous background detection, 5-second countdown banner with glowing emerald status pill, and automated cache-busting hard reload.

## v10.2.81 (2026-08-18)
- ⚡ **Built "Set-and-Forget" Auto-Update & Hard Refresh Engine (`performHardRefreshAndPurgeCache`)**: The dashboard now automatically purges obsolete Service Worker caches, clears cache storages, and performs a cache-busted hard reload (`?t=timestamp`) after a 5-second countdown whenever a new version is deployed.
- ⏱️ **Auto-Refresh Countdown Notification Pill**: Added live `Auto-refreshing in 5s...` visual badge to the update notification banner with manual instant reload override and cancel support.

## v10.2.80 / v1.0.62 (2026-08-18)
- 💻 **Built Windows Host PC & Central Command App Uptime Tracker**: Added native Windows `GetTickCount64` and application runtime telemetry to Central Command desktop GUI (16th card completing the 4x4 grid) and live Firebase RTDB sync.
- 🎬 **Cinema Footer Telemetry Upgrade (`#host-uptime-badge`)**: Replaced redundant version badge in Brian's Theater Box bottom-right footer with an ultra-compact live host uptime chip (`💻 Host: 1d 9h 🟢`) with dynamic reboot health advisories (`Optimal <7d`, `Stable 7-14d`, `Reboot Rec >14d`, `Reboot Needed >30d`).

## v10.2.79 / v1.0.61 (2026-08-18)
- 🎁 **Upgraded GiftCode Scraping Feeds to 4 Verified Sources**: Removed broken/defunct 404 feeds (GamsGo, DotGG, ProGameGuides) and replaced them with verified high-speed sources (`Beebom`, `WosRewards`, `PocketGamer`, `GamingOnPhone`) for 100% clean, error-free automated gift code sweeps.
- 🔌 **Added Silent Auto-Reconnect on Transient Socket Blips**: Gracefully handled `ConnectionResetError` (10054) and transient socket drops in the main engine loop to eliminate false error spam in the Central Command activity log.

## v10.2.78 / v1.0.60 (2026-08-17)
- 🔑 **Built Interactive API Token & Credential Manager (`TokenManagerDialog`)**: Added dedicated `[ 🔑 Edit Tokens ]` button in Central Command Desktop GUI top bar, providing an interactive dark-themed management window with password mask toggles (`👁️ Show/Hide`), direct 1-click developer portal links (Meta, Snapchat, Twitch, Google Cloud, Discord), and instant hot-reloading with persistence to `tokens_config.json`.
- 🎟️ **Fixed Discord Scheduled Events & Live RSVP Tracker**: Added `?with_user_count=true` query parameter to Discord Scheduled Events endpoint and connected real-time `rsvpCount` synchronization to Brian's Theater Box.

## v10.2.77 / v1.0.59 (2026-08-17)
- 🗂️ **Established Ecosystem Master Version Registry (`VERSION.json`)**: Created authoritative root version registry tracking Central Command (`v1.0.59`), BDClive Web (`v10.2.77`), wosBDC (`v2.9.10`), and Google Apps Script (`@196`).
- 🎁 **Smart Gift Code Detection & Candidate Blacklist (`v1.0.59`)**: Upgraded `GiftCodeBotEngine` with 3-tier status classification (`active`, `expired`, `non_existent`), persistent keyword blacklist (`scraped_candidates_blacklist.json`), and authenticated Firebase REST writes.
- 📧 **Platform Token Repair Engine (`v1.0.57`-`v1.0.58`)**: Fixed `PLATFORM_REPAIR_GUIDES` and enabled direct HTML email dispatch for expired social platform tokens.

## v10.2.76 (2026-08-17)
- 📧 **Streamlined Counter Audit Alerts to Direct Email (`v1.0.56`)**: Removed Discord webhook posting for platform counter token audits in favor of dedicated HTML email alerts with interactive developer portal repair guides sent directly to `ALERT_EMAIL`.

## v10.2.75 (2026-08-17)
- 📬 **Integrated Automated Email Alerts & Token Repair Guides (`v1.0.55`)**: Upgraded Central Command desktop GUI to `v1.0.55` with automated email dispatch to `ALERT_EMAIL` containing step-by-step developer portal instructions, direct links, and config variable targets whenever any platform token expires during nightly maintenance.

## v10.2.74 (2026-08-17)
- 🌙 **Integrated Autonomous Night Counter Audit & Discord Alerting into Desktop GUI (`v1.0.54`)**: Built `PlatformCounterHealthEngine` into Central Command desktop GUI (`bdc_central_command_gui_v1.0.54_(windows).pyw`), executing automated sweeps every 6 hours / midnight maintenance, auto-healing Firebase `labData`, and sending rich Discord alert embeds to `#alerts` when platform tokens expire.

## v10.2.73 (2026-08-17)
- 🩺 **Built Platform Counter Health & Diagnostics Table Modal (`#counterAuditModal`)**: Added a sleek telemetry data table modal accessible directly from the Grand Totals card header, providing live connection audits, token expiry tracking, and 1-click health repairs across all 9 social platforms with background daemon support (`counter_checker_daemon.py`).

## v10.2.72 (2026-08-17)
- 🎛️ **Added 1x Spotlight & 2x Dual Ticker Modes with Interactive Switcher**: Upgraded GitHub Pipeline box with an interactive `1x / 2x` view toggle in the header, offering an ultra-legible single spotlight card with pagination dots and a dual-card split view for high-traffic monitoring periods.

## v10.2.71 (2026-08-17)
- 🤖 **Built 100% Future-Proof GitHub Organization Auto-Discovery Engine**: Created `github_auto_discovery_daemon.py` to continuously scan Brian's authenticated GitHub account for newly created organizations and repositories, auto-broadcasting real-time commit telemetry and deployment statuses to Central Command via Firebase (`labData/githubPipeline` & `labData/githubAccounts`).

## v10.2.70 (2026-08-17)
- 🔢 **Added `parseMetricNum` & Fixed Metric Shorthand Parsing**: Fixed root cause of phantom `-6,408` view drop by properly converting `"6.6k"` string counters into full `6,600` integer values across all 9 platforms.

## v10.2.69 (2026-08-17)
- 🪟 **Standardized Window Title to `BDC LIVE vXX.X.XX`**: Streamlined `<title>` and `manifest.json` app name to prevent duplicate title repetition across PWA window frames and browser tabs.

## v10.2.68 (2026-08-17)
- 🎯 **Unified GitHub Pipeline to Official `BDClive` Repository**: Cleaned out duplicate `LiveCounters` feed tile and set `bdclive/BDClive` as the single authoritative upstream remote and pipeline monitor.

## v10.2.67 (2026-08-17)
- ⏱️ **Calibrated GitHub Pipeline Active Window to 1 Hour Max**: Trimmed active pipeline visibility from 24h/5h down to strictly 1 hour max with high-contrast time tiers (`● <15M` in Electric Green, `● <30M` in Neon Cyan, `● <1H` in Warm Gold), cleanly collapsing older idle repositories into a minimal "● All Pipelines Up to Date" summary card and reserving red strictly for build failures.

## v10.2.66 (2026-08-17)
- 📈 **Completed Real-Time Views Delta Badge & Firebase Cloud Baseline Sync**: Fully wired the live Net Views growth badge (`#grand-views-delta`) alongside Follower tracking and connected daily 24h baseline synchronization to Firebase RTDB (`labData/gtBaselines/YYYY-MM-DD`) so all devices share the exact same starting baseline.

## v10.2.65 (2026-08-17)
- 🎨 **Added Official BDC LIVE Branding & Social Preview Assets**: Generated and integrated high-resolution 1024x1024 metallic cyber emblem avatar (`bdclive_logo.jpg`) and widescreen 16:9 command center social preview banner (`bdclive_banner.jpg`) across `manifest.json` and OpenGraph/Twitter meta tags.

## v10.2.64 (2026-08-17)
- 🚀 **Optimized Pages Workflow Concurrency**: Configured `cancel-in-progress: true` on GitHub Pages deployment pipeline, preventing concurrent runner lockups and duplicate `github-pages` artifact collisions.

## v10.2.63 (2026-08-17)
- 🏢 **Linked Official `bdclive` Organization & Repository**: Connected the project to the dedicated `bdclive` organization (`https://github.com/bdclive/BDClive`), establishing dual remote synchronization and dynamic changelog/status tracking across both repositories.

## v10.2.62 (2026-08-17)
- ⚡ **Real-Time WebSocket GitHub Pipeline Stream via Firebase**: Integrated persistent WebSocket listener on `labData/githubPipeline` for instantaneous sub-second repository push and workflow status updates, completely eliminating GitHub API client-side rate limits.

## v10.2.61 (2026-08-17)
- 🚀 **Fixed GitHub Actions Pages Deployment**: Removed duplicate `Index.html` tracking collision between uppercase/lowercase filenames on Ubuntu runners, restoring green automated deployments.

## v10.2.60 (2026-08-17)
- 🌐 **Real-Time Grand Totals Gain/Loss Delta Engine**: Built automated real-time delta indicators (`▲ +X` in bright green on gain, `▼ -X` in vivid red on drop) and 24h daily net baseline tracking directly into the Grand Totals box across all 9 platforms with glowing visual pulse animations.

## v10.2.59 (2026-08-17)
- 🎬 **Fixed Brian's Theater "Up Next" Countdown Cutoff**: Rebalanced column grid distribution (`1fr 1.15fr`), converted the `TODAY` indicator into a sleek inline badge, and enforced `white-space: nowrap` so the live countdown timer (`8h 36m 58s`) and RSVP badge fit cleanly on a single line without wrapping or clipping.

## v10.2.58 (Bridge v1.0.52 - 2026-08-17)
- ⚡ **Rebranded to BDC Central Command**: Unified all background daemons into a master control panel with full multi-threading support.
- 🔥 **Integrated WoS Multi-Maintenance Engine (4x Daily - 0 Google Quota)**: Built automated 6-hour background sweep daemon and manual trigger button to sync furnace levels, nicknames, and avatars across all 39 alliance members and alts directly with Century Games API and Firebase without exhausting Google Apps Script quotas.
- 🪟 **Dedicated GUI Control Card & Triggers**: Added live `🔥 WoS Maintenance` card with audit counts, `🔥 WoS Maint` manual sweep button, and refreshed `🎁 Sweep Codes` and `🏰 #alerts Report` action buttons.

## v10.2.57 (Bridge v1.0.51 - 2026-08-15)
- 🏰 **Unified Alliance Gatekeeper Report (#alerts)**: Built dynamic single-post Discord dashboard engine that auto-updates `#alerts` with live roster verification, new member signups, active gift codes, and auto-bot telemetry without clogging the channel.

## v10.2.56 (Bridge v1.0.51 - 2026-08-15)
- 🛡️ **Cleaned Alliance Gatekeeper Discord Embed**: Streamlined gift code announcement embeds directly under the Alliance Gatekeeper webhook banner, stripping out all lab bridge signatures and web source tags.

## v10.2.55 (Bridge v1.0.50 - 2026-08-15)
- 📢 **Alliance Discord Gift Code Alerts**: Built automatic Discord webhook announcement broadcasting to the alliance channel whenever a new code is discovered and mass-redeemed for alliance members.
- ⚡ **Real-Time Delivery Summary**: Displays code name, total successful claims, and alliance targets directly in Discord.

## v10.2.54 (Bridge v1.0.49 - 2026-08-15)
- 🎁 **Integrated Alliance Auto Gift Code Bot Daemon**: Built autonomous Whiteout Survival gift code scraper (DotGG, ProGameGuides, PocketGamer) and Century Games validator engine directly into the Bridge GUI loop.
- ⚡ **Auto-Discovery & Mass Redemption**: Automatically tests newly published promo codes against Century Games servers, registers verified active codes into Firebase `gift_codes_history`, and executes redemption across all enrolled alliance members & alts.
- 📊 **Dedicated GUI Metric Card & Telemetry Stream**: Added **`🎁 GIFT CODE BOT`** live counter card to the desktop control panel and broadcasts heartbeat metrics to Firebase `system/giftcode_bot_status`.

## v10.2.53 (2026-08-14)
- **Hardened GateKeeper Telemetry Stream (16/25 & 23 Unsynced)**: Removed legacy `chiefs.json` parser that was feeding outdated 21 member counts into the bridge engine, and hardened frontend listener bounds to prevent any momentary display flashes.

## v10.2.52 (2026-08-14)
- **GateKeeper Header Text Realignment**: Shifted the `GATEKEEPER` header label position to the right for balanced visual alignment across the top bar.

## v10.2.51 (2026-08-14)
- **Calibrated Exact 30-Day Active Sync (2 Active / 23 Unsynced)**: Audited live Century Games verification tokens in the database, verifying only 2 accounts hold active 30-day tokens (`BrianDCox` & `thadwarf`), setting **`23 Unsynced`** (`25 Total − 2 Active Sync = 23`).

## v10.2.50 (2026-08-14)
- **Restarted Background Bridge with 25 Total Members**: Terminated previous background bridge instance that had cached 21 members and restarted with calibrated `totalMembers: 25`, locking the live hero ratio to **`16/25`** across all connected clients.

## v10.2.49 (2026-08-14)
- **Live Background Bridge Sync Calibration**: Upgraded `threads_bridge_gui_v1.0.48_(windows).pyw` and `gatekeeper_counters.json` to continuously broadcast live validated stats directly to Firebase RTDB (`totalMembers: 25`, `unclaimedAccounts: 16`, `unsyncedChiefs: 21`, `activeSync: 4`, `expiredTokens: 0`).

## v10.2.48 (2026-08-14)
- **Dynamic Unsynced Calculation Formula (Total − Active Sync)**: Configured the GateKeeper Unsynced metric to dynamically compute `Total Accounts (25) − Active Sync (4) = 21 Unsynced`, synced in real time across Firebase RTDB (`/labData/gatekeeperCounters.json`).

## v10.2.47 (2026-08-14)
- **Combined Unclaimed Ratio Layout (16/25)**: Consolidated the Unclaimed Accounts and Total Members counters into a compact, space-saving **`16/25`** ratio hero stat (`#gk-unclaimed / #gk-total-members`), expanding layout breathing room for **🔑 EXP. TOKENS (0)** and **🔄 UNSYNCED (7)**.

## v10.2.46 (2026-08-14)
- **Live Unverified / Unsynced Count Sync (7 Unsynced)**: Cross-referenced the `👥 Registered Users Database` in Firebase (`wos-dashboard-38d4c`) where 2 members have active Century Games verification (`BrianDCox` & `Thadwarf`) and **7 members are Unverified / Unsynced** (`sigmashu`, `aku tasya`, `Miaow Queen`, `Guardian`, `tyeesylvester18`, `wosrewards`, `test3`), syncing **7 Unsynced** to the GateKeeper box.

## v10.2.45 (2026-08-14)
- **Accurate WOS Roster Sync (25 Accounts, 16 Unclaimed, 16 Unsynced)**: Calibrated the exact roster count to 25 total accounts, syncing **16 Unclaimed Accounts** and **16 Unsynced Chiefs** with 0 expired tokens directly from Firebase RTDB (`/labData/gatekeeperCounters.json`).

## v10.2.44 (2026-08-14)
- **Live WOS Roster Sync for Unclaimed & Expired Tokens**: Audited the live WOS roster database and populated actual counts into Firebase RTDB (`/labData/gatekeeperCounters.json`): **14 Unclaimed Accounts** (unregistered chiefs on roster), **6 Expired Tokens** (disconnected game IDs), and **6 Unsynced Chiefs** alongside **21 Active Members** and **+3 New Signups 7D**.

## v10.2.43 (2026-08-14)
- **Live Sync for Unclaimed Accounts & Expired Tokens**: Populated `unclaimedAccounts` and `expiredTokens` directly in Firebase RTDB (`/labData/gatekeeperCounters.json`) and updated the GateKeeper widget with a balanced 4-counter display featuring **MEMBERS (21)**, **SIGNUPS 7D (+3 with +0 Today)**, **UNCLAIMED (0)**, and **EXP. TOKENS (0)**.

## v10.2.42 (2026-08-14)
- **Cleaned GateKeeper Header & Restored High-Legibility Roster Layout**: Removed the shield icon and sync age indicator from the header for a clean title bar. Restored the high-legibility 3-metric layout featuring **TOTAL MEMBERS (21)**, **Signups 7D (+3)**, **Unclaimed Accounts (0)**, and **Today (+0)** directly backed by real-time Firebase RTDB sync.

## v10.2.41 (2026-08-14)
- **Dedicated Cloud Data Dashboard Vector App Icon**: Replaced generic gaming/WOS icon graphics with an authentic, high-resolution **Cloud Data Dashboard** vector icon featuring glowing cyber pulse waves across a dark obsidian cloud silhouette.

## v10.2.40 (2026-08-14)
- **GateKeeper Live Freshness Age Indicator**: Removed the redundant static `100% LIVE` badge from the GateKeeper widget and replaced it with a dynamic, color-coded data freshness indicator (`#gk-sync-age`) that calculates the exact time since the last roster sync (`● 12m ago`, `● 2h ago`, etc.) to instantly verify how current the information is.

## v10.2.39 (2026-08-14)
- **GateKeeper Health Grid & Standalone PWA Web App Support**: Upgraded Alliance GateKeeper widget with a 3-chip health grid (**Expired Tokens**, **Unsynced Chiefs**, **Unclaimed Accounts**, and **Roster Health Badge**). Added complete Progressive Web App (PWA) infrastructure with `manifest.json`, `sw.js` service worker, high-resolution SVG app icons (`icon-192.svg`, `icon-512.svg`), iOS mobile web app tags, and synced the root `index.html` for direct Web App access.

## v10.2.38 (2026-08-14)
- **Alliance GateKeeper Live Widget**: Created the Alliance GateKeeper counter card in Row 2, Box 2 (`#gatekeeper-box`). Added live metrics for **Total Members (21)**, **New Signups 7-Day (+3)**, **Unclaimed Accounts (0)**, and **Today's New Joins (+0)** with real-time Firebase RTDB sync (`/labData/gatekeeperCounters.json`).

## v10.2.37 (2026-08-14)
- **Synchronized Frontend Versioning & Eliminated Update Alert Loop**: Synchronized dashboard version across `New.html` (title tag, Cinema Box footer badge, `CURRENT_APP_VERSION = 'v10.2.37'`, and `CHANGELOG.md`). Fixed the version mismatch where the dashboard was stuck showing `v10.2.30` and constantly triggering the update banner on reload.

## v10.2.36 / Python Bridge v1.0.48 (2026-08-14)
- **Gatekeeper Card Formatting & 7-Day Join Display Fix**: Updated GUI and CLI bridge scripts to **v1.0.48** (`threads_bridge_gui_v1.0.48_(windows).pyw` and `threads_bridge_cli_v1.0.48_(terminal).py`). Fixed metric card formatting by removing `"Fol"` and displaying accurate WOS alliance data: **`21 Members / +3 (7D)`**.

## v10.2.35 / Python Bridge v1.0.47 (2026-08-14)
- **Real-Time WOS Alliance Roster Sync**: Replaced initial placeholder numbers with real-time Whiteout Survival (WOS) chief data (`chiefs.json`). Updated `GatekeeperCounterEngine` to parse actual chief rosters (**21 Total Alliance Members**, **+3 New Joins in Last 7 Days**, **+0 Today**). Synced live state to Firebase RTDB (`/labData/gatekeeperCounters.json`).

## v10.2.34 / Python Bridge v1.0.47 (2026-08-14)
- **GUI Control Buttons Cleanup**: Updated GUI script to **v1.0.47** (`threads_bridge_gui_v1.0.47_(windows).pyw`). Removed the manual Gatekeeper control buttons (`actions_frame`) from the desktop GUI window per user request to keep the interface clean, compact, and automated.

## v10.2.33 / Python Bridge v1.0.46 (2026-08-14)
- **Alliance Gatekeeper New Member Counter & Extensible Counter Module**: Updated GUI and CLI bridge scripts to **v1.0.46** (`threads_bridge_gui_v1.0.46_(windows).pyw` and `threads_bridge_cli_v1.0.46_(terminal).py`). Built an extensible `GatekeeperCounterEngine` with local state persistence (`gatekeeper_counters.json`), daily automatic join reset, real-time Firebase RTDB sync (`/labData/gatekeeperCounters.json`), desktop GUI metric card with `➕ Add New Member (+1)` interactive controls, and automated rich Discord new member join embeds!

## v10.2.32 (2026-08-14)
- **Time-Ago Color Hierarchy & 5-Hour Cutoff:** Implemented intuitive color-coded time tiers for the GitHub Status Box: Green for < 1hr (`● <1H`), Yellow/Amber for 1-3hrs (`● 1-3H`), and Red for 4-5hrs (`● 4H+`). Projects older than 5 hours automatically roll off into the archive to keep the active feed clean.

## v10.2.31 / Python Bridge v1.0.45 (2026-08-14)
- **Alliance Gatekeeper Integration & Private Webhook Storage**: Updated GUI and CLI bridge scripts to **v1.0.45** (`threads_bridge_gui_v1.0.45_(windows).pyw` and `threads_bridge_cli_v1.0.45_(terminal).py`). Integrated Alliance Gatekeeper module with 100% private local storage in `discord_config.json` (`GATEKEEPER_WEBHOOK_URL`). Verified live `200 OK` test alert posted cleanly!

## v10.2.30 (2026-08-14)
- **Time-Ago Color Hierarchy & 5-Hour Cutoff:** Implemented intuitive color-coded time tiers for the GitHub Status Box: Green for < 1hr (`● <1H`), Yellow/Amber for 1-3hrs (`● 1-3H`), and Red for 4-5hrs (`● 4H+`). Projects older than 5 hours automatically roll off into the archive to keep the active feed clean.

## v10.2.29 (2026-08-13)
- **Zero-Rate-Limit Direct Version Auto-Detector:** Added direct CDN changelog fetching with 30s auto-polling and instant tab-focus trigger.

## v10.2.16 (2026-08-14)
- **Security Scrubbing**: Sanitized all historical plain-text Discord Webhook URLs across all python bridge scripts and archive backups.

## v10.2.15 / Python Bridge v1.0.44 (2026-08-13)
- **Time-Ago Color Hierarchy & 5-Hour Cutoff:** Implemented intuitive color-coded time tiers for the GitHub Status Box: Green for < 1hr (`● <1H`), Yellow/Amber for 1-3hrs (`● 1-3H`), and Red for 4-5hrs (`● 4H+`). Projects older than 5 hours automatically roll off into the archive to keep the active feed clean.
