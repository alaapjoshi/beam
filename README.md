<p align="center"><img src="docs/images/banner.png" alt="Beam, a macOS app launcher showing search results for sa"></p>

Beam is a native macOS launcher that opens your apps with Command-Space and a few letters.

![Swift](https://img.shields.io/badge/Swift-5.10-FA7343?style=flat&logo=swift&logoColor=white) ![SwiftUI](https://img.shields.io/badge/SwiftUI-AppKit-0D96F6?style=flat&logo=swift&logoColor=white) ![License](https://img.shields.io/badge/license-MIT-blue?style=flat)

## Highlights

- The launcher and ranking engine fit in **286 lines of Swift source**, with no external package dependencies.
- Beam scans **five application folders** in the background each time the panel opens and adds Finder separately.
- Fuzzy search shows **up to nine results** and gives frequently opened apps a ranking boost. Type `vsc` to find Visual Studio Code.
- Use the arrow keys and Enter, Command-1 through Command-9, or the mouse to open an app. Command-Enter reveals the selected app in Finder.

## Gallery

<table>
  <tr>
    <td width="50%"><img src="docs/images/gallery-1.png" alt="Screenshot of the Beam search bar with the query sa and nine matching apps in Liquid Glass" /><br /><sub>Searching for apps with Safari selected</sub></td>
    <td width="50%"><img src="docs/images/gallery-2.png" alt="List of Beam keyboard shortcuts" /><br /><sub>Keyboard shortcuts for the launcher</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/images/gallery-3.png" alt="Diagram: Carbon hotkey, floating panel, AppIndex, fuzzyScore" /><br /><sub>From hotkey to ranked results</sub></td>
    <td width="50%"><img src="docs/images/gallery-4.png" alt="Terminal output of swift test passing" /><br /><sub>Example output for the BeamCore ranking test</sub></td>
  </tr>
</table>

## How it works

Carbon registers Command-Space globally. The hotkey shows a reusable, non-activating AppKit panel that hosts the SwiftUI search view.

`AppIndex` scans `/Applications`, `/System/Applications`, their `Utilities` subfolders, and `~/Applications`. `BeamCore` matches query letters in order and favors prefixes, word starts, and consecutive matches. Before sorting, the index adds a capped bonus based on launch counts stored in `UserDefaults`. `NSWorkspace` opens the selected app.

## Run it

Beam runs on macOS 14 or later. Building from source requires a toolchain with the macOS 26 SDK for the SwiftUI Liquid Glass APIs. If Spotlight or Alfred owns Command-Space, free the shortcut before opening Beam. Spotlight's shortcut is under **System Settings → Keyboard → Keyboard Shortcuts → Spotlight**.

```bash
git clone https://github.com/alaapjoshi/beam.git
cd beam
swift test
make run
```

`make run` builds and opens the local `Beam.app`. Use `make install` to build, replace any existing `/Applications/Beam.app`, and open it. Press Command-Space to open the launcher and Esc to dismiss it.

## Stack

| Layer | Technology |
| --- | --- |
| Language and build | Swift (SwiftPM tools version 5.10), Make, ad-hoc `codesign` |
| Interface | SwiftUI hosted in an AppKit `NSPanel` |
| macOS integration | Carbon `RegisterEventHotKey`, `NSWorkspace`, `SMAppService` |
| Tests | XCTest for the standalone `BeamCore` target |

## Notes

- Beam searches installed apps. File search, calculators, and plugins are outside its scope.
- The hotkey is fixed. Beam shows an alert if registration fails.
- Beam runs without a Dock icon and attempts to register as a login item on startup.
- The panel uses Liquid Glass on macOS 26 and a blur material on macOS 14 and 15.

## Author and license

Alaap Joshi · Computer Science + Data Science, Rutgers University–New Brunswick. [GitHub](https://github.com/alaapjoshi) · [LinkedIn](https://linkedin.com/in/alaapjoshi)

MIT license. See [LICENSE](LICENSE).
