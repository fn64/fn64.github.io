# WM2000 comparison captures

Screenshots for the side-by-side comparison: emulator, conventional
recomp (N64Recomp + N64ModernRuntime + RT64), and fn64. Raw captures stay
outside git. Only the curated frames and crops used on the site get committed.

## Windows PC: emulator and conventional recomp

Software, run as black boxes. Their source is never read.

- **Conventional recomp:** WWF WrestleMania 2000: Recompiled v0.3.2, from
  github.com/jessetbh/WWFWrestleMania2000Recomp/releases.
- **Emulator:** simple64, a mupen64plus frontend whose default renderer is
  paraLLEl-RDP at native resolution. That renderer is the accuracy reference.
  Confirm in its video settings that paraLLEl-RDP is selected and upscaling
  is off.

Setup:

1. Use the same ROM file on every machine. Check its hash on each one and
   write it down: `certutil -hashfile wm2000.z64 SHA1` on Windows,
   `shasum wm2000.z64` on macOS. All hashes must match.
2. Windows display scaling: 100%. Windowed mode, not fullscreen.
3. Photograph or screenshot every graphics settings screen you use, so each
   capture's settings are on record.

## Scenes

Static screens give the exact same frame everywhere, so pixel diffs mean
something there. In-match scenes can only be the same scene, never the same
frame. They are labeled that way on the site.

| # | Scene | Exact frame? |
|---|---|---|
| 1 | Title screen | yes |
| 2 | Main menu | yes |
| 3 | Character select, first wrestler highlighted | yes |
| 4 | Match start, paused immediately | close |
| 5 | Mid-match close-up, paused | same scene only |

## What to capture per scene

| Source | Settings |
|---|---|
| simple64 | native resolution, 4:3 (defaults) |
| Recomp | 1× (native), 4:3, no MSAA |
| Recomp | 4×, 4:3 |
| Recomp | 4×, widescreen |

Capture lossless PNG, for example with the Snipping Tool set to window mode.
Never use JPEG. Name files `NN-source-setting.png`, e.g.
`03-recomp-4x-wide.png`.

Copy everything to the Mac at
`/Volumes/External/artifacts/fn64/compare/wm2000/windows/`, with the
settings screenshots and the ROM hash in a `notes.txt`.

## Mac: fn64 (later, when the perf session is not measuring)

The same five scenes at native, 4× 4:3 and 4× widescreen, using F2, which
saves the game viewport at its displayed size. Saved to
`.../compare/wm2000/fn64/`. 4× and widescreen are on the unmerged perf branch,
so the binary and commit used are recorded with the captures.

## What the site claims from these

- Exact-frame scenes: pixel-diff images and changed-pixel counts between each
  pair of sources.
- Every zoomed detail states a measured difference at equal settings.
- Where RT64 or the emulator looks better, the page shows that too.
