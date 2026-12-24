# Contributing

Issues and pull requests are welcome.

## Development

- macOS 13+, Xcode or the Command Line Tools (`xcode-select --install`)
- `swift build` to build, `swift test` for the unit tests
- `./build.sh --install` to build the app bundle and try it

## Guidelines

- System frameworks only — no third-party dependencies.
- No network calls or analytics.
- Never record concealed/transient pasteboard items.
- Keep the UI consistent with the rest of the app (system colors,
  SF Symbols).
- Add tests in `Tests/` for changes to the history logic.

For UI changes, a screenshot in the pull request helps.
