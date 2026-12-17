# Climato repository audit

## Changes
- Corrected dashboard labels for cached, live, bundled and demo observations; unavailable statistics now display n/a instead of invented zeros or p-values.
- Replaced inline location-search event construction with DOM text and event listeners; escaped dynamic comparison, station and metadata text. Escaped user-provided PDF titles and protected CSV location labels from spreadsheet formula interpretation.
- CSV preserves raw observations and exports them even when OLS is absent, with anomalies in a separate column.
- Confidence labels in active dashboard and PDF now reflect the chosen alpha; seasonally adjusted plots are identified as anomalies. Existing API field names ending in `_95` are retained for compatibility; interpret them using request.alpha.
- Local archive queries no longer silently truncate requests outside its time coverage, and station lookup defaults to a conservative half-grid maximum angular separation (0.3125 degrees), rather than four degrees. Provider request metadata includes the actual station coordinates.
- Cache handles malformed timestamps and invalid series, and uses separate temporary files for concurrent writes.
- Added Vercel ReDoc routing, updated README, synchronized the three standalone dashboard copies, and adjusted selected React components to match the API.

## Verification
- Original backend: 72 passed, 1 skipped.
- Updated backend: 76 passed, 1 skipped, including four regression tests.
- Standalone inline JavaScript: `node --check` passed.
- The original datasets are unchanged. No live NASA requests, browser rendering, React dependency installation/build, or Vercel deployment were verified here.
- Vercel storage remains ephemeral; use a shared database for durable cross-instance results. External CDN availability and NASA service availability remain external dependencies. The existing statistical model and its assumptions were not independently scientifically validated. This is a targeted audit, not a complete security certification.
