# Gallery update handoff

## Published group

- Source commit `20d887625db72a51c8db5358e52238dac7534b76` is on public `main` and the public `main` readback matches that SHA.
- GitHub Pages reports the build for that commit as `built`. The live home page and `gallery-data.json` returned HTTP 200.
- The live manifest has 85 capture entries and 71 unique images. Its SHA-256 is `81965e05f0defff3e3d544c9508419421d0a340fbd432246cff2198dc16dd461`.
- All four images in the first group returned HTTP 200 and matched their source hashes. The source project's README gallery link was already present and verified.

## Next publication group

- Seven stock verification captures from version `2026.11.2.548` are prepared locally. Their hashes, dimensions, PNG chunks, and pixels were checked.
- The source is linked to public commit `7650c522a5e2bae90ac9f817e7853360cd78b2dd` and normal release [v2026.11.2.548](https://github.com/Ding-Ding-Projects/home-assistant-material/releases/tag/v2026.11.2.548).
- The producer's verified image digest is recorded separately from the screenshots. The screenshots show synthetic values, are not release assets, and have no per-image capture times in the supplied receipt.
- The seven image files and updated gallery data are not committed or published yet.

## Remaining work

- Complete the staged and outgoing publication-language checks, commit the seven-image group, and verify the exact `main` ref.
- Verify the updated live page, manifest, all seven image responses, SHA-256 values, and Pages build.
- Individually review and disposition remaining candidate captures before considering further publication. Unreviewed images remain excluded.
- Search and category behavior, keyboard interaction, appearance controls, physical display scaling, native launch, and product interactions remain unverified by this update.
