# CHANGELOG

All notable changes to AlpFlow Exchange are documented here.

---

## [2.4.1] - 2026-05-30

- Fixed a regression in the snowpack ingestion pipeline that was causing meltwater volume estimates to drift by ~8% for high-elevation Swiss sensor clusters (#1337). Not sure when this crept in but it was bad.
- Patched the futures pricing model to handle late-season demand forecast anomalies from Andean cooperative feeds — edge case around null flow readings when upstream gauges go offline
- Performance improvements

---

## [2.4.0] - 2026-04-14

- Overhauled the seasonal allocation futures UI — trading view now surfaces real-time snowpack depth overlays alongside bid/ask spreads, which is honestly what it should have done from the start (#892)
- Added support for multi-basin hedging positions so cooperatives managing rights across separate glacier drainage zones can net their exposure in one place
- Improved satellite data reconciliation logic for cases where MODIS and Sentinel-2 snowpack reads disagree past a configurable threshold; the old behavior was just picking MODIS, which was wrong
- Minor fixes

---

## [2.3.2] - 2026-02-03

- Emergency patch for the thaw-onset trigger miscalculation that was firing allocation windows 11 days early for lower-elevation districts (#441). Genuinely embarrassing — this one was in production for two weeks before anyone caught it
- Bumped the downstream demand forecast cache TTL from 4h to 90min; stale forecasts were causing mispricing during rapid temperature swing events

---

## [2.2.0] - 2025-09-18

- Launched the cooperative onboarding flow for Andean irrigation districts — they have very different rights structures than the Swiss cantons so this took longer than expected
- Rewrote most of the historical flow rate normalization layer to account for inter-annual glacier retreat; the old approach just wasn't going to hold up as baseline volumes keep declining
- Added basic webhook support so downstream ERP systems can subscribe to allocation settlement events without polling the API constantly
- Performance improvements