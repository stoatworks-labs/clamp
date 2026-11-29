# clamp

> **AI-assisted project.** This codebase was created with [Claude](https://claude.com/claude-code)
> (Anthropic), directed and reviewed by a human author. As of v0.1.1 it's had its **preset menu
> checked in Arena 7.29 on macOS**, which sets values and reads them back rather than looking at
> the picture; it's not been watched running there. On Windows v0.1.0 passed 8 of the fleet's 9
> Arena gate checks; v0.1.1 on Windows: this release's build passed the same gate (Arena 7.27.1, software rendering): all 19 controls as declared, 12 shown moving the picture (Bias and Drive with Triode On), Sag Attack and Sag Recovery left to their own checks (the gate's still picture never changes brightness), and all 6 presets listed and recalled exactly. On macOS it's also loaded by
> [oxbow](https://github.com/stoatworks-labs/oxbow), which is a real FFGL host but isn't
> Resolume. Everything else is measured by an offline harness that drives the real plugin class
> in a headless GL context and reads each claim back out of the picture it made, with sixteen
> negative controls to show each check can fail. The full rundown is under [Status](#status).

A video amplifier whose DC restoration has failed, as an FFGL effect for
[Resolume](https://resolume.com) Arena and Avenue. Black wanders about with the picture, a
flash darkens whatever comes after it, and lines and fields tilt, all because one capacitor is
doing what capacitors do.

![A test card through a failing clamp: colour bars, a grey ramp whose dark end is crushed where the bars above pushed black down, and a dark ground that lightens toward the bottom of the field](docs/hero.png)

<sub>One frame, rendered by `cltest`, the offline harness, rather than captured from
Resolume. The defaults: 625/50, a coupling of 6.3 ms, a clamp with 0.2% of a time
constant per porch, a little supply sag. Black lightens down the field as the
bright bars at the top bleed out of the capacitor.</sub>

<!-- downloads:start -->

## Download

**[v0.1.1](https://github.com/stoatworks-labs/clamp/releases/tag/v0.1.1)** — prebuilt for macOS and Windows. Pick your platform:

<details>
<summary><b>macOS</b> — Universal (Apple Silicon + Intel)</summary>

| Build | Download | Size |
| --- | --- | --- |
| Universal (Apple Silicon + Intel) · .dmg disk image | [`clamp-0.1.1-macos-universal.dmg`](https://github.com/stoatworks-labs/clamp/releases/download/v0.1.1/clamp-0.1.1-macos-universal.dmg) | 254 KB |
| Universal (Apple Silicon + Intel) · .zip archive | [`clamp-macos-universal.zip`](https://github.com/stoatworks-labs/clamp/releases/latest/download/clamp-macos-universal.zip) | 210 KB |

</details>

<details>
<summary><b>Windows</b> — x64</summary>

| Build | Download | Size |
| --- | --- | --- |
| x64 · .exe installer | [`clamp-0.1.1-windows-x86_64-setup.exe`](https://github.com/stoatworks-labs/clamp/releases/download/v0.1.1/clamp-0.1.1-windows-x86_64-setup.exe) | 264 KB |
| x64 · .zip archive | [`clamp-windows-x86_64.zip`](https://github.com/stoatworks-labs/clamp/releases/latest/download/clamp-windows-x86_64.zip) | 137 KB |

</details>

All builds, checksums and release notes: [github.com/stoatworks-labs/clamp/releases](https://github.com/stoatworks-labs/clamp/releases).

macOS builds are signed and notarised and open normally. The Windows builds are unsigned, so SmartScreen warns once.

<!-- downloads:end -->

## The one idea

Video amplifiers were joined by capacitors, and **a capacitor doesn't pass DC**.
The picture's black level is DC, so it was put back on every line by a *clamp*: a
switch that pulled the signal to a reference during the back porch. When the clamp
is weak or dead, the coupling capacitor and the next stage's input resistance
make a high-pass filter on the whole raster, run in time order through every line
and every blanking interval.

The host's frame goes in as the active area of a real 625/50 or 525/59.94
field (sync, back porch, 52 µs of picture, front porch, the blank lines and the
half line, all in real time), and that one RC runs through the lot.

## What falls out

None of this is drawn:

- **Black wanders with picture content.** The average over τ is forced to the
  reference, so a bright scene pushes black down and a dark one lifts it.
- **A bright moment darkens the next one**, and the next recovers on the RC's
  curve.
- **Lines tilt** across their width when τ is near a line time, and **fields
  tilt** top to bottom when it's near a field.
- **A healthy clamp takes it all out**, line by line, apart from the residual its
  own switch leaves over the porch.

Two separate mechanisms sit on top. The **supply sags** with average picture
level and recovers on its own time constants, so the gain breathes with the content.
And there's an optional **triode stage**, which clips hard on one side, at cutoff, and
softly on the other, where grid current loads the source.

![Show Blanking: the whole field as a raster, sync at the left, the back porch, the picture, the front porch, and the blank lines at the bottom](docs/raster.png)

<sub>Show Blanking: the same frame as the whole field, with sync (drawn at its tip),
the porch where the clamp closes, the active line, the front porch, and the
vertical blanking below. The whole view is lifted to a quarter grey so you can see the blanking.</sub>

[![Clamp: a video amplifier with a failed black-level clamp, for Resolume](docs/video-thumb.png)](https://www.youtube.com/watch?v=DUTIRrxeJA8)

*[Watch it](https://www.youtube.com/watch?v=DUTIRrxeJA8) (53 seconds):
a dead clamp letting black wander across hard cuts, flashes darkening what follows, a line-time
coupling dragging dark streaks, field tilt cleared by Clamp Health and put back to black by
Clamp Reference, supply sag, the triode stage, and Show Blanking's whole-field raster. It's all
the plugin's own output. An FFGL plugin doesn't have a window to film, so the footage comes from
this repo's offline harness (`cltest --pipe`, driven by a cue sheet) rather than off a screen,
and the clips are Resolume's bundled demo media.*

## Controls

| Group | |
| --- | --- |
| **Coupling** | Coupling (τ, 20 µs to 2 s), Standard (625/50, 525/59.94), Per Channel (each of R, G and B its own amplifier, or luma alone) |
| **Clamp** | Clamp Health (dead at 0; 20 time constants a porch — perfect — at 1), Clamp Reference (−0.25 to +0.75: where black is put back, and where the average is forced when it is not) |
| **Supply** | Sag Depth (gain 1 − depth × APL), Sag Attack, Sag Recovery (5 ms to 2 s) |
| **Stage** | Triode On, Bias (toward cutoff or toward grid current), Drive (0.5 to 4) |
| **Output** | Mix, Show Blanking |

Clamp Reference is also where the next stage's grid returns, so it's both the
black level of a working clamp and the average of a dead one. At its default of
+0.25 a failed clamp's picture stays in view; set it to 0 (a quarter of the
slider) for black at black when the clamp is healthy.

## Presets in Resolume's preset menu

Clamp has no Preset control, but from v0.1.1 **Resolume's own preset menu** (the dropdown at
the top of the effect's panel) has six failing amplifiers in it:

- **Failed DC Restore**: a long coupling with a dead clamp. A cut from bright to dark arrives
  crushed and climbs back.
- **Line Streaks**: a coupling of about one line. Bright shapes leave dark trails to their right.
- **Colour Drift**: each channel drifts on its own, so the shadows take the opposite tint of a
  strongly coloured scene.
- **Sagging Supply**: black stays put, but the picture dims towards white and takes about a
  second to come back.
- **Hot Valve**: an overdriven triode stage. Black sits on a floor of grey and the highlights
  round off.
- **Tired Clamp**: a weak clamp fighting the coupling, which shades the picture under bright
  areas.

There's nothing to install: the first time Arena or Avenue loads Clamp, it writes them into
`Documents/Resolume Arena/Presets/Video Effects/SW Clamp/` (Avenue's own folder in Avenue)
before Resolume reads that folder. Loaded anywhere but Resolume, it writes nothing. They leave
Standard, Mix, Show Blanking and Arena's own Opacity alone. Clamp only replaces a preset it
wrote and you haven't changed: edit one and yours stays, delete one and it stays gone. Delete
the folder to get all six back, or set `STOATWORKS_ARENA_PRESETS=off` to stop it writing
anything.

## Status

**v0.1.1, and still early days.** v0.1.0 came out on 23 September 2026. v0.1.1 adds the
[preset menu](#presets-in-resolumes-preset-menu) and fixes three things a host sees:

- **Transparent areas stay transparent.** On clips with transparency, v0.1.0 shifted the black
  level of every pixel, the transparent ones included, so a keyed clip laid a grey haze over
  the layer below and soft edges shifted too far. The shift now works on the colour and leaves
  coverage alone (`cltest --alpha`: transparent pixels came out at up to 0.197 on v0.1.0's
  code, exactly 0 now). The coupling capacitor still counts a transparent area as black
  signal. Opaque clips render exactly as before.
- **Resolume's drawing state is handed back.** v0.1.0 left the program, the vertex array, the
  active texture unit, two texture bindings, the read framebuffer, the pack alignment and the
  clear colour changed, and drew under whatever blending, scissoring, depth testing or culling
  the host had on. It now draws with those off and puts all of it back (`cltest --glstate`: 9 of
  11 cases failed on v0.1.0's code, none now).
- **No shell at load.** Adding the effect started a shell to make its log folder, which took
  about 5 ms during Arena's plugin scan and broke on a path with an apostrophe in it. The
  folder is now made without a shell when the effect sets up its GL, not in the constructor
  (`cltest --construct`: 40 µs).

### Measured offline, on macOS

`tools/verify.sh` passes on this Mac (M4 Max, macOS 26.4.1) against a fresh
universal Release build, running every rendered check at **two rasters**, 320×180
and 1280×720, and the same checks pass at 333×187 and 1920×1080 too. Both standards
throughout. Here's what it establishes:

| check | result |
| --- | --- |
| `--droop` | after a burst, the black that follows is on exp(−t/τ) at every measured line or field, worst 0.013 of the derived tolerance; fitted τ 63.998 µs (stated 64), 20.000 ms (20), 0.99999 s (1) for 625/50 |
| `--tilt` | every row of a flat field tilts 0.555906 at τ of a line (stated 0.555906) and 0.0025941 at τ of a field (0.0025941), worst 0.023 of tolerance; at τ = 1 s the derived tolerance (3.4e-5) is two-thirds of the tilt itself (5.2e-5), so there the check bounds the tilt rather than resolving it |
| `--apl` | black moves 0.7481 per unit of APL at τ = 1 s against the steady-state convolution in closed form (worst 0.007 of tolerance) — the fraction of a field that is picture; the state the plugin primes to is the one it settles at, to the bit |
| `--clamp` | the residual after each porch, read from line triples: 0.980199, 0.818731, 0.135335 at 0.02, 0.2 and 2 time constants a porch (stated e^−n to 6 places); a healthy clamp settles black at the reference less what the coupling lets through, to 8e-9 |
| `--reference` | every pixel of ten frames at four settings (dead to strong clamp, luma and per channel, sag, host rates of 50, 60 and 144) against a serial double run of the timeline: worst **2.3 ULP** against a derived bound of 57–83 |
| `--continuity` | host frames at 50, 60, 71.3, 144, 29.97 and 23.976 fps (and 59.94, 60, 50, 23.976 for NTSC) all on one continuous run's trajectory, unseen fields included, worst 1.3e-7 |
| `--sag` | the gain on a patch follows an APL step: fitted attack 0.040 s and recovery 0.200 s (stated 0.04 and 0.2), worst 0.008 of tolerance |
| `--identity` | a perfect clamp, no sag, no triode returns the input within 1.4e-5 (the bound, 2.9e-5, is almost all the line's own drift at τ = 2 s) |
| `--resize` | the raster doubled mid-run; the black level carries straight through it, worst 1.5e-7 |
| `--alpha` | premultiplied in and out, at 320×180 and 1280×720: a key's hole stays empty, a soft edge keeps its coverage, an opaque pixel is the picture over black |
| `--glstate` | the host's GL state (24 items) handed back as found after InitGL, five frames and DeInitGL, and a host that leaves blending or scissoring on gets the same picture as one that doesn't |
| `--construct` | the constructor takes microseconds and touches no disk; InitGL opens the log, even in a folder with a quote in its name |
| `--repeats` | an instant drawn twice or three times, as Resolume does, is byte-identical to it drawn once, and `--continuity` holds with every instant drawn three times (`--repeat 3`) |
| the presets | `arena_presets.py build . --check` (the fleet's preset kit) holds the XML compiled into the plugin to `presets/arena.json` |
| `--offline` | timing to BT.470 / SMPTE 170M exactly; the control laws; the blocked walk against a serial per-sample walk to 5.6e-13; a six-day millisecond clock decides the same fields as exact arithmetic on 3,000 frames |
| `--negative` | sixteen perturbed models — blanking dropped, the state reset each host frame (the spec's two), the sample period from the whole line, the switch closed half the porch, the block decay a sample short, attack and recovery swapped, the clamp never closing, a resize that re-primes, a float clock — each **fails** its check, on the physics and not on a clipped reading |
| mutation | one character of the shipped GLSL (`InputW[ j - 1 - i ]` → `j - 0 - i` in the fill) was caught by `--reference` and `--tilt`, then reverted |
| `tools/sweep.py` | all **13** controls measurably change the picture |
| shaders | all 4, as the plugin compiles them, through `glslc` |
| `--pipe` | 2.5 frames in, exactly 2 out; an unknown cue refused (2); a failed render and a closed stdout each exit 1 |
| the bundle | universal (`x86_64 arm64`), exports `plugMain`, ad-hoc signs; `oxbow` reports `SW Clamp` / `CL01` / `effect` and renders 120 frames through `plugMain` |

Render cost at the defaults, best of three runs of 60 frames after a warm-up,
`glFinish` both sides, on a GPU shared with other builds (the figures moved by up
to 2× between runs): **0.36 ms** at 720p, **0.41 ms** at 1080p, **0.82 ms** at 4K.
Every frame reads a small block of sums back to the CPU, which stalls the pipeline,
and that's on purpose. macOS figures only.

### Not established

On a Mac, **Resolume has only checked the preset menu**. In Arena 7.29 on macOS all six
presets are listed, and adding the effect with each one gives exactly the values
`presets/arena.json` asks for (`arena_presets.py check`, through Arena's REST API). That check
sets values and reads them back; the presets were drawn there as stills, not watched moving.
Everything else above was compiled, rendered and measured offline against the real plugin
class in a headless CGL context, plus an `oxbow` load. I haven't tested how it looks on camera footage
(only on Resolume's bundled demo loops, through `cltest --pipe` for the video), how
thirteen controls read in Arena's inspector, or what Arena's clock does to the raster
over a long session. The triode stage and Show Blanking are looks, and they're only
checked for being alive.

On Windows, v0.1.0's CI build passed 8 of the fleet Arena gate's 9 checks on win-lab
(Resolume Arena 7.27.1, Mesa llvmpipe, no GPU, 2026-09-24), twice: it loads from Extra
Effects, registers as `SW Clamp` / `CL01` / effect, all 19 host controls match the
declaration, it renders and Arena's log stays clean. The ninth, controls, read Sag Attack
and Sag Recovery as dead in both runs. That's because the gate holds a still picture whose
level never changes, so the supply sits settled and its time constants have nothing to act
on; `--sag` measures both. Software rendering says nothing about a GPU or about speed.
v0.1.1 on Windows: this release's build passed the same gate (Arena 7.27.1, software rendering): all 19 controls as declared, 12 shown moving the picture (Bias and Drive with Triode On), Sag Attack and Sag Recovery left to their own checks (the gate's still picture never changes brightness), and all 6 presets listed and recalled exactly.

There's no OpenFX port, and it's not in scope for 0.1.0. There is a
[user guide](https://stoatworks-labs.com/software/clamp/guide/). The
[browser demo](https://clamp-demo.stoatworks-labs.com/) runs the plugin's own
shaders and reads the block sums back as the plugin does, but its CPU half (the
timeline, the field walk and the carried capacitor state) is a hand port to
JavaScript, and nothing checks a port except somebody reading it.

## Build

You'll need CMake 3.15+, a C++17 compiler and the FFGL SDK submodule.

```bash
git clone --recursive https://github.com/stoatworks-labs/clamp
cd clamp
cmake -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --parallel
cmake --install build     # into ~/Documents/Resolume Arena/Extra Effects
```

macOS builds are universal (Apple Silicon + Intel) by default; add
`-DCMAKE_OSX_ARCHITECTURES=arm64` for a faster dev build. Windows needs GLEW via vcpkg.

## Building and testing

The offline harness renders the real plugin class headlessly, on a synthetic
clock at whatever rate a check needs:

```bash
./build/cltest --out /tmp/frame.png --size 1920x1080   # the moving card
./build/cltest --list                                  # every control, kind and default
./build/cltest --droop --tilt --apl --clamp            # each claim, measured
./build/cltest --reference --continuity --sag --identity --resize
./build/cltest --alpha --glstate --repeats             # what a host needs
./build/cltest --construct                             # alone: the log opens once per process
./build/cltest --negative                              # and the checks can fail
./build/cltest --offline                               # what needs no GL (CI)
./build/cltest --bench                                 # 720p, 1080p and 4K
python3 tools/sweep.py                                 # no control is silently dead
tools/verify.sh                                        # all of it, on a fresh universal build
```

Every check takes `--size`; run it at 320×180 as well as whatever raster you care about.
Footage goes through the plugin's own shaders with `--pipe`, in the fleet's frame format:

```bash
ffmpeg -i in.mov -f rawvideo -pix_fmt rgba - \
  | ./build/cltest --pipe --size 1920x1080 --fps 50 --script cues.txt \
  | ffmpeg -f rawvideo -pix_fmt rgba -s 1920x1080 -r 50 -i - out.mov
```

See [`CLAUDE.md`](CLAUDE.md) for the full command reference and
[`AGENTS.md`](AGENTS.md) for the model and the traps.

<!-- attributions:start -->
This project is built on other people's work — see [ATTRIBUTIONS.md](ATTRIBUTIONS.md).
<!-- attributions:end -->

## Licence

MIT — see [LICENSE](LICENSE).
