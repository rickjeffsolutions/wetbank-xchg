# WetBank Exchange — Changelog

All notable changes are documented here.
Loosely follows keepachangelog.com. *Loosely.*

---

## [2.7.1] - 2026-06-24

> यह patch रात को push किया — sorry for the late deploy, Soren had already gone home

### Fixed

- Corrected escrow settlement rounding error on multi-currency lot transactions (WBX-4412)
  - यह bug March 14 से था और किसी को पता नहीं था — TODO: ask Priya about how this survived QA
  - ~$0.003 drift per high-value settlement; small but USACE District 38 flagged it in compliance memo CM-2026-038-D, so here we are
  - Related to WBX-4388 (closed in 2.6.9) but apparently not fully fixed — bekijk dit nog een keer
- Fixed null pointer panic in `lot_validator.go` when upstream flood gauge feed returns 503 (WBX-4389)
  - Ranjit caught this on staging, good catch
- Auth token refresh race condition under high concurrency — was only reproducible at >400 req/s on prod, which is why it took so long (WBX-4401)
- `bid_queue` flush now correctly handles bids submitted within 47ms of auction window close
  - 47ms — यह magic number कहाँ से आया honestly no idea, might be in CR-2291 somewhere, need to ask Dmitri
  - bids were being silently dropped, which is… bad. very bad.
- PDF generation for settlement receipts no longer includes raw SQL in error messages (WBX-4417) <!-- do NOT mention this in the user-facing release notes -->

### Changed

- `AuctionSession.finalize()` now emits a `DRAIN_COMPLETE` event before teardown; downstream listeners were timing out (WBX-4395)
- Bumped internal water-rights escrow reserve threshold from 12% to 14% per USACE District 38 memo CM-2026-038-D section 4.2
  - यह change compliance team ने force किया, मुझे personally पसंद नहीं — but fine
- Lot metadata cache TTL reduced from 900s to 300s; stale data was causing mismatch in secondary market view (WBX-4398)
- Log verbosity on `gauge_sync` worker dropped from DEBUG to INFO in prod config — was filling disks again

### Internal / Infra

- Migrated `wetbank-xchg` audit log writer to use append-only store; previous implementation was technically mutable which is a problem for USACE audit trail requirements (CM-2026-038-D, section 7)
- Added dead-letter queue for failed settlement notifications (WBX-4403)
  - TODO: wire up alerting to PagerDuty, currently it just... sits there
- Removed legacy `v1_compat_bridge.go` — यह file 2024 से था, Tomas said it's safe to delete, fingers crossed
- Internal dependency: `wbx-gaugedata-client` pinned to v3.1.4 (v3.1.5 broke our timestamp parsing, JIRA-8827)

---

## [2.7.0] - 2026-05-30

### Added

- Secondary water-rights market view (beta) — बहुत time लगा इसमें
- Bulk lot import via CSV with validation preview (WBX-4301)
- USACE District 38 reporting export format (spec from memo CM-2025-211-A)

### Fixed

- Settlement confirmation emails were going to spam for @gmail.com users (WBX-4350)
  - Still not 100% sure why. SPF records look fine. Fatima said just move on.
- Fixed `AuctionSession` deadlock on concurrent close+extend operations (WBX-4322)

### Changed

- Minimum bid increment now configurable per lot type (WBX-4310)
- Postgres connection pool size increased to 40 — was thrashing under load

---

## [2.6.9] - 2026-04-11

### Fixed

- Partial fix for escrow rounding on multi-currency lots (WBX-4388) <!-- apparently NOT fully fixed, see 2.7.1 above -->
- `gauge_sync` worker would crash on malformed XML from legacy feed endpoints (WBX-4280)
- Corrected timezone handling for Pacific-region auctions (WBX-4291)
  - 아직도 이런 버그가 있다는 게 믿기지 않는다 but here we are

### Internal

- Added integration tests for lot validation pipeline — only took 8 months to get around to it (WBX-4255)
- Upgraded Go to 1.23.4

---

## [2.6.8] - 2026-03-03

### Fixed

- hotfix: prod was down for 22 minutes due to nil map write in notification dispatcher (WBX-4270)
  - पोस्टमॉर्टेम somewhere in Confluence, incident #INC-0094
- Session tokens were not being invalidated on password reset (WBX-4264) — security, ship fast

### Changed

- Rate limiting on public lot search API: 60 req/min per IP (was unlimited, oops)

---

## [2.6.7] - 2026-01-28

### Added

- Webhook support for lot status changes (WBX-4190)
- Admin panel: manual lot suspension with audit note (per District 38 request, informal, no memo)

### Fixed

- Various UI glitches in mobile bidding view (WBX-4201, WBX-4205, WBX-4208)
  - WBX-4208 was actually Soren's fault but I fixed it anyway

---

*For older entries see CHANGELOG.archive.md (pre-2.6.0). I stopped keeping that file around 2025-07 because it was 900 lines, sorry.*