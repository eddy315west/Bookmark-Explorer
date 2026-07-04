# Privacy Policy for Bookmark Explorer: God Mode

**Extension Name:** Bookmark Explorer: God Mode
**Extension ID:** labdfmeeeobgdpefdeipejmnhjjfndon
**Developer:** Available via Chrome Web Store Developer Contact Page
**Last Updated:** July 4, 2026
**Effective Date:** July 4, 2026

---

This Privacy Policy describes how the Bookmark Explorer: God Mode Chrome Extension ("the Extension," "we," "us," or "our") collects, uses, stores, and shares information about you when you use the Extension. We are committed to protecting your privacy and being fully transparent about our data practices.

By installing or using the Extension, you agree to the practices described in this Privacy Policy.

---

## 1. Information We Collect

The Extension may access or process the following categories of information. **All data is processed locally on your device and is never transmitted to our servers.**

### 1.1 Bookmark Data
- **What is collected:** The titles, URLs, and folder structure of the bookmarks stored in your Chrome browser.
- **Why it is collected:** This data is necessary for the Extension's core features — including searching, duplicate detection, broken link scanning, folder organization, visual gallery display, and the AI auto-filing feature.
- **How it is used:** Bookmark data is read and processed entirely on your local device. It is not sent to any server operated by the Extension developer.

### 1.2 User-Provided API Keys
- **What is collected:** If you choose to enable the AI auto-categorization feature, you must enter a Google Gemini API key in the Extension settings.
- **Why it is collected:** The API key is required to authenticate requests to the Google Gemini API on your behalf.
- **How it is used:** Your API key is stored locally in your browser using `chrome.storage.local`. It is transmitted **only** to `https://generativelanguage.googleapis.com` (Google's Gemini API) when you explicitly use the AI features. The key is never sent to the Extension developer or any other third party.

### 1.3 Extension Preferences and Settings
- **What is collected:** Your workspace preferences, such as theme settings, toggle states (e.g., Deep Search enabled, Auto-Filing enabled), concurrency settings, and keyword exclusion lists.
- **Why it is collected:** To remember your preferences between Extension sessions.
- **How it is used:** Stored locally via `chrome.storage.local` and optionally synced across your signed-in Chrome devices using `chrome.storage.sync` (Google's native Chrome sync infrastructure). No preference data is ever sent to the Extension developer.

### 1.4 Webpage Content (Deep Search Index)
- **What is collected:** If you explicitly activate the "Build Deep Search Index" feature, the Extension will attempt to fetch the visible text content of the web pages your bookmarks point to.
- **Why it is collected:** To create a local full-text searchable index of your bookmarks stored in your browser's local `IndexedDB` database.
- **How it is used:** The fetched page text is stored only in your browser's local `IndexedDB`. It is never transmitted to the Extension developer or any third party. The Extension explicitly skips `chrome://`, `edge://`, `file://`, `chrome.google.com`, and `chromewebstore.google.com` URLs during this process.

---

## 2. Information We Do NOT Collect

We want to be completely explicit about what we do **not** collect:

- We do **not** collect any personally identifiable information (PII) such as your name, email address, or location.
- We do **not** collect your browsing history, visited URLs, or any data outside of your explicitly saved bookmarks.
- We do **not** run any analytics, telemetry, or crash-reporting systems that transmit data from your browser to our servers.
- We do **not** use cookies or any web tracking mechanisms.
- We do **not** have servers, databases, or cloud infrastructure that stores your data.

---

## 3. How We Use Your Information

The information processed by the Extension is used **solely** to provide and improve the Extension's core features, including:

- Displaying, searching, and organizing your bookmarks.
- Detecting duplicate bookmarks and empty folders.
- Scanning bookmark URLs to identify broken or unreachable links.
- Fetching Open Graph preview images for the Visual Gallery view.
- Auto-categorizing newly created bookmarks using the Google Gemini API (only when you provide an API key and enable this feature).
- Building a local full-text search index for the Deep Search feature (only when explicitly triggered by you).
- Encoding and decoding folder structures for the Serverless Folder Sharing feature.

---

## 4. Data Storage

| Data Category | Storage Location | Controlled By |
|---|---|---|
| Extension preferences & API keys | `chrome.storage.local` (on-device) | You (the user) |
| Synced preferences | `chrome.storage.sync` (Google Chrome Sync) | Google Chrome |
| Deep Search page text index | Browser `IndexedDB` (on-device) | You (the user) |
| Bookmark data | Chrome's native bookmark store | Google Chrome |

**The Extension developer has no access to any of the data listed above.**

---

## 5. Data Sharing and Third-Party Services

We do **not** sell, rent, trade, or share your data with advertisers, data brokers, or any third parties for commercial purposes.

The Extension makes network requests to the following **third-party services** under specific, user-initiated conditions only:

### 5.1 Google Gemini API
- **When contacted:** Only when you have provided a Gemini API key and enabled the AI Auto-Filing feature.
- **Data sent:** The title and URL of a newly created bookmark.
- **Privacy policy:** [Google Privacy Policy](https://policies.google.com/privacy)

### 5.2 Internet Archive (Wayback Machine)
- **When contacted:** Only when you click the "Auto-Heal (Wayback Machine)" button in the Broken Links scanner.
- **Data sent:** The URL of a selected broken bookmark, sent to `https://archive.org/wayback/available`.
- **Privacy policy:** [Internet Archive Privacy Policy](https://archive.org/about/terms.php)

### 5.3 Target Bookmark Websites
- **When contacted:** When you run the Broken Links Scanner or the Deep Search Indexer, or when the Visual Gallery feature fetches preview images.
- **Data sent:** A standard HTTP `GET` request to the bookmark's URL. This is functionally identical to a normal browser visit. No additional tracking headers or data are added by the Extension.

---

## 6. Permissions Justification

The following browser permissions are requested by the Extension. Each permission is actively used and necessary:

| Permission | Justification |
|---|---|
| `bookmarks` | Required to read, create, move, rename, and delete bookmarks — the core function of the Extension. |
| `storage` | Required to save your settings and API keys locally via `chrome.storage.local` and `chrome.storage.sync`. |
| `tabs` | Required to read the title and URL of your currently open tabs (used by the Session Manager and Command Palette features). |
| `activeTab` | Required to interact with the currently active browser tab for certain content-related features. |
| `scripting` | Required to inject content scripts into tabs for page-content analysis features. |
| `contextMenus` | Required to add right-click context menu options for quick bookmark actions. |
| `<all_urls>` (Host Permission) | Required for the Broken Links Scanner (to check if bookmark URLs are reachable), the Visual Gallery (to fetch Open Graph preview images), and the Deep Search Indexer (to fetch page text). This is an **optional** permission requested only at the moment these features are first used. |

---

## 7. Children's Privacy

The Extension is not directed toward children under the age of 13, and we do not knowingly collect any information from children. If you believe a child has provided information through the Extension, please contact us so we can take appropriate action.

---

## 8. Changes to This Privacy Policy

We may update this Privacy Policy from time to time to reflect changes in our practices or for other operational, legal, or regulatory reasons. We will update the "Last Updated" date at the top of this policy whenever changes are made. Your continued use of the Extension after any such changes constitutes your acceptance of the new Privacy Policy.

---

## 9. Your Rights and Choices

Because the Extension does not collect or store your data on our servers, most standard data rights (access, deletion, portability) are already inherently satisfied — your data lives in your own browser and is fully under your control. You may:

- Clear the Deep Search Index at any time from the Extension's Settings tab.
- Remove your API key from the Extension settings at any time.
- Uninstall the Extension at any time, which will remove all `chrome.storage.local` data associated with the Extension.

---

## 10. Contact Information

If you have any questions, concerns, or requests regarding this Privacy Policy or our data practices, please contact the developer through the official Chrome Web Store support page for this Extension:

**Chrome Web Store Listing:** [https://chromewebstore.google.com/detail/bookmark-explorer/labdfmeeeobgdpefdeipejmnhjjfndon](https://chromewebstore.google.com/detail/bookmark-explorer/labdfmeeeobgdpefdeipejmnhjjfndon)

---

*This privacy policy was last reviewed and updated on July 4, 2026.*
