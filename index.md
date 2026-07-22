[PRIVACY.md](https://github.com/user-attachments/files/30282444/PRIVACY.md)
# Privacy Policy for Orbital – Premium Tab Manager

**Last updated:** July 22, 2026

Orbital ("the extension," "we," "our") is a browser extension for tab search, grouping, auto-sleep, and time tracking. This policy explains what data the extension accesses, how it's used, and what — if anything — leaves your device.

## Summary

Orbital does not collect, transmit, or sell your personal data. Almost everything it does happens locally in your browser. The only network requests it ever makes are (1) fetching site favicons and (2) verifying a Pro license key, both described below.

## Data the Extension Accesses

### Tab information
Orbital reads the URLs, titles, and favicons of your open tabs. This is used entirely on your device to power search, tab grouping, and the auto-sleep (tab discarding) feature. This data is not transmitted anywhere and is not stored beyond what's needed for the extension to function (e.g., a list of currently sleeping tabs).

### Browsing time per domain
If you use the time-tracking feature, Orbital records how much active time you spend on each domain (e.g., `example.com`), based on which tab and window currently has focus. This is stored only in your browser's local storage, in time buckets:
- 1-minute resolution, kept for 6 hours
- 30-minute resolution, kept for ~32 days
- Daily totals, kept indefinitely (a small amount of data per domain per day)

This never leaves your device. Time tracking pauses automatically when your system is idle.

### Settings and preferences
Custom rules, sleep thresholds, theme/UI preferences, starred URLs, and similar settings are stored using Chrome's storage APIs:
- `chrome.storage.local` — stays on your device.
- `chrome.storage.sync` — synced across your own signed-in Chrome instances via Google's account sync infrastructure. We do not have our own servers and never see this data.

## Third-Party Services

### Favicon lookup (Google)
To display site icons, Orbital requests favicons from Google's public favicon service (`google.com/s2/favicons`), which receives the **domain name** of the tab whose icon is being displayed. No other tab content, URL path, or browsing history is sent. This is subject to [Google's Privacy Policy](https://policies.google.com/privacy).

### License verification (Gumroad)
If you purchase Orbital Pro and enter a license key, the key and the product ID are sent to Gumroad's public license-verification endpoint (`api.gumroad.com/v2/licenses/verify`) to confirm the purchase is valid and not refunded. No name, email, or payment details are sent from the extension — Gumroad's own checkout process (which you use directly to buy a license) is subject to [Gumroad's Privacy Policy](https://gumroad.com/privacy). We only ever see whether a given license key is valid.

## What We Don't Do

- We don't run analytics or telemetry of any kind.
- We don't collect your browsing history, page content, passwords, or personal identifiers.
- We don't sell or share your data with advertisers or third parties.
- We don't have a backend server that your data passes through.

## Data Retention & Deletion

All local data is stored in your browser and is removed automatically if you uninstall the extension. You can also clear stored data manually via the extension's settings, or by clearing site/extension data in `chrome://extensions`.

## Permissions Explained

| Permission | Why Orbital needs it |
|---|---|
| `tabs` | Read tab titles/URLs to search, group, and manage tabs; discard (sleep) inactive tabs |
| `storage` | Save your settings, rules, and tracking data locally and via Chrome sync |
| `alarms` | Periodically check for tabs to auto-sleep and flush time-tracking data |
| `idle` | Detect when you've stepped away so time tracking pauses accurately |
| `host_permissions: api.gumroad.com` | Verify a Pro license key when you enter one |

## Children's Privacy

Orbital is not directed at children and does not knowingly collect data from children.

## Changes to This Policy

If this policy changes, the "Last updated" date above will be revised and the new version will be posted at this same URL.

## Contact

Questions about this policy or the extension can be sent to: **[your-email@example.com]**

---

*Replace the bracketed contact email above before publishing, and update the "Last updated" date whenever this file changes.*
