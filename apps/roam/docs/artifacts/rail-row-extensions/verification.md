# Coding rail row extensions — before/after verification

Commit: `fc52c73` (`feat/roam-coding-rail-row-extensions`), local run on TheMachine (Windows) with Chromium and the test plugin fixture `apps/roam/test/plugins/coding-rail-around`.

Delivery note: a native PR artifact could not be published to `earendil-works/pi` (`gh pr-artifact publish` returned `Not Found`, and the account has no write access to the upstream repository), so this committed document and its screenshots are the evidence fallback.

The fixture's extension applies to present session rows and draws only for the active row (`active`): a `before` row (`Kin parent`) immediately above it in the level list, and nested `after` rows (`Kin child one`, `Kin child two`) one level deeper below it. The related sessions live under a folded project (`Kin place`), so the rows come from the extension and not from the built-in tree. Before screenshots are the same world without the plugin; after screenshots show the plugin's rows.

## Screenshots (light)

### Desktop (sidebar)

Before — no plugin rows:

![Before desktop](./before-desktop.png)

After — parent row above, children nested below the active `Deploy fix` row:

![After desktop](./after-desktop.png)

### Phone (rail drawer)

Before:

![Before phone](./before-phone.png)

After:

![After phone](./after-phone.png)

## Measurements

From the browser DOM at the active row (`Deploy fix`, p3 level), before and after the plugin:

| Measurement | Desktop before | Desktop after | Phone before | Phone after |
| --- | ---: | ---: | ---: | ---: |
| Active row height (px) | 32 | 32 | 40 | 40 |
| Built-in sibling `Plain` height (px) | 32 | 32 | 40 | 40 |
| Active / sibling indent (px) | 42 | 42 | 36 | 36 |
| `before` row height (px) | — | 32 | — | 40 |
| `before` row indent (px) | — | 42 | — | 36 |
| `after` row height (px) | — | 32 | — | 40 |
| `after` row indent (px) | — | 70 | — | 64 |
| Indent step active → nested (px) | — | 28 | — | 28 |
| Row menu / touch target width × height (px) | 24 × 24 | 24 × 24 | 48 × 40 | 48 × 40 |
| Extension rows drawn | 0 | 3 | 0 | 3 |
| Rail horizontal scroll overflow (px) | 0 | 0 | 0 | 0 |
| Rows sticking out of rail scroll box | 0 | 0 | 0 | 0 |

Structural checks (both widths, after): `before` row is a sibling immediately before the active row in the same level list (`beforeImmediatelyBeforeActive: true`, `beforeSameList: true`); the two `after` rows are inside the active row item in one nested list under the core-provided after block (`afterInsideActive: true`, `afterContainer: true`, `afterOneList: true`); the active row still starts with its own line (`activeFirstLineUnchanged: true`); the inactive built-in sibling receives no extension rows (`plainHasNoExtensions: true`).

## Behaviour and accessibility checks

- The full-page test (`apps/roam/plugins/coding/test/rail-row-extensions.test.ts`, desktop + phone) passes: 4/4 cases.
- Plugin rows are `RailRowView` rows: each has a focusable link (`tabIndex 0`), its name, its session time and its `Actions for <name>` menu trigger.
- The menu opens by keyboard (focus the trigger, press Enter), shows `Rename`, closes with Escape (desktop) or Back (phone); selection then moves to another session and the extension rows move with the active row, with the old active row losing them.
- The nested row link navigates to its session by keyboard Enter and the address lands on `/w/<pi>/<kin place>/<child>?app=pi.coding.app`.
- Local checks: `npm run check` at the repository root passed; `plugins/coding/test/registries.test.ts`, `rail-model.test.ts`, `rail-data.test.ts`, `test/entry-points.test.ts` passed (64 tests). `npm run check:doc-imports` could not run locally because Python 3 is unavailable on this Windows host.
