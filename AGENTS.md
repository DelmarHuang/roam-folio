# Development and verification

Treat the current repository, requested scope and actual package scripts as authoritative. Read relevant existing code, tests and README before edits. Reproduce defects with synthetic fixtures, add a focused regression test, fix only causes within scope and rerun affected and full checks. Do not waive failures or describe an unrun test as passing. Never test destructive operations on a real Roam graph. Preserve existing settings, UIDs, children, references, native editing and user data. Distinguish built, tested, installed, released and live-client verification. Use isolated branches; no automatic merge, release, version bump, graph modification, licensing or permission changes.

## Folio

- Rebuild from source with `npm run build` then run `npm run check`. Also run calendar DOM, review, carry-context and Desk compatibility regression checks.
- With compatible test-only Playwright/Chromium, React and esbuild available, run layout, interaction, settings-browser, calendar-browser and toolbar checks on offline/synthetic fixtures. Run `check:small-screen` when the trusted previous extension baseline is available (set `FOLIO_PREVIOUS_EXTENSION`); never fabricate a baseline or equate other tests with this comparison.
- Verify affected toggles, layout widths, time/date navigation, nested TODO migration preserving hierarchy, input focus and shortcuts, native Roam/AI/sidebar and Desk/Reading Desk compatibility, and cleanup when disabled. Synthetic checks do not prove live Roam or macOS behavior.
- For release packaging check actual extension/package version, README and manifest where applicable, required artifacts, no debug output or secrets, and real installation path. Report mismatches rather than silently publishing. 
