Privacy Policy for Bookmark Explorer: God Mode
Extension Name: Bookmark Explorer: God Mode Extension ID: labdfmeeeobgdpefdeipejmnhjjfndon Developer: Available via Chrome Web Store Developer Contact Page Last Updated: December 29, 2026 (applies to versions 8.2.0–8.2.2) Effective Date: October 16, 2026

This Privacy Policy describes how the Bookmark Explorer: God Mode browser extension ("the Extension," "we," "us," or "our") accesses, uses, stores, and shares information when you use it.

Summary: The developer runs no servers and receives none of your data. Your bookmarks and settings stay in your browser. Some optional features contact third-party services (listed in Section 5); each one is named there together with what it receives and when.

1. Information the Extension Accesses
1.1 Bookmark Data
What: The titles, URLs, dates and folder structure of your browser bookmarks.
Why: This is the core of every feature: organizing into website folders, duplicate detection, broken-link scanning, the folder manager, search, and the gallery.
How: Processed locally in your browser. It is only sent outside your browser by the optional features described in Section 5.
1.2 Open Tabs
What: The titles and URLs of your open tabs, and your tab groups.
Why: Used only when you save a session or convert tab groups into bookmark folders.
How: Read at the moment you use those features and saved as bookmarks in your own browser.
1.3 Keys You Provide
Google Gemini API key (optional, for AI features) and GitHub personal access token (optional, for Gist backup).
How: Stored only on this computer in chrome.storage.local. Since version 8.1.0 the Gemini key is no longer copied to browser sync. Each key is sent only to the service it belongs to (Gemini key to generativelanguage.googleapis.com in a request header; GitHub token to api.github.com).
1.4 Preferences
What: Theme, language, toggle states (for example Auto-Filing and Protect Bookmarks Bar), and similar settings.
How: Stored in chrome.storage.local. Only your theme and language choice are stored in chrome.storage.sync, which your browser syncs across your own signed-in devices.
1.5 Web Page Content (Deep Search, optional)
What: When you choose to build the Deep Search index, the Extension downloads the text of your bookmarked pages.
How: Stored only in your browser's local IndexedDB. chrome://, edge://, file:// and Chrome Web Store pages are skipped. If you have entered a Gemini API key, part of each page's text is also sent to Gemini (see 5.1).
2. What We Do NOT Collect
No analytics, telemetry, crash reports, cookies or tracking of any kind.
No browsing history beyond the bookmarks and tabs described above.
No accounts, and no developer-run servers or databases. The developer cannot see your data.
Your data is never sold, rented, or shared for advertising.
3. How Information Is Used
Only to provide the Extension's features: organizing bookmarks (including the website-folder sorter and auto-filing), finding duplicates, empty folders and broken links, previews and gallery images, search, the optional AI features, backups, and folder sharing codes.

4. Data Storage
Data	Where it is stored	Controlled by
Bookmarks	Your browser's bookmark store	You / your browser
Preferences and keys	chrome.storage.local (this computer)	You
Theme and language	chrome.storage.sync (your browser account's sync)	You / your browser
Deep Search index	IndexedDB (this computer)	You
Gist backup (optional)	A secret Gist in your own GitHub account	You
5. Third-Party Services
These requests come from your browser directly to the service, never through the developer.

5.1 Google Gemini API (generativelanguage.googleapis.com), optional
Used only if you enter your own Gemini API key, and only by the AI features you choose to use:

Topic auto-filing (only when Auto-Filing is set to "Topic"): the title and URL of each bookmark you save.
AI Autocategorizer (Topic mode) and AI Smart Sort: titles and URLs of the bookmarks being sorted.
AI descriptions: titles and URLs of the selected bookmarks.
Deep Search with AI: up to 5,000 characters of each indexed page's text, and your search queries.
AI Chat: your question plus excerpts of matching indexed pages.
Weekly digest: the titles of up to 5 older bookmarks.
The Website sorting mode and Website auto-filing (the defaults) use no AI and send nothing to Gemini. Privacy policy: Google Privacy Policy

5.2 Google favicon service (www.google.com/s2/favicons)
To show site icons, the domain name of each displayed bookmark (for example github.com, not the full URL) is requested from Google.

5.3 Google Fonts (fonts.googleapis.com)
The Extension's pages load their typeface from Google Fonts, which receives a standard request from your browser.

5.4 thum.io (image.thum.io)
Folder Manager's grid view shows page screenshots. While that view is open, the full URL of each bookmark shown is sent to thum.io to generate its screenshot. Nothing is sent in list view. Privacy policy: thum.io

5.5 Internet Archive (archive.org)
Only when you click Auto-Heal (Wayback Machine) in the Broken Links scanner: the URLs of the selected broken bookmarks are sent to look up archived copies. Privacy policy: Internet Archive

5.6 GitHub (api.github.com)
Update check (automatic, daily): Once every 24 hours, the Extension makes a plain anonymous GET request to api.github.com/repos/eddy315west/Bookmark-Explorer/releases/latest to see whether a newer version has been published. No bookmarks, settings, tokens, or personal identifiers are sent (only your browser's standard request headers).
Gist backup (optional): Only if you enter a GitHub token and use Gist backup or restore: a backup of your bookmarks is saved to (or read from) a secret Gist in your own GitHub account. Privacy policy: GitHub Privacy Statement
5.7 Your Bookmarked Websites
The Broken Links Scanner, Deep Search indexer, page-title lookup and Visual Gallery request your bookmarked pages directly, the same as visiting them. These run only when you start those features, after you grant the optional site-access permission.

6. Permissions
Permission	Why it is needed
bookmarks	Read, create, move, rename and delete bookmarks, the core function of the Extension.
storage	Save your settings and keys on this computer.
tabs	Read open tab titles and URLs for the Session Manager and to open bookmarks in tabs.
tabGroups	Convert your tab groups into bookmark folders.
scripting, activeTab	Show the Ctrl+Shift+K search palette on the current page. It is injected only into the tab where you press the shortcut. The Extension has no standing access to websites.
contextMenus	Right-click "Save to Bookmark Explorer (Read Later)" and "Archive Offline" items.
alarms, notifications	Weekly bookmark health reminder and the optional weekly digest.
generativelanguage.googleapis.com (host)	Lets background auto-filing in Topic mode and the weekly digest reach the Gemini API with your own key.
<all_urls> (optional host access)	Requested only when you first use the Broken Links Scanner, Visual Gallery or Deep Search, to check links and read pages.
pageCapture, downloads (optional)	Requested only when you choose to enable offline MHTML archiving.
7. Children's Privacy
The Extension is not directed at children under 13 and does not knowingly collect information from children.

8. Your Choices
Use Website mode (the default) for organizing and auto-filing to keep everything off AI services.
Remove your Gemini key or GitHub token at any time: clear the field in Backup & Tools and save.
Uninstalling the Extension removes its local storage, keys and Deep Search index.
9. Changes to This Policy
When this policy changes, the "Last Updated" date above is updated.

10. Contact
Questions or requests can be sent through the Extension's Chrome Web Store page: https://chromewebstore.google.com/detail/bookmark-explorer-god-mod/labdfmeeeobgdpefdeipejmnhjjfndon
