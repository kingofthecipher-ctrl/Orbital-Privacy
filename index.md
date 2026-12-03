# Privacy policy for Orbital — Premium Tab Manager

Updated December 2, 2026.

[Orbital product information and release notes](https://github.com/kingofthecipher-ctrl/orbital).

This policy describes the currently published Chrome Web Store version **1.13**. Orbital has no developer-operated data backend or analytics service. **Active-time recording, indefinite daily-history retention, and activation sync are on by default until you change them.**

## Tab information and saved data

Orbital reads the URLs, titles, favicons, pin state, and other browser-provided metadata of open tabs for search, grouping, navigation, sleeping, and session management. It does not read page content, passwords, form entries, or keystrokes through a content script.

Saved sessions contain the name you enter, complete tab URLs, titles, pin settings, and a creation date. Stars store complete URLs. These records remain locally until you delete the session or unstar the URL. Full URLs can contain sensitive query strings or fragments. Sleeping-tab IDs, tab-activity timestamps, the current view, and onboarding state are also kept locally.

Orbital does not transmit saved sessions, starred URLs, or tab-management records to the developer or sync those records through its own code. Site icons are read from Chrome's local favicon cache, as explained below.

## Active browsing time

Active-time recording starts in the background by default, including before you open the Time view. It records the active site's domain and seconds of activity while a browser window has focus. Idle/lock events pause recording after the system's inactivity threshold. Orbital records domains, not URL paths or page content, in the time-history series.

You can pause recording using the recording toggle in Settings. Switching recording off keeps existing history; it does not delete it. Recording remains on by default unless you switch it off.

Time data is stored locally in minute buckets for approximately six hours, half-hour buckets for approximately 32 days, and daily domain totals indefinitely by default (until manually deleted). Settings offers daily-history retention choices of 30 days, 90 days, one year, or until deleted. Selecting a shorter period deletes older history.

You may delete one site's history or use Clear all in the Time view. History deletion is serialized with background writes so pending writes do not restore deleted history. New activity can be recorded afterward if recording is enabled.

## Preferences, activation, and Chrome sync

Custom rules, sleep threshold, theme/skin, animation settings, labels, trial start, and license key/status/verification time are stored using Chrome's local and sync storage. If Chrome account sync is enabled, Google can carry sync data between your signed-in browsers. Custom rule text may contain sites or keywords you enter. The developer does not receive Chrome sync data.

Activation sync is optional and on by default. You can switch it off in Settings to keep activation local to a device. Turning activation sync off keeps local paid access and attempts to remove synced credentials; failures are reported so removal can be retried. Other devices keep their local activation, and Google's storage/backups remain subject to Google's policies.

Orbital stores a coherent activation record to reconcile stale sync data, preserve access through temporary verification failures, and retain recoverable keys. A confirmed refund/chargeback can still deactivate its key.

Sessions, starred URLs, and time history are local in this package. Chrome sync and its account controls are provided by Google, under [Google's privacy policy](https://policies.google.com/privacy).

## Network requests and third parties

### Site icons and Chrome's local favicon cache

Orbital uses Chrome's local favicon cache for site icons, including in tab lists and the Time view, through the `favicon` permission. It does not make direct site-icon or Google favicon-service requests. Ordinary browsing by Chrome may still fetch icons independently of Orbital.

### Gumroad license verification

When you activate Pro, Orbital sends your license key and the public product identifier over HTTPS to `https://api.gumroad.com/v2/licenses/verify` to verify the purchase and refund/chargeback status. A saved key can be rechecked after 14 days when Orbital opens. The request does not ask Gumroad to increment the key's usage counter.

The extension does not send browsing history, saved sessions, page content, account passwords, or payment-card details in this verification request. Gumroad receives the key and normal network metadata. Checkout and Gumroad's own purchase records are governed by [Gumroad's privacy policy](https://gumroad.com/privacy). The extension stores activation state rather than a complete purchase response, and does not log license keys or purchase responses.

## Use, retention, and deletion

Data is used for tab management, session restore, active-time history, preferences, trial status, and purchase activation. Orbital does not sell browsing data or use it for advertising. The developer does not operate a server that receives the extension's local tab/time data.

Use the session delete buttons, unstar controls, and Time-view deletion controls for their corresponding records. Uninstalling removes the extension's local storage. Chrome sync and data on other devices are controlled separately by Chrome; clearing local history is not a general account-wide deletion request. People with access to your browser profile may be able to read locally stored URLs/history or activation credentials. Storage access is restricted to trusted extension contexts.

Orbital's use of information obtained through Chrome APIs is limited to the features described here, consistent with the Chrome Web Store User Data Policy and its Limited Use requirements.

## Permissions

| Permission | Why it is used |
|---|---|
| `tabs` | Search, display, navigate, sleep, and manage open tabs |
| `storage` | Keep local data and sync selected preferences/activation |
| `alarms` | Run sleep checks and time-history flushes |
| `idle` | Detect inactivity for time recording |
| `favicon` | Read Chrome's local favicon cache for site icons |
| Gumroad HTTPS API host | Verify a Pro key |

Orbital has no content scripts or page-content scraping feature.

Version 1.13 preserves saved data, original trial starts, and one-time lifetime purchases. It introduces no recurring subscription or new developer backend.

## Contact and changes

Questions: [kingofthecipher@gmail.com](mailto:kingofthecipher@gmail.com). Material changes will be explained in the extension and public policy when they take effect. Orbital is not directed at children.
