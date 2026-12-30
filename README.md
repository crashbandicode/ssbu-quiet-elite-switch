# ssbu-quiet-elite-switch

> **Disclaimer:** this project was developed with the assistance of AI
> (Claude, Codex and other coding agents) under the operator's direction and
> review.

A Skyline plugin for Super Smash Bros. Ultimate 13.0.5. On the Quickplay
character select, switching from a fighter in Elite Smash to one that is not
brings up a pop-up. This plugin stops that pop-up; the screen still switches
back from the Elite Smash colours.

**Before** (no plugin):

<video src="https://git.syntaxbyexample.com/intpa/ssbu-quiet-elite-switch/media/blob/2a86b45b8b968ddd79830d506bfeadbaed6baa75" aria-label="Before: the pop-up appears" autoplay muted loop playsinline controls></video> [Open the clip](docs/media/before.mp4)

**After** (with the plugin):

<video src="https://git.syntaxbyexample.com/intpa/ssbu-quiet-elite-switch/media/blob/87371581f10bf16d735b970dca22f6b6c047269a" aria-label="After: no pop-up" autoplay muted loop playsinline controls></video> [Open the clip](docs/media/after.mp4)

*Eden, 2026-11-29, without the plugin and with 0.2.0 (NRO `c65d9cc2…`):
Sephiroth is in Elite Smash. Selecting him, then Pyra/Mythra (not in Elite
Smash): without the plugin the game stops on "You haven't unlocked Elite Smash
with this fighter. Returning to standard matchmaking."; with it, the screen
goes straight to Ready to Fight.*

- It changes nothing unless the game is 13.0.5 and the code it hooks is the
  13.0.5 code, or another plugin's hook on it.
- It keeps working next to other plugins that hook the same spot.
- Small: 40 KiB of game memory once loaded (code and data), no heap use.
- UI only: no rating, network or match state changes.

**Hardware tested:** The release ran on a Nintendo Switch across four boots in an 8.5-hour session on December 5, 2026, with no crash or hang.

Eden covered this plugin on October 30 and 31, 2026. The console log recorded
four installs on November 2, and the November 12 card readback matched 0.2.0. Details:
[docs/EVIDENCE.md](docs/EVIDENCE.md); how the hook works:
[docs/HOOK.md](docs/HOOK.md).

## Install

**v0.2.1** (2026-12-29) is the current release. Maintenance release: rebuilt with a repaired Switch toolchain. It fixes a memory error that could cause crashes; nothing else changed. It behaves as v0.2.0, described below. Tested in Eden, not yet on a Switch. [Download](https://git.syntaxbyexample.com/intpa/ssbu-quiet-elite-switch/releases/tag/v0.2.1)

Quiet Elite Switch v0.2.0 (2026-11-13) hides the Quickplay pop-up when switching to a fighter outside Elite Smash.

### What you need

| Thing | Upstream | Our fork | What the fork changes |
| --- | --- | --- | --- |
| Switch firmware | [23.5.0](https://en-americas-support.nintendo.com/app/answers/detail/a_id/22525) | — | — |
| Super Smash Bros. Ultimate | 13.0.5 | — | — |
| Atmosphère | [1.12.2](https://github.com/Atmosphere-NX/Atmosphere/releases/latest) | [RO cleanup](https://git.syntaxbyexample.com/intpa/atmosphere-ro-cleanup-p1) | Cleans up after a module fails to load. |
| Skyline | [latest](https://github.com/skyline-dev/skyline/releases/latest) | [Skyline fork](https://git.syntaxbyexample.com/intpa/skyline) | Protects the logging queue when multiple threads write. |

### Install

1. Fully close Smash. Download `libssbu_quiet_elite_switch.nro` from [release v0.2.1](https://git.syntaxbyexample.com/intpa/ssbu-quiet-elite-switch/releases/tag/v0.2.1).
2. Copy it to `sd:/atmosphere/contents/01006A800016E000/romfs/skyline/plugins/libssbu_quiet_elite_switch.nro` on the SD card. Replace the existing file if prompted.
3. Start Smash.

Keep `manifest.json` and `SHA256SUMS.txt` on your computer for checking the download.

**Update:** Close Smash and replace the same NRO.

**Uninstall:** Close Smash, delete the NRO from the path above and restart the game.

### What changed

| Feature | Change |
| --- | --- |
| Quickplay notice | Switch fighters without dismissing the Elite Smash notice. |
| Compatibility | Works alongside plugins that intercept the same pop-up. |
| Memory use | Uses 40 KiB of game memory, down from 464 KiB. |

[Read the Quiet Elite Switch guide](https://git.syntaxbyexample.com/intpa/ssbu-quiet-elite-switch/src/tag/v0.2.0/docs/HOOK.md).

### Tested on

<details>
<summary>Feature test results</summary>

| Feature | Hardware | Eden |
| --- | --- | --- |
| Quickplay notice | Yes | Yes |
| Compatibility with another pop-up hook | No | Yes (diagnostic build) |
| Memory size calculated from binary | Not applicable | Not applicable |

</details>

### Known limits

- The screen still changes back to standard Quickplay. Matchmaking and GSP follow the usual rules.

## Build

```text
cargo test
cargo skyline build --release
```

## License

MIT; see [LICENSE](LICENSE).
