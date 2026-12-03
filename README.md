# Retro Console Surround Sound Tests

![Pixel art of a CRT television surrounded by a 5.1 speaker ring](img/hero.png)

Homebrew test programs that play sounds encoded the way games of each console did it, so you can check that a Dolby Surround / Pro Logic decoder (a receiver, or an emulator's own decoder) puts every sound in the right speaker.

**Page:** https://immaculatevibes2025.github.io/retro-console-surround-tests/

Each console's test is its own release (`snes-v1.3`, `n64-v1.5`, `ps1-v1.1`, `ps2-v1.0`), so each can be updated and downloaded on its own.

| Console | Test | Download | Runs on |
|---|---|---|---|
| SNES | Dolby Surround Test v1.3 | [snes-dolby-surround-test-v1.3.zip](https://github.com/immaculatevibes2025/retro-console-surround-tests/releases/download/snes-v1.3/snes-dolby-surround-test-v1.3.zip) | Snes9x, bsnes, flash cart |
| N64 | Dolby Surround Test v1.5 | [n64-dolby-surround-test-v1.5.zip](https://github.com/immaculatevibes2025/retro-console-surround-tests/releases/download/n64-v1.5/n64-dolby-surround-test-v1.5.zip) | ParaLLEl N64, Mupen64Plus-Next, ares, flash cart |
| PS1 | Dolby Surround Test v1.1 | [ps1-dolby-surround-test-v1.1.zip](https://github.com/immaculatevibes2025/retro-console-surround-tests/releases/download/ps1-v1.1/ps1-dolby-surround-test-v1.1.zip) | Beetle PSX, SwanStation, DuckStation (US BIOS) |
| PS2 | Pro Logic II Surround Test | [ps2-pro-logic-ii-surround-test.zip](https://github.com/immaculatevibes2025/retro-console-surround-tests/releases/download/ps2-v1.0/ps2-pro-logic-ii-surround-test.zip) | PCSX2, real PS2 via uLaunchELF |

## How the matrix works

| Channel | Encoded as |
|---|---|
| Left | Left only |
| Center | Same sound in L and R (L + R) |
| Right | Right only |
| Surround | L and an inverted copy in R (L − R) |

## The tests

- **SNES, N64, PS1:** a voice announces "Left channel", "Center channel", "Right channel" and "Surround channel"; the surround test then plays a helicopter that should come only from the rear speakers. D-pad picks the channel, one button auto-cycles, another stops. Each download includes the ROM or disc image, full source and a `preview.wav` of the encoded output.
- **PS2:** Pro Logic II tests (each speaker, in-between positions, game-style surround mixes, circle sweeps, 40 Hz subwoofer, ambience, dialogue with surround, quiet levels, interpolation), real DTS 5.1 and Dolby Digital 5.1 bitstream tests, and accuracy tests (lip-sync, level match across PLII / DD / DTS, a 10-minute long run). See the README in its zip.

## Emulator notes

- **PS1:** stock PCSX ReARMed plays negative SPU volumes as positive, so surround comes out of the centre. A patch is included in the PS1 zip.
- **N64:** built with a small libdragon fix (included) so Mupen64Plus-based emulators don't crash when audio starts.

## Site

`index.html` and `img/`, `audio/` are the GitHub Pages site. The pixel art is original and drawn for this page.

Homebrew test software. Not affiliated with or endorsed by Dolby, DTS, Nintendo or Sony; their names and trademarks belong to their owners.
