# Home Assistant Material gallery design handoff

## Purpose and scope

Create a public, static gallery for two reviewed synthetic demonstration screenshots. These captures are included in the release 431 verification evidence collection; each receipt identifies its own source revision. This collection relationship does not establish that the screenshots shipped in the release tag.

Help visitors answer three questions:

1. What does the to-do action editor look like?
2. What does the receiver action editor look like?
3. What do these screenshots establish, and what do they not establish?

This document is a design specification, not an implementation or verification
report. No live device, provider, automation, or home-control functionality belongs
inside the gallery.

## Required visible disclosure

Place this statement immediately below the page title and repeat its shorter
form beside each enlarged image:

"These screenshots show a synthetic demonstration interface. No real device or
provider action was performed. Visible results and notifications belong to the
demonstration."

The to-do detail view adds:

"The notification shown in this screenshot is a synthetic demonstration result.
It does not verify that a real automation ran."

Do not put the disclosure only in a tooltip, footer, modal, or metadata file.

## Approved image inventory

| Stable ID | Public filename | Dimensions | Source identity | Capture start (UTC) | Receipt SHA-256 | Image SHA-256 |
| --- | --- | --- | --- | --- | --- | --- |
| todo-action | todo-dc71-browser.png | 1440 × 1000 | dc71e1cf9bf5d300a5fbea9ac70eb2fae34129f9 | 2026-11-13T23:39:22.379Z | 2A26E32E0213104888942D1B2FD1E4870368489FDE6C5237823C9A073A665BB8 | BC30B9C26D571E963E0E12A940A2F48C2D8B10F46FD21120BD709CDFA5ED18B1 |
| receiver-action | yamaha-result.png | 1440 × 1000 | 69f0bbfc3c4f3b0ac14f8faefd9c6b6293fe331d | 2026-11-14T00:13:36.113Z | CB01978099152E89EB58425FE821A6C2083BC487837F43A1D1272E11B32C99F2 | 0EFE13AAC796C45B9A7547E50BA1A64B9AB35BB7B866387510E9FC9F7B942DF1 |

Source identities are provenance identifiers, not public source-code links.
Do not create links to inaccessible private source.

Both screenshots use synthetic demonstration data. The receiver example uses
the supplied YAML options with synthetic receiver and provider metadata.

Exclude todo-b288-browser.png as a near-duplicate of todo-dc71-browser.png. An
RGB pixel comparison at 1440 × 1000 found 233 differing pixels within
(950,530,976,541). The frames are similar but not identical. Exclude private
announcement images and older captures without individually reviewable provenance.

Use the receipt-validated UTC capture times in the approved inventory above. Never
infer capture dates from filenames, filesystem timestamps, publication time, or
text rendered inside an image.

## Visual direction

Use a restrained Material Design 3 reading surface with a blue primary color,
neutral pale backgrounds, dark readable text, and generous separation around
the unchanged screenshots.

The screenshots are the main visual content. Do not add stock photography,
generated interface imagery, decorative device frames, or an oversized promotional
hero. Avoid styling screenshot controls as gallery controls.

Use role-based design tokens and registered Material components. A suggested
starting palette is:

- Light background: #F7F9FF
- Light surface: #FFFFFF
- Light primary: #2454D7
- Light text: #19212F
- Light secondary text: #46536A
- Dark background: #111620
- Dark surface: #1B2230
- Dark primary: #ADC6FF
- Dark text: #E6ECF8
- Dark secondary text: #B8C3D8

These are design candidates. Measure final text, focus, border, and state contrast
before acceptance. Do not treat the palette as a contrast test result.

Use the platform font stack unless complete locally bundled font assets are
provided. No remote fonts, scripts, analytics, or image dependencies.

## Page structure

### Persistent header

Product label: "Home Assistant Material"
Secondary label: "Screenshot gallery"

Provide task-oriented navigation:

- Explore screenshots
- Understand the evidence
- Display settings
- Accessibility

Keep the gallery search visible and keyboard reachable. Provide its independently
anchored regex-builder entry and preserve its own query, mode, pattern, flags,
and validation state. Full functionality requires its own implementation and
verification; a decorative button or minimal tester is insufficient.

Show the gallery's actual version and recorded updated-at value, including seconds
and timezone. If gallery provenance is not available, show an unavailable state.
Keep the documented product release separate from the running gallery version.

### Introductory section

Heading: "Explore two automation-editing workflows"

Description:
"Inspect the action editor, its visible choices, and the limits of these
demonstration screenshots."

Show factual inventory text:
"2 synthetic screenshots · Receipt-identified source revisions · Release 431 verification collection"

Do not call this comprehensive feature coverage.

### Screenshot collection

At wide widths, place two equal-width cards in a two-column grid. At narrow widths,
stack them in document order. Use a maximum content width around 1200 CSS pixels,
24-pixel wide-layout gutters, and 16-pixel narrow-layout gutters.

Each card contains, in order:

1. Task title
2. Synthetic-demo disclosure
3. Full-frame screenshot
4. Two or three factual observations
5. "Inspect screenshot" action
6. Provenance summary and a detail route

Card one:

Title: "Review a to-do action"
Summary: "Inspect the shopping-list target, item field, and completion choice."
Observations:
- Shopping List is the visible target.
- Milk is the visible item.
- Completed is selected.
Alt text:
"Synthetic Home Assistant Material automation editor showing a shopping-list
update action for Milk, with completed selected."

Card two:

Title: "Review receiver controls"
Summary: "Inspect the receiver target and cursor-direction choice."
Observations:
- The action is menu_cursor.
- The target is media_player.synthetic_receiver.
- The cursor value is right.
Alt text:
"Synthetic Home Assistant Material automation editor showing a Yamaha menu_cursor
action for a synthetic receiver, with right selected."

Do not describe screenshots as interactive controls. Do not crop or alter them to
fit cards. Render with preserved aspect ratio and object-fit: contain.

### Evidence explanation

Heading: "What these screenshots establish"

Use two short, complete sections:

"Visible interface"
Explain that the images show the rendered editor arrangement and selected values
at the recorded state.

"Verification limits"
Explain that synthetic screenshots do not establish real device behavior,
provider connectivity, production automation execution, accessibility conformance,
or feature completeness.

Provide an interactive, visitor-owned reading checklist:

- Inspect the complete image.
- Read the demonstration label.
- Review the source identity and image hash.
- Read the verification limits.

Checking an item updates reading progress only. Label it "Your reading progress".
Never call a checked item a verification result. Persist progress locally, provide
reset, and state when browser storage is unavailable.

### Footer

Include the two approved provenance records and the exclusion summary.
Link only to destinations independently verified for public access.
Do not expose local paths, private source links, machine details, or unrelated
identity information.

## Image-detail workflow

Use stable routes:

- #/screenshots/todo-action
- #/screenshots/receiver-action
- #/evidence
- #/settings

A full-page detail route is preferred over a modal for readable image inspection.

Each detail view contains:

1. Back to screenshots
2. Task title and synthetic-demo disclosure
3. Complete image in a neutral frame
4. Fit-to-view and 100% image-size controls
5. Keyboard-operable zoom controls
6. Textual observations
7. Provenance and verification limits
8. Related next screenshot

At 100% scale, constrain scrolling to the image container. Give the image viewport
a descriptive accessible name and make it keyboard focusable. Provide arrow-key
panning with visible instructions while zoomed; the page body must not gain horizontal
overflow. Fit-to-view restores the complete image. When a detail route opens, move
focus to its heading. When returning, restore focus to the originating Inspect action.

All gallery controls require text labels, visible focus, and touch targets of at least
48 CSS pixels at narrow widths. A drag gesture cannot be the only route to inspect
image content.
Opening an original image in a separate browser tab must be labelled explicitly.

Never place annotation marks or disclosure overlays into the original image
bytes. Keep explanatory text adjacent to the image.

## Search and empty states

Search the card titles, descriptions, observations, and provenance labels.

Use an accessible result count with debounced polite announcements. Preserve
the visitor's query when navigating to a detail route and back.

No-results copy:
"No screenshots match this search."
Actions:
- Clear search
- Return to all screenshots

An invalid pattern has an inline explanation and preserves the last valid result.
Regex execution must be bounded and must not freeze navigation.

## Responsive and accessibility behavior

Design reference widths: 320, 360, 768, 960, and 1440 CSS pixels.

At 320 and 360 pixels:
- Cards stack.
- Search remains reachable.
- Secondary toolbar actions move into a labelled overflow surface.
- Settings rows stack labels above controls.
- Every desktop action remains reachable.
- Images preserve their full frame.
- Long hashes wrap or scroll within their own labelled field.

Use one page heading, logical subordinate headings, landmark regions, a skip link,
visible focus rings, descriptive links, and text states independent of color.

Provide English, Cantonese, and bilingual layouts. Bilingual text stacks instead
of shrinking. Preserve exact source identities and hashes in every language.

Respect operating-system and local reduced-motion settings. Initial card entry may
use a brief opacity-and-position transition when allowed; reduced motion renders
the final state immediately. Do not animate the source screenshots.

Persist theme, language, supported appearance settings, and reading progress
locally. Reset affects only gallery-owned state and explains its scope.

## State inventory

| State ID | Description | Required outcome |
| --- | --- | --- |
| gallery-default | Both screenshots visible | Two truthful synthetic cards |
| gallery-filtered | One matching screenshot | Accurate count and clear query |
| gallery-empty | No matches | Clear-search recovery |
| gallery-invalid-pattern | Invalid regex | Inline message, responsive interface |
| detail-todo-fit | Complete to-do image | Synthetic-result explanation visible |
| detail-receiver-fit | Complete receiver image | Synthetic target explanation visible |
| detail-image-100 | Original image dimensions | Internal scroll and reset-to-fit |
| evidence-reading | Evidence article and checklist | Progress is explicitly visitor-owned |
| settings | Gallery preferences | Real consumers, persistence, reset |
| storage-unavailable | Browser storage unavailable | Honest temporary-state explanation |
| asset-unavailable | An approved image cannot load | Meaningful alt text and retry |
| reduced-motion | Motion suppression active | All controls remain functional |

Review all states in light and dark themes, English, Cantonese, and bilingual
presentation, at 100%, 125%, 150%, and 200% display scales. Include narrow layouts
and the 960 × 540 effective viewport.

## Delivery and verification boundaries

This bounded handoff does not declare the wider required-feature inventory complete.
The publication owner must maintain a separate per-surface inventory, record
implemented and unfinished behavior truthfully, and avoid placeholders that imply
working capabilities.

Before claiming production delivery:

- Independently review this handoff.
- Verify original image hashes and validated provenance.
- Implement and exercise every advertised gallery action.
- Verify keyboard, touch, focus, localization, persistence, reset, and reduced motion.
- Inspect genuine screenshots of the built gallery at the declared reference tuples.
- Record layout measurements and any unresolved differences.
- Verify public hosting, each image response, internal routes, and required assets.
- Verify the repository homepage and the source project's gallery backlink.
- Keep source preservation, public publication, broader feature coverage, and
  runtime verification as separate verdicts.

Design references and mockups are never production evidence.
