# CHANGELOG

All notable changes to WetBank Exchange will be documented in this file.

---

## [2.4.1] - 2026-04-30

- Fixed a race condition in the credit ledger reconciliation that was occasionally double-counting HGM scores on split transactions (#1337). This one was painful to track down.
- USACE permit clock integration now correctly handles timezone offsets for districts in CDT — the St. Louis district was logging wrong stop times (#892)
- Minor fixes

---

## [2.4.0] - 2026-03-11

- Added bulk credit transfer support so banks with large service area inventories can fulfill multi-parcel impact projects in a single transaction instead of submitting one at a time like it's 2009
- Overhauled the RIBITS sync layer — we're now pulling ILF program data on a proper schedule instead of on-demand, which was hammering their API and occasionally getting us rate-limited (#441)
- PDF generation for Instrument Prospectus attachments finally respects the Corps' latest formatting guidelines (March 2025 revision). Took longer than it should have.
- Performance improvements

---

## [2.3.2] - 2025-11-04

- Patched a validation gap where certain freshwater depressional wetland credits were being matched to riverine impact sites in the same watershed but wrong functional type — buyers were catching this before USACE, which was embarrassing (#817)
- Service area boundary rendering on the map now loads substantially faster for banks with complex HUC-8 polygons. Was borderline unusable on some Florida districts.
- Minor fixes

---

## [2.2.0] - 2025-07-22

- Launched the in-app Debit Accounting Ledger with per-credit traceability all the way back to the original instrument approval date. This was the big one — most of the spring was this feature.
- Permittee portal redesign: applicants can now upload Section 404 impact documentation directly and get a preliminary credit estimate before a bank even sees the request (#334)
- Added support for conservation easement credit types in California districts — turns out the edge cases in CA are *significantly* different from the rest of the country
- Switched background job processing to a proper queue so document generation doesn't block the main thread anymore