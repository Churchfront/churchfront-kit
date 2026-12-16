# Churchfront Kit

The code the Churchfront App Suite shares (formerly CueKit; the Swift package and module names `CueKit`, `CueDesign` and `CueNDI` are unchanged so existing apps keep building). Fix it once here and every app gets it on its next update.

| Module | What it holds | Replaces |
|---|---|---|
| `CueDesign` | Signal colours (the neutral grey ramp), spacing, Figtree, panel labels, button press style | `Theme.swift` in Churchfront Cues, Tracks and Video |
| `CueNDI` | NDI in and out, loading the runtime at run time (no SDK needed to build) | `NDIBridge` in Churchfront Screens and Churchfront Video |

Planned, in order: `CueATEM` (switcher + PTZ, from CueVideo), `CueMIDI` and `CueOSC`, `CueConnector` (shared Claude connector plumbing), then `CueLink`, the one protocol every Cue app uses to find and follow the others.

## Using it in an app

```swift
// Package.swift
dependencies: [
    .package(url: "https://github.com/Churchfront/churchfront-kit.git", from: "0.2.0"),
],
targets: [
    .executableTarget(name: "MyApp", dependencies: [
        .product(name: "CueDesign", package: "CueKit"),
        .product(name: "CueNDI", package: "CueKit"),
    ]),
]
```

```swift
import CueDesign
SignalFont.register()                        // once at launch
Text("Program").signalPanelLabel()
view.background(SignalColor.surface)

import CueNDI
ndi_set_app_name("CueVideo")              // the name other NDI devices see
```

To try a CueKit change inside an app before it is released, point the app at your local copy: `swift package edit CueKit --path ../churchfront-kit`, and `swift package unedit CueKit` when done.

## Rules

- **Versions.** Every release is a tag (`0.1.0`, `0.2.0`). Apps pin `from:` a version and move up when they are ready. Breaking changes bump the minor version while we are below 1.0.
- **Names.** Design types start with `Signal` (after the Churchfront Signal design system) so they never clash with app types like CueStack's `CueColor` cue tags.
- **Nothing app-specific.** If only one app needs it, it stays in that app. Things move here once two apps need them.
- **The dark ramp is neutral grey**, never blue-tinted. A test enforces it.
- **Reviews.** Changes here reach every app, so Jake and Matt both review (see `CODEOWNERS`).
- **Platforms.** macOS 14 and iOS 17, the lowest any Cue app targets.

## NDI

NDI is a registered trademark of Vizrt NDI AB. CueKit ships no NDI runtime: it loads one from NDI Tools or the NDI SDK. Set `CUE_NDI_BORROW=1` on a developer Mac to use ProPresenter's copy for testing (that copy is ProPresenter's licence, so never in a release).

Figtree is licensed under the SIL Open Font License 1.1.

## License

Apache License 2.0 (see `LICENSE` and `NOTICE`). The bundled Figtree font is under the SIL Open Font License 1.1 (`Sources/CueDesign/Resources/OFL.txt`). The Churchfront name and logo are trademarks of Churchfront LLC and aren't covered by the license.
