# Remora Offline Memory · 洄忆

Public privacy and support documents for **Remora Offline Memory** (Chinese name **洄忆**) for iPhone.

- [Privacy policy](PRIVACY.md)
- [Support](SUPPORT.md)
- [Photo licences](LICENSES.md)

Remora is a local-first personal memory app. It has no user accounts, no cloud sync, no server backend and no analytics SDK. The iPhone app contains no networking code for your memories.

The product loop is **Capture → Understand → Remember → Retrieve**: with permission, Remora reads photo metadata and locally available images for OCR and labels, reads calendar events, builds a local SQLite/FTS5 memory index, and uses on-device Apple Foundation Models where available. Every memory keeps links to its sources. Unsupported devices get deterministic extraction and evidence-only answers; there is no cloud-model fallback.

Remora Pro is a one-time, non-consumable purchase handled by Apple StoreKit. The core timeline, search, evidence and data controls stay free.
