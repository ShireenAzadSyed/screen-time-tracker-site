# Privacy Policy for Screen Time Tracker

**Last Updated:** November 26, 2026

**Screen Time Tracker** ("the Extension") is committed to protecting your privacy. This Privacy Policy outlines how the Extension handles information when you use it.

---

### 1. Information Collection and Storage

- **Local Browsing & Video Activity**: The Extension measures the active time you spend on websites you visit. For YouTube, it additionally records video metadata (video ID, title, channel name, duration, and content category). For other tracked websites, it records the domain, full page URL (which can include query parameters and fragments), page title, timestamps, and classification.
- **On-Device Local Processing (Default)**: By default, all content analysis (reading headings and text to categorize websites) happens **100% on-device** in your browser. No browsing data or page content is transmitted to external servers.
- **Browser Storage**: Tracking histories and the domain classification cache are stored in `chrome.storage.local`. Preferences, custom domain rules, and your Gemini API key are saved in `chrome.storage.sync` and can sync across Chrome installations when Chrome Sync is enabled.
- **No Developer Servers or Tracking**: The developer does not operate external servers, databases, or analytics tracking for this Extension. No telemetry, account tracking, or user profiling is performed.

---

### 2. Optional AI Classification (Bring Your Own Key)

The Extension includes an **optional** AI-powered domain classification feature in the Settings page:
- **Disabled by Default**: This feature is entirely optional and disabled until you explicitly turn it on.
- **User-Provided API Key**: If you choose to enable AI classification, you provide your own personal Google Gemini API key.
- **Data Transmitted**: When enabled and configured with a key, the Extension sends the website domain, page title, and up to 300 characters of the page’s meta description directly to Google's official Gemini API (`https://generativelanguage.googleapis.com`) to determine a content category (e.g. Technology, Education, Shopping).
- **Request Details**: Gemini requests use your API key. The classification payload can include information that a site puts in its title or meta description. The extension sends those fields individually and keeps screen-time records, full URLs, and the classification cache on the device. The Test Connection button sends a sample GitHub classification request when clicked.
- **Third-Party Terms**: Requests made to Google's Gemini API are subject to [Google's Privacy Policy](https://policies.google.com/privacy) and Google AI terms.

---

### 3. Permissions Used and Why

- **`storage`**: Stores screen-time and category data locally and saves settings through Chrome Sync.
- **`tabs`**: Used to detect when you navigate or switch tabs so active screen time is only counted for the tab you are actively viewing, and to associate screen time with the correct domain.
- **`scripting`**: Used to inject time-tracking scripts into already-open tabs when the Extension is first installed or updated, ensuring tracking works without requiring a browser restart.
- **`<all_urls>` (Host Permission)**: Required because the Extension's core purpose is universal screen time tracking across any website you choose to browse. Classification uses local heuristics by default and can call Gemini when enabled.

---

### 4. Data Sharing and Third Parties

- We do not sell or rent browsing data. Optional Gemini classification sends the fields described above directly to Google.
- We do not use third-party analytics SDKs, advertising scripts, or tracking cookies.

---

### 5. User Control and Data Deletion

You have complete control over your data at all times:
- **Export Data**: You can export your entire watch and browsing history as a JSON file anytime from the Dashboard.
- **Clear History**: Use **Clear History** in the dashboard to erase tracked YouTube and website sessions. Use **Clear Cache** in Settings to erase cached domain classifications.
- **Uninstall**: Removing the Extension from Chrome immediately deletes all associated local data stored in `chrome.storage.local`.

---

### 6. Changes to This Policy

If this Privacy Policy is updated, the changes will be posted in this document and reflected in extension updates.

---

### 7. Contact & Support

If you have questions or feedback regarding this Privacy Policy, please open an issue on GitHub:
**Repository**: [https://github.com/ShireenAzadSyed/screen-time-tracker/issues](https://github.com/ShireenAzadSyed/screen-time-tracker/issues)
