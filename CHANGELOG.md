# Bookmark Explorer Changelog

## [v8.2.2] - 2026-12-29 "Support Links Update"

### Added
- **Update Alerts (Store + GitHub Releases)**: Checks for newer versions via the browser's built-in `onUpdateAvailable` / `requestUpdateCheck` APIs and a once-daily anonymous check to `api.github.com/repos/eddy315west/Bookmark-Explorer/releases/latest`. Shows a Dashboard banner ("Reload to Update" for store-staged updates, "Get Update" for GitHub releases, with a 3-day "Later" snooze) and a single browser notification per new version.

### Changed
- **Support links (Sidebar)**: Replaced "Support via CashApp" with "Support via Venmo" (`https://venmo.com/u/eddy787west`).
- **Icons**: Added crisp inline SVG icons for both PayPal and Venmo in the sidebar footer, replacing emoji icons.
- **Website link**: Added a `www.metrouiapps.com` button with a globe icon in the sidebar footer linking to `https://www.metrouiapps.com`.
- **Sidebar scrolling**: Added `overflow-y: auto` to `.sidebar` so footer buttons stay accessible on shorter screens.
- **Privacy policy**: Documented the daily anonymous GitHub release version check in Section 5.6.
- Version bumped to 8.2.2 in `manifest.json`, store description and privacy policy header. No new permissions or host permissions.

## [v8.2.1] - 2026-10-21 "Domain Sort Update"

### Added
- **Apply Order to Chrome (Folder Manager)**: New button, shown when a sort other than "Default Order" is selected, that writes the on-screen order into the real bookmark folder so it appears in Chrome's bookmarks bar and Bookmark Manager. Works with Title, URL and Domain sorts. Subfolders stay at the top in their current order, nothing is deleted, and it asks for confirmation first.
- **Sort choice is remembered**: The Folder Manager "Sort" menu keeps your last choice between sessions (`mgrSortMode` in local storage).
- **`BMX_SITES.domainSortKey()`** in `site_folders.js`: shared domain sort key built on the same host and base-domain rules as Group by Website.

### Fixed
- **Domain name (A-Z) sort grouped sites poorly**: It only removed the first `www.` found anywhere in the hostname and ignored subdomains, so gist.github.com and docs.google.com were filed under "g" and "d" apart from their sites. It now sorts by site (base domain), then full host, then title, strips only a leading `www.`/`m.`, and puts non-web links (file:, javascript:, chrome:) last instead of first.

### Changed
- Version bumped to 8.2.1 in `manifest.json`, the store description and the privacy policy header. The privacy policy text is unchanged; this release adds no new permissions, services or data use.

## [v8.2.0] - 2026-10-16 "Website Folders Update"
_Chrome Web Store release. Also includes everything from v8.1.0 below, which was not published to the store on its own._

### Added
- **Group by Website (Folder Cleanup → Autocategorizer)**: New default "Group by: Website" mode puts every link from the same site into one folder: all GitHub links in "GitHub", all YouTube links in "YouTube", and so on. No API key needed. Subdomains are merged (gist.github.com and github.io go to GitHub; youtu.be and m.youtube.com go to YouTube), well-known sites get proper names (Google Docs, X (Twitter), Stack Overflow...), and other sites take their name from the domain with capitalization borrowed from your bookmark titles (MarineTraffic, VesselFinder) or uppercased when short (BBC).
  - **Min links per site folder** (default 2): sites with fewer links stay where they are, so you don't get a folder per one-off link.
  - **Leave Bookmarks Bar alone** (on by default): bar links are never moved, and folders on the bar are never used as targets.
  - Links already in their site folder are skipped. An existing folder with the site's name is reused (one in "Other bookmarks" preferred); otherwise a new one is created in "Other bookmarks".
  - Every suggested move is listed with where it comes from, and each can be unticked before "Apply Smart Moves".
  - The previous Gemini topic sort is still available as "Group by: Topic (Gemini AI)".
- **Auto-Filing "File into" setting (Backup & Tools)**: Background auto-filing now defaults to website folders. Each new bookmark you save goes into its site's folder, which is created once you have a second link from that site. No API key is needed for this mode. The old "Topic folder + #tags (Gemini AI)" mode is still available.
- **`site_folders.js`**: Shared site-naming rules used by both the popup and the background auto-filer.

### Fixed
- Topic-mode suggestions now escape the AI-generated folder name before showing it.
- "Rate us" link pointed to the old Chrome Web Store address (and to the wrong ID when running unpacked); it now opens this extension's reviews page.
- The Gemini key card still said the key was "saved to Chrome Sync" (English, Spanish and Japanese); it now says it is stored only on this computer.

### Changed (Chrome Web Store compliance)
- **Removed the unused Google Drive sync permissions** (`identity`, the `oauth2` block with its placeholder client ID, and the `www.googleapis.com` host permission). Drive backup never worked without a real OAuth client ID. Its card now stays hidden until one is configured; GitHub Gist backup and JSON/HTML export are unaffected.
- **Folder Manager grid screenshots load lazily**: page URLs are sent to thum.io only while grid view is actually showing, instead of for every bookmark whenever a folder was opened.
- **Privacy policy rewritten for 8.2.0**: lists every third-party service (Gemini, Google favicons, Google Fonts, thum.io, Internet Archive, GitHub), exactly what each receives and when, and the current permission set (`scripting`/`activeTab` added, `identity` removed).
- **New store description** with a "What's new in 8.2.0" section and accurate privacy wording; manifest summary updated.

## [v8.1.0] - 2026-10-10 "Stability & Safety Update"
### Added
- **Protect Bookmarks Bar (Duplicates Finder)**: New toggle (on by default, remembered) that locks every bookmark on the Bookmarks Bar, including inside its folders. Protected items still appear in duplicate groups with a yellow "Protected" badge, but their checkboxes are disabled, "Select All except Oldest/Newest" skips them, and the delete step filters them out as a final safety net.
- **Shared Gemini settings (`gemini.js`)**: Every AI feature now reads its model names from one file.

### Fixed
- **AI features were all failing**: Google retired `gemini-1.5-flash` and `text-embedding-004`. Text features now use the `gemini-flash-latest` alias (follows Google's newest Flash model) and Deep Search uses `gemini-embedding-2`. Pages indexed with the old embedding model fall back to keyword scoring instead of returning nonsense matches.
- **Auto-Filing grabbed bookmarks the extension made itself**: Saved sessions, shared-folder imports, tab-group conversions and browser imports were being pulled out of their folders (and fired one Gemini call each). Only a single new bookmark (Ctrl+D / the star) is auto-filed now. Category answers wrapped in [brackets] or **bold** are cleaned up.
- **Offline Archive (MHTML) did nothing in Chrome/Brave**: The background service worker has no `URL.createObjectURL`; the archive is now handed to Downloads as a data URL and named after the page. The menu item is hidden where pageCapture doesn't exist (Firefox).
- **Page title lookup always came back empty**: `fetchMeta` used `no-cors`, which returns an empty body.
- **Image fallbacks never ran**: 8 inline `onerror=""` handlers were blocked by the MV3 Content Security Policy (same class of bug as v5.3.1). Replaced with a single `data-fallback` listener.
- **Google Drive button ran twice per click**: Two click handlers were attached, so each click signed in and uploaded two backups. Also shows a clear message while the OAuth client ID is still the placeholder.
- **Tag table favicons were broken**: They used Chrome's `_favicon` endpoint without the permission it needs.
- **Garbled arrows (`âž”`)** in duplicate and stale-bookmark folder paths in the 8.0.0 package, plus a broken edit-pencil icon in Folder Manager rows.
- **Duplicates scan button** switched its label to "Scan Bookmarks" after the first scan.
- **Duplicate context-menu errors on update**: Menus are cleared before being recreated.

### Security
- **Bookmark text is escaped everywhere it becomes HTML** (69 places, plus the AI chat answer). A crafted title, for example from an imported Share Code, could previously run script inside the extension.
- **Command palette (Ctrl+Shift+K) rebuilt with safe DOM methods**, so bookmark titles can't inject HTML into the website you open it on, and `javascript:` bookmarks are never navigated to.
- **The palette is now injected only when you press the shortcut** (`scripting` + `activeTab`) instead of running on every website, which removes the "read and change all your data on all websites" install warning.
- **Gemini API key stays in local storage only**: It is no longer copied to browser sync, and an existing synced copy is moved to local storage and removed on first open. The key is now sent in the `x-goog-api-key` header instead of the URL.

### Changed
- `inject.js` (a Node.js i18n build helper) moved out of the extension into `dev_tools\`.
- Firefox build is now generated from the Chrome folder by `sync_version.py`, so the two can't drift apart again.

## [v8.0.0] - "Visual & AI Smart Engine Update"
### Added
- **Visual Polish & Micro-interactions**: Added 3D card hover tilt effects, radial flashlight reflection glows on cards, macOS-style glassmorphism backdrop-blur on sidebars and panels, and cubic-bezier elastic tab slide transitions.
- **Smart Folders & Dynamic Rule Builder**: Created a dynamic tag/rule creator to build folders based on title, URL, age, or domain parameters.
- **AI Tooltip Summaries**: Upgraded RAG tooltip cards with automatic HTML reading time estimates, neon accents, and smooth fade transitions.

## [v7.0.0] - "Launch Edition"
### Added
- **Google Drive Sync**: Securely back up your entire visual workspace to Google Drive with 1-click OAuth integration.
- **Tab Groups Integration**: Instantly convert Chrome Tab Groups into colored bookmark folders directly from the Session Manager.
- **Deep Search Markdown Notes**: Write custom notes on your bookmarks from the Folder Manager. Notes are embedded into the Deep Search AI database for semantic querying.
- **Web Store Compliance**: Hardened manifest permissions (`tabGroups`, `identity`), added explicit `host_permissions` for Google APIs, and prepared for V3 Store deployment.

## [v6.0.1] - "API Key Hotfix"
### Fixed
- **Bug Fix**: Fixed a bug where entering the Gemini API key into the Backup & Tools tab saved it exclusively to Cloud Sync, rendering the local AI Chat, Command Palette, and Deep Search features unable to read it. Saving the API key now synchronizes it to both Cloud Sync and Local Storage.

## [v6.0.0] - "God-Tier Features"
### Added
- **AI RAG System**: Talk to your bookmarks directly from the AI Chat tab using Gemini.
- **Session Manager**: Save all currently open tabs as a dated bookmark folder with a single click and restore them later.
- **Offline Archiving**: Right-click to download a complete MHTML archive of any page for offline viewing.
- **GitHub Gist Cloud Sync**: Backup and restore your entire workspace JSON to a secret GitHub Gist, bypassing browser sync limits.
- **AI Auto-Tagging & Smart Playlists**: The Gemini Auto-Filing prompt now generates `#tags` and appends them to your titles, powering dynamic Smart Playlist folders in the sidebar.

## [v5.3.3] - "Privacy Policy Update"
### Changed
- **Compliance**: Completely rewrote `PRIVACY_POLICY.md` to satisfy all Chrome Web Store submission requirements. The new policy explicitly documents: (1) all categories of data accessed/processed, (2) why each category is needed, (3) how each category is handled and stored, (4) all third-party services the Extension contacts and when, (5) a complete permissions justification table, and (6) user rights and contact information.


## [v5.3.2] - "Scanner CORS Hotfix"
### Fixed
- **Bug Fix**: Added `chromewebstore.google.com` and `chrome.google.com` to the Broken Links Scanner exclusion list. The previous hotfix (v5.3.1) only added these exclusions to the Deep Search Indexer, but the Broken Links Scanner also needed them to prevent uncatchable CORS fetch blockage errors in the console.


## [v5.3.1] - "CSP Hotfix"
### Fixed
- **Bug Fix**: Removed an inline javascript event handler (`onmouseover`) that was violating Chrome's strict Content Security Policy (CSP). 
- **Bug Fix**: Added `chromewebstore.google.com` and `chrome.google.com` to the Deep Search Indexer exclusion list to prevent CORS fetch blockage errors.


## [v5.3.0] - "Serverless Shared Folders (Phase 4)"
### Added
- **New Feature**: Added Serverless Shared Folders! In the Folder Manager tab, you can now click "Share Folder" to instantly compress any directory (including all its nested subfolders and bookmarks) into a single copyable Share Code. Anyone with the extension can paste this code using the "Import Shared Folder" button to securely duplicate your entire folder structure directly into their browser, with zero backend servers required!


## [v5.2.0] - "Zero-Click Auto-Filing (Phase 3)"
### Added
- **New Feature**: Added a true "Zero-Click Background Auto-Filing" system! The exact moment you press "Ctrl+D" or click the star to save a bookmark, the extension's AI instantly analyzes the page, figures out the correct category, and files it away automatically into the right folder behind the scenes.


## [v5.1.0] - "The Deep Search Engine (Phase 2)"
### Added
- **New Feature**: Added a "Deep Search Engine" that uses IndexedDB to securely scrape and index the raw HTML text of all your bookmarks. You can now search for any specific word or paragraph inside the actual content of the bookmarked pages!


## [v5.0.0] - "The God-Tier Update (Phase 1)"
### Added
- **New Feature**: Added a "Visual Gallery Mode" that progressively fetches high-resolution hero images of your bookmarks and displays them in a gorgeous Pinterest-style masonry grid layout.
- **Added**: Full Japanese (`ja`) translation added to the app.
- **Fixed**: Custom SVG country flags to ensure OS compatibility.

## [v4.2.0] - 2026-06-21 "The International Edition"
### Added
- **New Feature**: Added full Internationalization (i18n) support.
- **New Feature**: Added dynamic language switching via the Settings UI.
- **Added**: English and Puerto Rican Spanish (`es-PR`) language locales.
- **Refactoring**: Extracted all text into a dynamic `locales.js` dictionary.

## [v4.1.0] - "The Ultimate Edition"
### Added
- **Visual Analytics Dashboard**: A brand-new tab featuring beautiful, interactive charts showing your top bookmarked domains and folder distribution.
- **AI Smart Sort**: In the Folder Manager, use Gemini AI to automatically analyze, group, and securely sort loose bookmarks into newly generated smart folders with a single click.
- **Auto-Heal Broken Links**: Renamed and highlighted the Wayback Machine integration so you can automatically rescue dead 404 links by replacing them with working archives.

## [v4.0.1] - "God Mode Patch"
### Fixed
- **UI Interaction**: Made the empty-state "Start Broken Links Scan" text fully clickable so users don't have to hunt for the actual scan button.

## [v4.0.0] - "God Mode"
### Added
- **Command Palette**: Press `Ctrl+Shift+K` (or Mac equivalent) to open a floating semantic command palette over any website, allowing you to instantly search and navigate to your bookmarks.
- **AI Auto-Categorizer**: Connect your Gemini API Key in the Folder Cleanup tab to automatically semantically sort your chaotic root bookmarks into 5 perfectly neat categories with a single click.
- **Wayback Machine Integration**: Broken links can now be automatically resurrected and updated to their latest working snapshots from the Internet Archive Wayback Machine.
- **3D Node Map Visualizer**: Explore your entire bookmark universe in an interactive, physics-based 3D constellation.
- **Cloud Auto-Backup**: Seamlessly authenticate and upload your entire Bookmark JSON snapshots to Google Drive with 1-click.
- **Tab Group Sessions**: Session Saver now allows you to natively restore entire sessions into colored Chrome Tab Groups!
- **Onboarding Flow**: A brand-new visually stunning welcome page automatically opens upon installation to introduce the God Mode features.
- **Support the Dev**: Added direct PayPal and CashApp donation buttons in the sidebar for users to support future updates.
## [v3.0.0] - "The Ultimate Edition"
### Added
- **Visual Bookmark Grid**: Added a toggle in the Folder Manager to switch between a dense table view and a visual grid with image previews (powered by Thum.io) for bookmarks.
- **Smart Search & Tagging Engine**: New dedicated sidebar tab for globally searching titles, URLs, and automatically extracted `#tags` from bookmark titles.
- **Tab Session Saver**: New dashboard widget to save currently open tabs as a restorable session to safely declutter your active browser window.
- **Automated Background Monitor**: Integrated a background service worker that triggers a weekly desktop notification reminding you to run health checks on your bookmarks.
- **Read-It-Later Manager**: Added a native right-click context menu integration to save any webpage or link directly to a dedicated "Read-It-Later" queue on the dashboard.

All notable changes to this project will be documented in this file.

## [2.0.0] - 2026-06-20
### Added
- ☁️ **Native Cloud Sync**: Custom workspace settings, theming, and API keys now automatically sync across all your Chrome browsers using `chrome.storage.sync`.
- 🤖 **AI Summarizer Integration**: Generate powerful 1-sentence AI descriptions for bookmarks directly inside the Folder Manager via your own Gemini API key.
- 🚑 **Automated Wayback Machine 404 Rescue**: Seamlessly auto-repair dead or broken links by locating the latest snapshot from the Internet Archive automatically.

---

## [1.5.0] - 2026-06-20
### Added
- 📊 **Animated Data Visualization**: Interactive SVG dashboard charts showing bookmark category distributions.
- 🖼️ **Website Meta Previews**: Rich glassmorphic tooltips displaying a website's title and favicon on hover.
- 🎨 **Custom Color Theming**: Advanced Settings pane for selecting vibrant custom neon accent colors with CSS variable persistence.
- 📥 **Advanced Export Reports**: Downloadable CSV/JSON reports for duplicates and broken links.
- ⌨️ **Keyboard Shortcuts**: Global power-user hotkeys for swift tab navigation, scanning, and deleting items.

## [1.4.0] - 2026-05-26
### Added
- 🔍 Domain Exclusions Skip List: Configure whitelisted keywords/domains in a settings drawer to bypass connection checking on local, slow, or internal links.
- 🏷️ Bulk Folder Manager Operations: Direct table checkboxes supporting bulk Open Tabs, bulk Delete, bulk Prefix Title rename, and bulk Relocations.
- 📈 Stale Links Aging Analyzer: Audit creations by age limits (1 year, 2 years, 5 years) inside Cleanup tab for swift purging.
- 🧠 Semantic AI Autocategorizer: Scrapes unorganized roots and automatically clusters matching links into 5 primary category directories in one click.
- Hover Status Details: Micro-UX mouse tooltips explaining connection statuses natively with `cursor: help` styling.

## [1.3.0] - 2026-05-23
### Added
- Premium Dark-Mode Sidebar Layout: A high-fidelity tabbed interface optimizing screen space with elegant glassmorphism.
- Interactive Workspace Dashboard: An overall visual health score, dynamic CSS bar charts showing domain distribution, and key count cards.
- Smart Duplicates Tracing: Compares bookmarks using standard exact matches or smart normalizers (ignoring protocols, www subdomains, trailing slashes, and query/tracking params).
- GET Fallback Network Verification: Prevents false-positives in broken links scanner by automatically falling back to GET requests when servers reject HEAD methods.
- Deep Recursive Cleanup: Multi-pass bottom-up cleaner targeting empty subdirectories, and cross-parent duplicate folder merging.
- VS-Code Styled Folder Manager: Expandable directory navigation alongside bookmark details, inline actions, and banner-guided move mode.
- Backup snapshots: Full export and restoration engines in JSON and Netscape-compliant HTML.

## [1.2.1] - 2026-05-13
### Added
- Bulk Smart Repair: Added a "Smart Fix All" button to the broken URL results. You can now attempt to repair all broken links at once with a single click.
- Batch Processing UI: Added progress tracking and status updates for bulk repair tasks.

## [1.2.0] - 2026-05-13
### Added
- Smart Repair Engine: New "Auto-Fix" feature for broken bookmarks. It automatically tests alternative URL variations (HTTPS upgrade, WWW toggle) and repairs links that have moved to a different protocol or subdomain.
- Animation: Added visual feedback during the repair process.

## [1.1.9] - 2026-05-13
### Added
- Verification Tools: Added an "Open URL" button to scan results for broken links and duplicates. This allows you to verify if a link is truly broken before taking action.
- Action Container: New UI layout for handling multiple actions per result item.

## [1.1.8] - 2026-05-13
### Added
- Bookmark Editor: Added the ability to edit broken bookmark URLs directly from the scan results. This allows users to fix dead links instead of just deleting them.
- Enhanced UI: Added edit icons to result items for a better workflow.

## [1.1.7] - 2026-05-13
### Fixed
- Permission Audit: Removed the unused `storage` permission as requested by the Chrome Web Store review.
- Documentation: Updated Privacy Policy and Store description to accurately reflect current permission usage.

## [1.1.6] - 2026-05-10
### Changed
- Review Optimization: Moved broad host permissions (`<all_urls>`) to optional permissions.
- Security: The extension now only requests full network access when the user explicitly starts a Broken URL scan. This follows the "Least Privilege" principle and reduces review time.

## [1.1.5] - 2026-05-10
### Changed
- Performance Optimization (Phase 3): Implemented a sophisticated worker pool with a sliding window concurrency model.
- Faster Scanning: Increased concurrent requests to 10 and eliminated "lock-step" delays, resulting in significantly faster URL verification.

## [1.1.4] - 2026-05-10
### Changed
- UI Smoothing (Phase 2): Optimized status throttling to 200ms for smoother visual feedback.
- Detailed Error Reporting: Refined error messages to show specific status codes (e.g., "404 Not Found") and "Connection Failed" for better clarity.

## [1.1.3] - 2026-05-10
### Added
- Store Readiness: Prepared all assets for Google Chrome Web Store publication.
- Documentation: Added Privacy Policy and Store Description.
- Metadata: Updated manifest with offline support and official release naming.

## [1.1.2] - 2026-05-09
### Added
- Scan Controls: Added Pause, Resume, and Stop buttons to the Broken URL scanner for better control over long-running tasks.
- Enhanced Error Detection: Now identifies specific HTTP status codes (like 404 Not Found) by bypassing CORS using background service workers.
- Progress Details: Displays specific failure reasons (e.g., Timeout, HTTP 404, Network Error) in the results list.
### Changed
- Improved Performance: Optimized URL scanning with background fetching and adjusted concurrency for better stability.
- UI Smoothing: Throttled status updates during scanning to eliminate visual flickering.
- Increased Timeout: Extended scan timeout to 10 seconds to improve accuracy on slower websites.


## [1.1.1] - 2026-05-03
### Fixed
- Final Logo Fix: Converted the logo to a proper transparent PNG format, ensuring compatibility with all browser areas (Extensions page, toolbar, etc.).

## [1.1.0] - 2026-05-03
### Fixed
- Logo Display: Fixed an issue where the extension logo was not showing due to an incorrect file extension (converted to .jpg).

## [1.0.9] - 2026-05-03
### Added
- Toolbar Icon: The extension logo now appears correctly in the browser toolbar.
- Enhanced Visibility: Ensured the logo is displayed on the browser's extensions management page.

## [1.0.8] - 2026-05-03
### Added
- Custom Logo: Integrated the new "Bookmark Explorer" logo into the header with a modern glow effect.
- Extension Icons: Registered the new logo as the official extension icon in the browser.
### Removed
- Language Selection: Removed the unused language selection box and associated translation logic to streamline the interface.

## [1.0.7] - 2026-05-03
### Changed
- Refined Header: Cleaned up the header layout for a more focused user experience.

## [1.0.6] - 2026-05-03
### Added
- Internationalization (i18n): Added support for multiple languages.
- Language Support: Added Puerto Rico Spanish (Español de Puerto Rico) as a selectable language.

## [1.0.5] - 2026-05-03
### Added
- Flatten Bookmarks: A new tool to move all bookmarks from every subfolder into the main Bookmarks folder at once, leaving subfolders empty.

## [1.0.4] - 2026-05-03
### Added
- Folder Manager: A new interactive menu to view all bookmark folders, create new folders, move bookmarks, and delete folders.

## [1.0.3] - 2026-05-03
### Changed
- Launch Behavior: The extension now always opens in a new tab when clicked, providing a full-screen experience immediately.

## [1.0.2] - 2026-05-03
### Added
- Full Tab View: Added a button to open Bookmark Explorer in a new tab for a larger interface and better progress tracking.

## [1.0.1] - 2026-05-03
### Added
- Feature: Individual selection for broken URL removal. Users can now check/uncheck specific links to keep or delete.

## [1.0.0] - 2026-05-03
### Added
- Initial release of Bookmark Explorer.
- Implemented Bookmark Scanner.
- Added feature to find and remove duplicate bookmarks.
- Added feature to find and remove empty folders.
- Added feature to merge duplicate folders (folders with the same name in the same parent).
- Added feature to find broken URL bookmarks.
