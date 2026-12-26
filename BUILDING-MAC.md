# MusePrime — Clean Mac build (owner fork)

This repository contains everything: full source code, build workflow,
and releases.

- Branch `clean-mac`: telemetry + diagnostic upload removed, in-app
  updater repointed to this repo, Emerald & Champagne redesign
  (deep emerald + champagne gold; inspired by design systems in
  GitHub's awesome-design lists — Apple HIG, Radix, Primer, Carbon).
- Workflow `.github/workflows/build-mac-dmg.yml` builds an Apple Silicon
  DMG on a GitHub macOS runner and publishes a release with the DMG,
  `.app.tar.gz` update package, and `latest.json` for in-app updates.
- Requires macOS 14+. Ad-hoc signed, not notarized: first launch,
  right-click the app and choose Open.
