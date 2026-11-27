# ssbu-quiet-elite-switch

> **Disclaimer:** this project was developed with the assistance of AI
> (Claude, Codex and other coding agents) under the operator's direction and
> review. Nothing is claimed beyond the dated tests cited below.

A Skyline plugin for Super Smash Bros. Ultimate 13.0.5. On the Quickplay
character select, switching from a fighter in Elite Smash to one that is not
brings up a pop-up. This plugin stops that pop-up; the screen still switches
back from the Elite Smash colours.

**Before** (no plugin):

<video src="https://git.syntaxbyexample.com/intpa/ssbu-quiet-elite-switch/media/blob/4b1ea8a840cee39848f9d53353990744e40fbccd" aria-label="Before: the pop-up appears" autoplay muted loop playsinline controls></video> [Open the clip](docs/media/before.mp4)

**After** (with the plugin):

<video src="https://git.syntaxbyexample.com/intpa/ssbu-quiet-elite-switch/media/blob/efee8d0220096188119c6f1901492595037062c8" aria-label="After: no pop-up" autoplay muted loop playsinline controls></video> [Open the clip](docs/media/after.mp4)

*Eden, 2026-10-30, runs e13 (no plugin) and e14 (0.1.0, NRO `8e08dbd4…`):
Sephiroth is in Elite Smash, so the character select opens as Quickplay
(Elite Smash). Selecting him, then Pyra/Mythra (not in Elite Smash): without
the plugin the game stops on "You haven't unlocked Elite Smash with this
fighter. Returning to standard matchmaking."; with it, the screen goes
straight back to Quickplay and Ready to Fight.*

- It changes nothing unless the game is 13.0.5 and the code it hooks is the
  13.0.5 code, or another plugin's hook on it.
- It keeps working next to other plugins that hook the same spot.
- Small: 40 KiB of game memory once loaded (code and data), no heap use.
- UI only: no rating, network or match state changes.

Tested in Eden (2026-10-30/31) and on a Switch (2026-11-02). 0.2.0 is the
build on the Switch card (read back 2026-11-12). Details:
[docs/EVIDENCE.md](docs/EVIDENCE.md); how the hook works:
[docs/HOOK.md](docs/HOOK.md).

## Install

Quiet Elite Switch v0.2.0 (2026-11-13) hides the Quickplay pop-up when switching to a fighter outside Elite Smash.

### What you need

| Thing | Upstream | Our fork | What the fork changes |
| --- | --- | --- | --- |
| Switch firmware | [23.5.0](https://en-americas-support.nintendo.com/app/answers/detail/a_id/22525) | — | — |
| Super Smash Bros. Ultimate | 13.0.5 | — | — |
| Atmosphère | [1.12.2](https://github.com/Atmosphere-NX/Atmosphere/releases/latest) | [RO cleanup](https://git.syntaxbyexample.com/intpa/atmosphere-ro-cleanup-p1) | Cleans up after a module fails to load. |
| Skyline | [latest](https://github.com/skyline-dev/skyline/releases/latest) | [Skyline fork](https://git.syntaxbyexample.com/intpa/skyline) | Protects the logging queue when multiple threads write. |

### Install

1. Fully close Smash. Download `libssbu_quiet_elite_switch.nro` from [release v0.2.0](https://git.syntaxbyexample.com/intpa/ssbu-quiet-elite-switch/releases/tag/v0.2.0).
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

| Feature | Hardware | Eden |
| --- | --- | --- |
| Quickplay notice | Yes | Yes |
| Compatibility with another pop-up hook | No | Yes (diagnostic build) |
| Memory size calculated from binary | Not applicable | Not applicable |

### Known limits

- The screen still changes back to standard Quickplay. Matchmaking and GSP follow the usual rules.

## Build

```text
cargo test
cargo skyline build --release
```

## License

MIT; see [LICENSE](LICENSE).
