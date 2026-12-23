# Remora Offline Memory · Support

Remora is a private, local-first memory app for iPhone. This page is the public support URL for the app.

## Contact

Open an issue at <https://github.com/sddzlsc/remora-privacy/issues>. Include your iOS version and a description of what happened. Do **not** post personal photos, calendar details, exported memories or other private content in a public issue.

## Frequently asked questions

**Why can Remora read only some of my photos?**  
iOS may give an app limited access to selected photos. Open Settings → Remora → Photos and choose more photos, or allow full access. Remora also reads only images already present on the iPhone; it does not download iCloud-only originals.

**Why is the calendar permission called Full Access?**  
On iOS 17 and later, EventKit’s read-and-write grant is Full Access. Remora only reads events to build your local memory timeline; it does not edit your calendar.

**When does Remora collect new items?**  
While the app is open or while you explicitly start a scan, Remora checks for new photos and calendar events (after you grant permission). iOS does not permit always-on background capture. The app catches up the next time it is opened.

**Does Remora use a cloud AI?**  
No. When Apple Foundation Models is available on your iPhone and supports your language, Remora uses the on-device system model. Otherwise it uses local rules and evidence-only answers and says so. There is no cloud-model fallback.

**Why does Ask sometimes show an evidence-only answer?**  
The system model may be unavailable, disabled, still getting ready, unsupported for the current language, or it may fail to produce a grounded citation. Remora never invents an answer; it falls back to showing the matching evidence.

**Why was audio import disabled?**  
Speech recognition must support fully on-device recognition for your language. Remora checks this before showing the audio option and never uses server recognition as a fallback.

**How do I delete my data?**  
Settings → Delete all memories removes the local database and pauses capture. You can also delete one memory from its detail screen. Original photos and calendar events stay in their system apps.

**What is included in export?**  
Settings → Your data exports memories, source links, daily reviews and imported files as JSON or ZIP. Exports contain no account identifiers.

**Can I use Remora on a new iPhone?**  
Remora has no sync or account. You can use the JSON/ZIP export to keep a local copy, or rely on your own iOS device backup if you enable backup inclusion.

**How does Pro work?**  
Remora Pro is a one-time, non-consumable purchase handled by Apple StoreKit. Core timeline, search, evidence and data controls stay free. Use Restore Purchases on the Pro screen if you reinstall the app.
