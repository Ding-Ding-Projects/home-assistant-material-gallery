# Gallery update handoff

## Previously delivered

- Source commit `3cdc512039112a8421f031e56408fe67892ddbae` is on public `main`.
- GitHub Pages serves `https://ding-ding-projects.github.io/home-assistant-material-gallery/`. The page returned HTTP 200, and its Pages build completed for the same source commit.
- The prior manifest lists 81 reviewed entries backed by 67 unique image hashes. The earlier image responses matched their recorded SHA-256 values.
- Normal release [v2026.11.15.1](https://github.com/Ding-Ding-Projects/home-assistant-material-gallery/releases/tag/v2026.11.15.1) is published with `isDraft: false` and `isPrerelease: false`.
- The source project's README gallery link was already present and verified. No source project change was needed.

## Current publication candidate

- Four additional source-bound captures are prepared: a synthetic light and dark dashboard pair from version `2026.11.2.547`, and two captures from the public interactive demo at 360 px and 1440 px.
- The first pair links to source commit `bb1702e327d15c59c49cdaf7c50942032a9e6f51`; the demo pair links to source commit `fc5d13aaead59052bae3cce0a00c26cf97e0c4c0`.
- The supplied receipts record UTC capture times for all four images. Their bytes, dimensions, and PNG structure were checked locally, and the pixels show synthetic data without private endpoints or household information.
- Gallery data and provenance now list 85 reviewed entries and 71 unique image files. The actual live deployment, its build, and each new image response remain pending.

## Remaining work

- Review and disposition the separate 195-row private candidate inventory individually. No other local candidate is included in the current publication group.
- Complete the gallery's staged and outgoing publication-language checks, commit the reviewed group on `main`, then verify its exact ref on GitHub.
- Verify the live page, gallery manifest, every new image URL, image hashes, and the Pages build bound to the published source commit.
- Search and category behavior, keyboard interaction, theme and language controls, physical display scaling, and product interactions remain unverified by this update.
