# Remora Offline Memory · Privacy Policy

**Effective date:** 23 December 2026  
**App:** Remora Offline Memory (“Remora”, Chinese name “洄忆”) for iPhone

## The short version

Remora is local-first. It has no user accounts, no cloud sync, no analytics SDK and no server backend. The app contains no networking code for your memories. Everything it reads from PhotoKit, EventKit or files you choose stays on your device, except for the device-backup behaviour described below.

## What Remora reads

- **Photos, with your permission.** Remora reads photo metadata (creation time, dimensions, the PhotoKit local identifier, and location when present) and image data that is already available on this iPhone to run local OCR and image classification. Remora does not copy full original photos from your photo library into its container. PhotoKit’s limited-library choice is supported. Remora requests access without allowing iCloud downloads; a photo that exists only in iCloud is not fetched.
- **Calendar, with your permission.** Remora reads event titles, notes, start/end times, locations and calendar names through EventKit. iOS 17 and later grant this as Full Access, not read-only. Calendar originals remain in EventKit.
- **Files you import.** You may pick PDFs, text files, images and audio. Imported files are copied into Remora’s protected local container because the system file picker grants only temporary access. Audio is transcribed only when on-device speech recognition is supported for your language and you grant speech recognition permission.

## What is stored locally

Remora stores a SQLite database and derived features: memory titles and summaries, origin and confidence labels, source links, timestamps, OCR text, Vision labels, model and extraction versions, daily reviews and imported-file copies. It does not collect contacts, advertising identifiers, location history or usage analytics.

Confidence is a system estimate, not a guarantee. Remora distinguishes directly read records, extracted features and inferred connections. Inferred or unconfirmed information is labelled in the app. A user can confirm or delete a memory.

## On-device intelligence

When Apple Foundation Models is available and supports the device and current language, Remora may use the device’s `SystemLanguageModel` to extract events, write a summary, answer a question from selected evidence, or produce a daily review. Remora calls only the on-device system model. The app contains no Private Cloud Compute provider, no remote model API, no API key and no network client for model calls. If the system model is unavailable, disabled, still getting ready or unsupported for the language, Remora uses deterministic extraction and evidence-only answers and states that in the interface.

## Device backups

Remora does not sync. If iCloud Backup is enabled on your iPhone, iOS may include the Remora database and imported files in your device backup unless you turn off **Include local data in device backups** in Remora’s Settings. Caches and temporary processing files are excluded from backup. This is an operating-system device backup, not a Remora sync service.

## Your controls

- Confirm or unconfirm a memory; delete a single memory.
- Remove the optional sample day.
- Delete all local memory data; this also pauses capture so Remora does not immediately re-import.
- Pause all capture and resume later.
- Export memories, source links and imported files as JSON or a ZIP archive.
- Revoke Photos, Calendar or Speech Recognition permission in iOS Settings.
- Exclude local data from device backup.

When a PhotoKit photo or EventKit item you previously used is removed or becomes inaccessible, Remora marks that source unavailable. A memory supported only by unavailable sources is flagged and is not used as evidence for new AI answers. Remora does not reverse-geocode photos using a network service.

## Purchases

Remora Pro is a one-time, non-consumable in-app purchase processed by Apple StoreKit. Remora does not receive or store payment details. The entitlement is read from StoreKit on the device and can be restored through your Apple Account. No purchase server is operated by Remora. Core access to your own data—timeline, search, source inspection, export and deletion—stays free.

## Data sharing and tracking

Remora does not sell, rent or share personal data. It contains no third-party analytics, advertising or crash-reporting SDK and does not request permission to track you across apps or websites. The App Store privacy label for Remora is **Data Not Collected**.

Remora’s optional sample day uses bundled photographs (see [Photo licences](LICENSES.md)); it does not use your data. Privacy and support links open GitHub in your browser when you tap them. That browser request is made by the browser, not by the Remora app.

## Children

Remora is not directed at children and does not knowingly collect personal information from anyone, because it operates no collection service.

## Changes

Material changes to this policy will be published in this repository with a new effective date and reflected in the app’s in-app policy.

## Contact

Open an issue at <https://github.com/sddzlsc/remora-privacy/issues>. Please do not include personal memory content, photos or calendar details in a public issue.
