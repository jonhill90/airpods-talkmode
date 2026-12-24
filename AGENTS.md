# airpods-talkmode: agent orientation

*(`CLAUDE.md` is a symlink to this file; edit `AGENTS.md` only.)*

**What this is:** minimal macOS menu-bar utility (`TalkMode.app`) and CLI (`talkmode`) written in Swift that keeps AirPods in headset (HFP mic) mode during voice-agent sessions. Follows `central-hub STD-0009` (`app` archetype).

## Hard Rules

1. **Keep it minimal and zero-dependency.** `main.swift` compiles directly with `swiftc` against macOS system frameworks (`AppKit`, `CoreAudio`, `Carbon.HIToolbox`). Do not introduce Xcode project bloat or third-party package managers unless a concrete requirement demands it.
2. **Preserve CLI and app install paths.** `build.sh` installs `TalkMode.app` to `~/Applications` and symlinks `talkmode` to `~/.local/bin/talkmode`. Keep `Info.plist`, `build.sh`, and `talkmode` aligned.
3. **Public repository hygiene (`central-hub D-0013`).** Never commit private paths, personal device names, tokens, or secrets.
4. **No empty scaffold directories.** Create `docs/` only when real architecture, ADR, or runbook documents are needed.
5. **Branch + PR discipline.** Use a short-lived branch, SSH-signed commits, zero `Co-authored-by` trailers, and verify `swiftc` builds cleanly before merging.

## Where to Look

| Need | Location |
|---|---|
| Human overview, behavior diagram, and usage | [README.md](README.md) |
| Swift menu-bar app source | `main.swift` |
| CLI toggle wrapper | `talkmode` |
| macOS app bundle metadata | `Info.plist` |
| Build and local install script | `build.sh` |
| License | [LICENSE](LICENSE) |

## Validation

```bash
swiftc -O -target arm64-apple-macos14.0 main.swift -o /tmp/TalkMode-check && rm -f /tmp/TalkMode-check
zsh -n build.sh && zsh -n talkmode
```
