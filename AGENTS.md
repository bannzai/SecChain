# AGENTS.md

## Language

- Code comments and everything that lives in the repository (README, `documents/`, `docs/`, rules, skills) are written in English. SecChain is an open-source project (MIT).
- Conversation with the maintainer, issue bodies, pull request bodies, and GitHub comments are written in Japanese.

## Requirements and design decisions

`documents/PROJECT.md` is the source of truth for scope, non-goals, security invariants, and the fixed design decisions (data protection keychain, command-line tool embedded in the app bundle, Developer ID distribution, app-layer user authentication). Read it before changing Keychain access, code signing, entitlements, or the command-line interface.

## Verification

Which machine builds, tests, runs the simulator, and runs the macOS app is not decided in this repository: follow the user settings (`~/.claude/CLAUDE.md`, the "実行場所の判定" section of the verify skill `~/.claude/skills/verify/SKILL.md`, Phase 1 of the ios-simulator skill `~/.claude/skills/ios-simulator/SKILL.md`, and Phase 1 of the macos-simtunnel skill `~/.claude/skills/macos-simtunnel/SKILL.md`). Below are only the checks and entry points specific to this repository.

Save the full output of a check under `./tmp/` and inspect the whole log with `grep -i -e warning -e error` rather than a truncated tail.

| Command | Purpose |
| --- | --- |
| `make` | Same as `make macos`: install the Release build to `/Applications/SecChain.app`, the entry point for trying the app by hand. `macos` is the default goal. It runs no check or test; CI runs them |
| `make verify` | The checks of CI, in its order: `make test`, `make check-localization`, `make test-hooks`, `make build-macos`, and `make build-ios`. Needs the team's signing identity for the builds and `claude` on PATH for the hooks |
| `make build-macos` | Build the macOS app together with the embedded command-line tool (`-derivedDataPath tmp/DerivedData`) |
| `make build-ios` | Build the iOS app for the generic iOS Simulator destination |
| `make ios` | Build, install, and launch the iOS app on the project's simulator (started through `sim-boot`) |
| `make ios-device` | Build the iOS app for a physical device (`make build-ios-device`), then install and launch it on the connected iPhone or iPad, or on the one passed as `DEVICE_UDID=<UDID>`. Needed for what only a real device reaches: iCloud Keychain sync and answering a remote approval with Face ID |
| `make ios-ota` | Archive the iOS app and upload it to Cloudflare R2 for over-the-air installation on an iPhone, through the `ios-ota-install` skill of castle (`OTA_SKILL_DIR`, default `~/.agents/skills/ios-ota-install`). Prints `PAGE_URL`, the build's page on the skill's Cloudflare Worker, to open in Safari on the iPhone. Needs `CLOUDFLARE_API_TOKEN` in the environment (the script uploads with `npx wrangler`) and the iPhone's UDID registered with the team. Do not write the printed `PAGE_URL` into the repository, an issue, or a pull request: its host name identifies the maintainer's Cloudflare account. `OTA_SLACK_CHANNEL=<channel>` also posts the page to Slack |
| `make test` | Unit tests. They use an in-memory Keychain double and need no signing identity, so they also run in CI |
| `make check-localization` | Every text of the apps is in the String Catalog (`SecChainCore/Sources/SecChainUI/Resources/Localizable.xcstrings`) with a Japanese translation and is looked up in the right bundle. Also runs in CI |
| `make test-hooks` | The Claude Code hooks shipped with the agent skill (`skills/secchain/hooks/`): the guard, against the calls it has to stop and the ones it has to let through, and the Claude Mods plugin that masks values, through `claude plugin validate` and `claude plugin test` (needs `claude` on PATH). Also runs in CI |
| `make test-integration` | Tests against the real data protection keychain. Requires a build signed with the team's identity; not available in CI for pull requests from forks |
| `make macos` | Install the Release build to `/Applications/SecChain.app` |
| `make macos-debug` | Install the Debug build over it at `/Applications/SecChain.app`, for operations that only the Debug build has. Run `make macos` afterwards to go back to the Release build |
| `make cli` | Symlink the embedded tool from the installed app into `~/.local/bin/secchain` |
| `make screenshots` | The App Store screenshots of the iOS app, in every language and for both device classes, into `fastlane/screenshots` (`scripts/generate_screenshots/README.md`). Runs simulators, so not in CI |

An unsigned `swift build` product cannot read SecChain's Keychain items (`documents/PROJECT.md`, design decision 2). Verify command-line behavior that touches the Keychain through `make macos` and `make cli`, not through `swift run`. Both need the team's signing identity, which CI runners and simtunnel sessions do not have.

Follow `.claude/rules/secret-handling.md` during verification: use fake values and never echo a secret value into a log, an issue, or a pull request.

### Checking screens

Where screens are checked follows the user settings named at the top of "Verification". The entry points of this repository:

- The local iOS Simulator entry point is `make ios` (the project's simulator, started through `sim-boot`).
- A simtunnel session cannot do a check that is not made of tap, type, and screenshot operations (XCUITest, `xcrun simctl` as the subject of the check).
- When using simtunnel (the app runs on a GitHub Actions macOS runner, in an iOS Simulator or on the runner's desktop for the macOS app, that joins the maintainer's tailnet):
  - Push the branch first. A session builds the pushed tip of `--ref`; without `--ref` it builds `main`.
  - iOS: `SIMTUNNEL_REPO=bannzai/SecChain ~/ghq/github.com/bannzai/simtunnel/local/simtunnel up <session> --ref <branch> --wait` starts `.github/workflows/simulator-session.yml`. Operate and capture with `scripts/ios-wda.sh --session <session>` of the `/ios-simulator` skill.
  - macOS: the same command with `SIMTUNNEL_WORKFLOW=macos-app-session.yml` starts `.github/workflows/macos-app-session.yml`. Operate and capture with `scripts/macos-wda.sh` of the `/macos-simtunnel` skill.
  - Name sessions `secchain-<worktree>` (iOS) and `secchain-<worktree>-mac` (macOS). A session name becomes a tailnet host name, so it must not collide with sessions of other repositories.
  - Close a session with `simtunnel down <session>` and the same environment variables as `up`, because macOS runners are shared with CI.
  - A remote session can pass launch arguments through the WebDriverAgent API (iOS: `arguments` of `POST /session/<id>/wda/apps/launch`; macOS: `appium:arguments` when the session is created), which is how a locale such as `-AppleLanguages (ja)` is checked. The skill scripts (`ios-wda.sh`, `macos-wda.sh`) do not expose them yet. Debug builds offer hard-to-reach states on screen instead of depending on arguments: "Use Demo Data" on the "SecChain cannot reach its Keychain items" screen and in the repository list's toolbar, and "Show Sample Error" in the same toolbar. The macOS session builds the `DebugUnsigned` configuration (Debug without code signing, because the runner has no signing identity), so the macOS app always starts on that screen. The iOS Simulator build is signed locally and reaches the simulator's Keychain, but nobody can answer the authentication that revealing a stored value needs, so a reveal is checked with demo data. Add a debug-only control when a check needs a state none of them reaches.

## Xcode project

- `SecChain.xcodeproj` is the only source of truth for the project structure. Change it through the Xcode GUI or by editing `project.pbxproj` directly.
- Do not run `xcodegen generate` and do not keep a `project.yml` in the repository. The mechanical check is the `xcode-project-source` item of `~/.agents/skills/create-new-app/scripts/check-setup.sh`.
