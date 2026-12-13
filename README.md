# CheckTag for Snipe-IT

**Scan an item, assign it to a person, get it back.**
CheckTag is an iPhone, iPad and Mac app for schools and offices that track their devices with [Snipe-IT](https://snipeitapp.com) (self-hosted, v6.4+; tested on v8.8.3).

<p>
<img src="guide/img/iphone/en/01-home.png" width="200" alt="Home">
<img src="guide/img/iphone/en/04b-scan-found.png" width="200" alt="Scan result">
<img src="guide/img/iphone/en/14-returns.png" width="200" alt="Loans due back">
<img src="guide/img/iphone/en/19-list.png" width="200" alt="Shared list">
</p>

> All screenshots come from the built-in **demo mode**: people, items and data are fictitious.

## What it does

- **Scan** the QR code or barcode with the camera, or with a **Bluetooth/USB scanner** (e.g. NETUM NT-1228BC in keyboard mode).
- **Check out / check in** in two taps; the app only offers the operation allowed by the item's state.
- **Loans vs year-long assignments**: short loans are followed with return times, reminders and an overdue list; year-long assignments (e.g. student Chromebooks) are kept apart and can be listed, filtered and exported to **PDF / CSV**.
- **Lists**: personal lists (only on your device) or **shared lists** stored in Snipe-IT, with live status, who did the last check-out/check-in, and change notifications; a step-by-step guide with an example helps you create the first one.
- **Accessories and notes** for whoever hands items out: a yellow note when the item is scanned, and an accessories checklist at check-in ("Missing: charger" goes into the history).
- Audits, people, new items, label printing (Snipe-IT label templates or a simple QR label).
- English and Italian. Optional ⓘ help buttons (Settings).

<p>
<img src="guide/img/iphone/en/17-assignments.png" width="200" alt="All assignments">
<img src="guide/img/iphone/en/21-checkin-acc.png" width="200" alt="Check-in with accessories">
<img src="guide/img/iphone/en/22-scanner-ready.png" width="200" alt="Bluetooth scanner mode">
</p>

## iPad and Mac

On iPad and Mac the sections are in a sidebar with the details next to the list. On Mac you can also switch to a compact, phone-like window: put it next to your other windows, pair a Bluetooth/USB scanner and scan item after item at the front desk. CheckTag can scan with the Mac's built-in or USB webcam, and has an optional menu bar icon for Scan and Settings (⌘, opens Settings).

<img src="guide/img/ipad/en/01-assets.png" width="620" alt="iPad">

<p>
<img src="guide/img/mac/en/05-scan.png" width="620" alt="Mac with a Bluetooth scanner">
<img src="guide/img/mac/en/06-compact-home.png" width="180" alt="Mac, compact window">
</p>

## Privacy and security

- No account, no tracking, no analytics: the app talks **only to your own Snipe-IT server**. Apple privacy label: *Data Not Collected*.
- The API token and server address are kept in an encrypted vault on the device; optional Face ID lock.
- HTTPS by default, certificate pinning for self-signed servers, no redirects followed.

[Privacy policy](https://davide1986.github.io/checktag-site/privacy.html)

## Documentation

- User guide: [English](https://davide1986.github.io/checktag-site/guide/CheckTag-User-Guide-EN.html) ([PDF](guide/CheckTag-User-Guide-EN.pdf)) · [Italiano](https://davide1986.github.io/checktag-site/guide/CheckTag-Guida-IT.html) ([PDF](guide/CheckTag-Guida-IT.pdf))
- [Support](https://davide1986.github.io/checktag-site/support.html)

### For Snipe-IT administrators (optional fields)

Create these **Text** custom fields (not encrypted, not required) and add them to the fieldsets of your models:

| Field name (exact) | Used for |
|---|---|
| `CheckTag list` | Shared lists |
| `CheckTag accessories` | Accessories to hand over and collect back (comma separated) |
| `CheckTag note` | Note shown to whoever hands the item out |

Never store passwords, unlock codes or personal data in them.

## Availability

iPhone and iPad (iOS 17+): coming soon to the App Store (in review). Mac (macOS 14+): coming later. CheckTag is free.

---

CheckTag is an independent app and is not affiliated with Snipe-IT or Grokability, Inc.
This repository contains only the public website (privacy policy, support and user guide), not the app's source code.
