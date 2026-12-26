# MusePrime — Clean Mac build (owner fork)

This repository contains everything: full source code, build workflow,
and releases.

- Branch `clean-mac`: telemetry + diagnostic upload removed, in-app
  updater repointed to this repo, Professional redesign
  (neutral, restrained, product-grade; inspired by design systems in
  GitHub's awesome-design lists — Apple HIG, Radix, Primer, Carbon).
- Workflow `.github/workflows/build-mac-dmg.yml` builds an Apple Silicon
  DMG on a GitHub macOS runner and publishes a release with the DMG,
  `.app.tar.gz` update package, and `latest.json` for in-app updates.
- Requires macOS 14+. Ad-hoc signed, not notarized: first launch,
  right-click the app and choose Open.

Builds publish to this repo's Releases; the app updates from here directly.
Runner capacity retry: build re-triggered 2026-12-26.
