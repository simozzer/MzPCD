# MzPCD

**The PCF's idea, on a distortion.** MzPCD is a VST3 effect, a *pattern-controlled
distortion*. DRIVE, TONE and FEEDBACK set where the distortion sits; on every step of your
project, one of 32 patterns pushes all three from there, by as much as you choose for each.
So the drive can bite on the off-beats, the tone open on the fills, and the feedback swell
into a howl on every beat and die away between.

The distortion itself is ReBirth's: its AMOUNT, its SHAPE, its curves and its gains, as
[OpenRB-338](https://github.com/pingw33n/openrb-338) decoded them. It's the same code as the
DIST in [MzDebirth](https://github.com/simozzer/MzDebirth), which compiles it from here.

![The MzPCD panel](docs/screenshot.png)

It's a sibling of [MzPCF](https://github.com/simozzer/MzPCF), the pattern-controlled
filter, and [MzPCG](https://github.com/simozzer/MzPCG), the pattern-controlled gain. The
patterns, the clock and the envelope are MzPCF's, compiled from its repository, so a
pattern number means the same in all three.

The controls:
- **PATTERN** - which of the 32 patterns plays the distortion. Drag the number up or down,
  or use the wheel. The display draws the pattern with the step playing lit, and a meter of
  how hard it is pushing now.
- **RATE** - how long a step is: 1/8, 1/16 or 1/32 of a note.
- **LEVELS** - where the distortion sits:
  - **DRIVE** - how hard the sound goes into the distortion: ReBirth's AMOUNT, 0 to 127. It
    starts at 70, as ReBirth's did.
  - **SHAPE** - ReBirth's SHAPE, 0 to 127. 0 is ReBirth 1.5's hard clip; up from there the
    curve goes ever further round ReBirth's waveshaper, from a warm bend to a folding fuzz.
    As in ReBirth, the level isn't made up for you: a hard clip at a high AMOUNT is louder.
  - **TONE** - dark to bright, the cutoff after the distortion, 500 Hz to 12 kHz.
  - **FDBK** - feedback, as a guitar amp's: the output comes back round, through the
    speaker's resonance, into the input. A little thickens and sustains the sound; more
    howls, at a pitch TONE sets.
- **PATTERN PUSHES** - how far a full-level step pushes each one, from where its knob is:
  - **DRIVE** - up to 127 more AMOUNT, as far as ReBirth's goes.
  - **TONE** - up to three octaves brighter, or, turned left, darker.
  - **FDBK** - more feedback.
  - **DEC** - how fast each step's push dies away, 15 ms to 1.5 s.
- **MIX** and **LEVEL** - dry to all through the distortion, and -24 to +12 dB out.

The pattern follows your DAW's transport, to the sample: step 1 is the first step of every
bar, and it follows loops and tempo changes. With the transport stopped nothing is struck,
and the knobs alone set the distortion.

## Some starting points

- **Bite on the beat**: DRIVE low, pattern 9 or 10, PATTERN PUSHES DRIVE about 80% and TONE
  a little up. Each step snarls, and the sound is clean in between.
- **Feedback swells**: DRIVE and FDBK about half way, pattern 1, PATTERN PUSHES FDBK about
  half, DEC long. The sustain blooms into a howl on the beat and settles back.
- **Auto-wah fuzz**: DRIVE half, TONE low, pattern 11 (a ramp down), PATTERN PUSHES TONE
  all the way up.

## The feedback

A guitar amp feeds back because the speaker's sound reaches the pickup again. Past a point
the loop sustains itself, and the amp's own clipping holds it at a steady howl rather than
letting it run away. MzPCD does the same:

- **The loop:** the output goes round a 2.5 ms acoustic path, about a metre, and a speaker's
  resonance at a quarter of TONE's cutoff (150 Hz to 2.5 kHz), back into the distortion's input.
- **FDBK** sets the loop's gain, up to 1.2 at the resonance.
- **Bounded:** the distortion bounds the loop, so the howl never runs away. Turned down, it
  dies away within a moment.

## Installing

Download `MzPCD-<version>-win64-Setup.exe` from the
[releases page](https://github.com/simozzer/MzPCD/releases) and run it. It asks whether to
install for everyone or just you:

- **Everyone** (needs administrator rights) puts the VST3 in
  `C:\Program Files\Common Files\VST3`, which every DAW scans.
- **Just me** puts it in `%LOCALAPPDATA%\Programs\Common\VST3`. Some DAWs need that folder
  added to their plugin paths once; in Ableton Live it goes under
  *Preferences → Plug-Ins → VST3 Plug-In Custom Folder*.

Then rescan plugins in your DAW. The installer isn't code-signed, so Windows may warn about an
unknown publisher: choose *More info → Run anyway*. Uninstall from *Settings → Apps*.

### macOS (beta)

Download `MzPCD-<version>-macOS-beta.zip` from the
[releases page](https://github.com/simozzer/MzPCD/releases) and unzip it. It holds the VST3 and an Audio Unit (for Logic and GarageBand),
for Apple Silicon and Intel Macs on macOS 11 or later.

They aren't signed by Apple, which takes a paid developer account, so macOS won't open them
with a double-click. Install them from Terminal instead. Type `bash ` (with the space), drag
`install.sh` from the unzipped folder into the Terminal window, and press Return:

    bash ~/Downloads/MzPCD-<version>-macOS-beta/install.sh

It copies everything into your own Library folders, with no password needed, and clears the
"downloaded from the internet" flag that would stop your DAW loading the plugin. Then rescan
plugins in your DAW. `READ ME FIRST.txt` in the zip explains how to install by hand instead.

It's a beta: built and checked on GitHub's Macs, including Apple's own Audio Unit validator,
but not yet tried on a real one. If something doesn't work, please
[open an issue](https://github.com/simozzer/MzPCD/issues).

### Linux (beta)

Download `MzPCD-<version>-linux-x86_64-beta.tar.gz` from the
[releases page](https://github.com/simozzer/MzPCD/releases) and unpack it. It holds the VST3 and an LV2, for 64-bit x86 PCs on Ubuntu 22.04 or later, or another distribution as new. For a **Raspberry Pi 5** on 64-bit Raspberry Pi OS (Bookworm or
later), download `MzPCD-<version>-linux-arm64-beta.tar.gz` instead; it installs the same way.
Install it with one command in the unpacked folder:

    bash install.sh

It copies the plugins into `~/.vst3` and `~/.lv2`, where Linux hosts (Ardour, Bitwig,
Reaper, Carla, Qtractor, Zrythm) look for them, with no password needed. Then rescan plugins
in your DAW. `READ ME FIRST.txt` in the archive explains how to install by hand, and the
few libraries a minimal system might need.

It's a beta: built and checked on GitHub's Ubuntu machines, but not yet tried much in real
Linux hosts. If something doesn't work, please
[open an issue](https://github.com/simozzer/MzPCD/issues).

## Building

Needs Visual Studio 2022+ with *Desktop development with C++*, and two repositories checked
out beside this one: JUCE (`..\JUCE`) and [MzPCF](https://github.com/simozzer/MzPCF)
(`..\MzPCF`), whose patterns, envelope and clock the PCD plays. Pass `-DJUCE_PATH=` or
`-DMZPCF_PATH=` to cmake if they are somewhere else.

    .\build.ps1                 engine check, then the VST3
    .\build.ps1 -NoPlugin       engine check only
    .\build.ps1 -Wav out        and render three demo phrases into out\ to listen to
    .\build.ps1 -Release        and the release downloads into dist\: Setup.exe and a zip

`-Release` needs [Inno Setup 6](https://jrsoftware.org/isdl.php). The installer's script is
`installer\MzPCD.iss`, and it takes its version from `CMakeLists.txt`.

## Releasing

GitHub builds the downloads for every release and attaches them:

1. Bump the version in `CMakeLists.txt`.
2. Write the notes in `docs/releases/v<version>.md`, ending with the credit line, then
   commit both.
3. Tag and push: `git tag -a v0.2.0 -m "MzPCD 0.2.0"`, then `git push origin main v0.2.0`.
4. The *release* workflow builds and checks the plugin, then makes a **draft** release with
   the notes and the two Windows downloads. A few minutes later its Mac job adds
   `MzPCD-<version>-macOS-beta.zip` to the same draft. Read it over on GitHub and publish it.

The Mac build is `.github/workflows/mac.yml`. It also runs on every push to `main`, as a
check, and keeps the zip on the run for two weeks.

## Layout

    Source/PCD/          the effect - plain C++, no JUCE
      Pcd.h/.cpp         the distortion, tone, feedback loop, and the pattern pushing them
      RebirthDist.h      ReBirth's distortion, ported from OpenRB-338; MzDebirth's DIST too (GPL v3)
      Oversampler.h      twice the rate and back, for the distortion
      Settings.h         the front panel, in panel units
    Source/              the JUCE plugin round it: parameters, look, editor
    Tests/PcdCheck.cpp   the engine's checks; gates the plugin build

## How it works

**The distortion** is ReBirth's, ported to C++ from OpenRB-338's decoding of it
(`Source/PCD/RebirthDist.h`):
- **SHAPE 0** is a hard clip. AMOUNT sets the gain into it and, up to 90, how low it clips.
- **SHAPE 1 to 127** picks one of 32 waveshaper curves, a sine bending into a straight line,
  further round the sine the higher it goes. ReBirth's input gain follows its level curve, and
  its output gain comes from a 5 × 5 grid over SHAPE and AMOUNT.

The tables are built exactly as ReBirth built them, and the checks hold MzPCD's level to
ReBirth's own unit run on the same sound.

It runs at twice the sample rate, with a 63-tap half-band filter going up and coming down, so
its harmonics don't fold back as aliases, as ReBirth's did at 44.1 kHz. The checks hold the
alias of a hard-driven 9.5 kHz sine's fifth harmonic below −40 dB. That filter delays the
sound by 31 samples. The plugin tells the host, and delays the dry side of MIX by the same, so
the two never comb.

**The level** is ReBirth's: the output gain its grid gives, and no more.

**The tone** is a two-pole low-pass after the distortion.

**The pattern.** Each step strikes MzPCF's envelope to that step's level. It rises in a third
of a millisecond and decays by DEC. Each push adds the envelope, times its amount, on top of
its knob:
- **drive:** in ReBirth's AMOUNT, moving smoothly where ReBirth's moved in whole steps;
- **tone:** in octaves;
- **feedback:** in loop gain.

The knobs themselves are smoothed over 10 ms, so automating them doesn't zip.

## Licence

Created by Simon Moscrop. Free software under the GNU AGPL v3; see [LICENSE](LICENSE).

`Source/PCD/RebirthDist.h` is a port of OpenRB-338's distortion, copyright (C) 2026 the
OpenRB-338 authors, under the GNU GPL v3, which section 13 of each licence lets it be
combined with.

ALG SOFTWARE® is a registered trademark of Simon Moscrop.
