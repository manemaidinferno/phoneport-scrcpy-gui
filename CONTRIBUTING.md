# Contributing to Phoneport

Thanks for helping make Phoneport, the free scrcpy GUI, better.

## Ways to contribute

| You are… | You can… |
|---|---|
| A user | Report bugs, suggest features, vote in [Discussions](https://github.com/manemaidinferno/phoneport-scrcpy-gui/discussions) |
| A gamer | Share key-map profiles for games (see *Key-map profiles* below) |
| A phone tinkerer | Document quirks for your phone brand (Samsung, Xiaomi, OPPO, Huawei…) |
| A translator | Add or improve a locale in `locales/` and translate `README.<lang>.md` |
| A developer | Fix a [`good first issue`](https://github.com/manemaidinferno/phoneport-scrcpy-gui/labels/good%20first%20issue), improve latency, add a feature |
| A designer | Improve the UI — sources live in [``](design notes) |

## Development setup

```bash
git clone https://github.com/manemaidinferno/phoneport-scrcpy-gui.git
cd phoneport
# toolchain: Rust stable, Node 20+, pnpm; Android platform-tools for adb
pnpm install
pnpm fetch:scrcpy   # downloads and checksum-verifies the scrcpy server
pnpm tauri dev
```

Do not commit binaries; the scrcpy server and platform-tools are fetched by script.

## Pull request checklist

- [ ] One logical change per PR, linked to an issue (`Closes #123`)
- [ ] `pnpm lint` and `cargo test` pass
- [ ] Tested with at least one real phone (model and Android version in the PR)
- [ ] UI changes include an updated screenshot (re-render with `python render.py .` — see `design notes`)
- [ ] User-facing changes are added to `CHANGELOG.md` under **Unreleased**
- [ ] Commits follow [Conventional Commits](https://www.conventionalcommits.org/) (`feat:`, `fix:`, `docs:` …)

## Key-map profiles

Profiles are JSON files in `keymaps/`, named after the game's package id (`com.example.game.json`).
Include a screenshot of the layout, the phone resolution you made it on and the game version.
Profiles only map keys to touches; macros that play the game for you are not accepted.

## scrcpy

Phoneport bundles the scrcpy server unmodified. Engine changes belong upstream in [Genymobile/scrcpy](https://github.com/Genymobile/scrcpy); please do not open issues there for Phoneport UI problems.

## Code of conduct

Be kind and constructive. Harassment and hate speech are not tolerated.
