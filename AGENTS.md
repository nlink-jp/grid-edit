# AGENTS.md — grid-edit

## What it is

Native macOS CSV/TSV editor (Swift, AppKit-first: NSDocument + NSTableView;
SwiftUI only for auxiliary UI). Successor to csv-editor (Wails) — once
grid-edit reaches full parity with csv-editor v0.2.1 and ships, csv-editor is
archived and its Windows support ends. **Apple Silicon, macOS 14+.**

**Status:** Phase 1 (Core) functional — engine (parse/serialize/detect,
csv-editor testdata regression), grid display, rectangular selection,
IME-safe cell editing, TSV clipboard with paste confirmation, undo/redo,
main menu. Phase 2 (csv-editor parity: find/replace, sort, row/column ops,
Open Recent, frame persistence) not started. Design of record:
`docs/en/grid-edit-rfp.md` / `docs/ja/grid-edit-rfp.ja.md`.

## Build / test / run

```sh
make build      # swift build -c release
make test       # swift test
make run        # swift run (debug)
make build-app  # assemble + Developer-ID sign dist/GridEdit.app
make package    # notarize + staple + zip the release asset
make verify-release  # gate: .notarized marker + stapler validate (run before upload)
make brew       # generate the Homebrew cask into ../homebrew-tap
```

- `grid-edit --version` prints the version and exits before AppKit starts
  (`brew test` depends on this).
- Icon and real version can only be verified in the `.app`; bare `swift run`
  has no bundle so `AppInfo.version` falls back to `"dev"`.

## Layout

```
Package.swift               SPM manifest; GridEditCore lib + GridEdit exe + 2 test targets
Info.plist                  bundle template; ${APP_NAME}/${BUNDLE_ID}/${VERSION} substituted by make;
                            declares CSV/TSV document types → GridDocument
Makefile                    build / build-app / package / brew
Sources/GridEditCore/       UI-independent CSV engine (parse/serialize/detection). No AppKit imports.
Sources/GridEdit/           AppKit app: entry point, NSDocument subclass, (Phase 1) grid view
Tests/GridEditCoreTests/    engine unit tests
Tests/GridEditTests/        app-layer unit tests
scripts/                    vendored org templates: codesign/notarize/make-icns/brew
docs/{en,ja}/               RFP (design of record)
assets/                     AppIcon-1024.png source (not yet added)
```

## Project rules

- **The release build pins the linked SDK.** macOS decides which generation of
  window chrome to draw from `LC_BUILD_VERSION`'s sdk field, and the Xcode 27 /
  Swift 6.4 `swift build` stamps it with the deployment target, not the SDK it
  compiled against — an app shipped that way draws with the previous design
  (square window corners). `make build` passes `-platform_version macos
  $(MACOS_MIN) $(MACOS_SDK)` (the minimum read from Package.swift, so it is
  stated once), and `make verify-release` fails if the built bundle's sdk is not
  the current one. Signing, notarization and every test pass either way, so the
  gate is the only thing that can catch it.
- **GridEditCore never imports AppKit.** Parsing, serialization, encoding /
  delimiter / line-ending detection, and the selection model live here as
  pure, unit-tested logic. UI code consumes them.
- **Feature scope is the RFP.** Full csv-editor v0.2.1 parity + semicolon
  delimiter detection; 500 MB file cap. No spreadsheet features (formulas,
  sheets, charts, xlsx/ods, macros), no row filtering / frozen panes —
  these are deliberate, documented rejections; do not re-add them.
- **Cell editing must ride the AppKit field editor** — native IME behavior is
  the reason this app exists. Do not build a custom text-input path.
- **csv-editor's testdata/ is the regression baseline** for the Phase 1
  engine (same parse/serialize expectations).
- **TableTool (MIT) is a design reference** (NSDocument structure, format
  detection). Keep the inspired-by attribution in README and LICENSE.

## Gotchas

- **Localization**: user-facing strings go through `L()` / `LPlural()`
  (keys are the English source text; `en.lproj` is an identity table).
  Add every new key to BOTH `Sources/<target>/Resources/{en,ja}.lproj/
  Localizable.strings` — LocalizationTests fails on key-set drift. The
  Makefile copies the SPM resource bundles (`GridEdit_*.bundle`) into
  the app's Resources; without that step every string falls back to
  English. Tests must never assert English literals for UI strings
  (the test process runs in the system language) — compare against
  `L(...)` instead.

- **Never use SwiftPM's `Bundle.module`; use `Bundle.appResources` /
  `Bundle.coreResources`.** The generated `Bundle.module` accessor only
  tries `<name>.bundle` beside `Bundle.main.bundleURL` (i.e. the `.app`
  root, not `Contents/Resources`) and then an absolute `.build` path
  baked in at compile time. Both resolve on the build machine and neither
  resolves anywhere else, so it trapped at launch on every fresh install
  through v0.2.3. `ResourceBundleLocator` searches the app layout first
  and degrades to English instead of trapping. This class of bug is
  invisible locally — verify a packaged build with the `.build`
  resource bundles moved aside.

- **The cell editor is an NSTextView overlay, not an NSTextField.** Inside
  an NSTableView the field-editor delegate forwarding
  (`control:textView:doCommandBySelector:`) does not fire, so an
  NSTextField editor silently swallows Return/Tab/Esc. NSTextView's own
  delegate path (`textView(_:doCommandBy:)`) is reliable. Do not "simplify"
  back to NSTextField.
- **The grid is self-drawn by GridRowView; native gridStyleMask stays
  off.** NSTableView paints its grid across the empty area below/beside
  the data too, and not only via drawGrid(inClipRect:) — clipping that
  override (or even draw(_:)) does NOT remove the phantom lines. Row-
  local drawing is the reliable way to end the table at its data.
  Phantom stripes are clipped in GridTableView.drawBackground.
- **The editor overlay must be re-raised when row views rebuild.** A full
  reloadData rebuilds row views lazily on the *next* layout pass; when
  selection change and beginEdit happen in one event cycle (double-click),
  fresh row views stack over the editor and the blanked cell looks empty.
  GridTableView.didAddSubview re-raises `overlayEditor` — keep that wiring
  when touching the edit session.
- **Scripted E2E typing must leave Japanese IME first** (System Events
  `key code 102` = Eisū). With the IME composing, Return commits the
  composition — which is the *correct* user-facing behavior, but makes an
  automation script think the commit failed.

- `Info.plist` `NSDocumentClass` must be the **runtime** class name
  `GridDocument` (set by `@objc(GridDocument)`), not the Swift-qualified
  `GridEdit.GridDocument` — the qualified form makes every document fail
  with "No document could be created." Keep both in sync if renaming.
- Signing: pure AppKit needs **no entitlements** — `codesign-darwin-app.sh`
  is called with the entitlements argument intentionally omitted (see
  CONVENTIONS.md §Native Swift / AppKit).
- New behaviour ships with tests, README.md + README.ja.md updated in the
  same commit, and a CHANGELOG entry (org pre-completion checklist).
