# Claims to confirm

| Previous README claim | What the repository supports |
| --- | --- |
| Beam is a replacement for a heavier launcher. | Beam is an app launcher. The repository contains no comparative size or performance measurements. |
| Opening the bar only orders a window to the front. | Beam reuses the panel, but each opening also resets the query, refreshes the index, repositions the panel, and refocuses the search field. |
| Command-Space opens the bar from anywhere without Accessibility permission. | Beam uses Carbon's global hotkey registration and makes no Accessibility permission request in source. The repository contains no runtime coverage for the shortcut across macOS configurations. |
| Xcode Command Line Tools with Swift 5.10+ are sufficient to build. | The package declares Swift tools version 5.10, but compiling the Liquid Glass code also requires the macOS 26 SDK. |
| Shorter names win ties. | The fuzzy score subtracts one point per four characters in the target name. The final sort uses the resulting score without an explicit tie-breaker. |
| Beam starts at login. | The app attempts to register a login item with `SMAppService` and ignores registration errors. |
