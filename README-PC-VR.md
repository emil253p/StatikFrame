# Statik on PC VR

Start **Play Statik VR.bat** at the repository or PC package root. Its Windows
settings window follows AstroQuest's layout, adapted exclusively for Statik.

## Headset setup

For a Quest, connect Virtual Desktop to this PC and use VDXR as its OpenXR
runtime. For an Index or another SteamVR headset, start SteamVR and select it as
your OpenXR runtime. Other PC OpenXR runtimes use the same path. The launcher
does not change system/runtime settings. There is no standalone Quest app.

Statik's rendering cadence is game-controlled. A desktop startup check is not
physical-headset verification.

Connect your DualSense/DualShock to the PC itself, not the headset, so the
emulator receives its motion sensors and touchpad. Disable Steam Input for any
Steam shortcut. Where supported, Virtual Desktop can forward hand tracking to
place the gamepad; without tracked position, shared VR code provides a fixed
position. VR-controller replacement, positional tracking, recenter shortcuts
and puzzle interactions still need verification in Statik.

Steam Frame controllers get their own bindings on SteamVR: right A ✕, B ○,
X □, Y △ (B and Y together blow), the left D-pad is the D-pad, View or Menu is
OPTIONS, bumpers and grips are L1/R1, triggers L2/R2. As with other controllers,
the right stick is both the PS4 right stick and a finger on the touchpad
(`right_stick=stick` or `touchpad` for just one), and pressing it presses the pad.

## Game

Use the CUSA06929 European **base game**: its extracted `eboot.bin`, its folder,
or a compatible unencrypted `.pkg`. Other games/regions and update-only packages
are rejected. PkgTool is required only for package extraction; `.iso` files are
not supported by the launcher.

If no game is found, the launcher shows **Where is the game?** Choose **Show
where it is...** to select `eboot.bin` or a `.pkg`, or place your copy in the
`games` folder and choose **Look again**. Once a game is found, this setup window
is skipped on subsequent starts, following AstroQuest's flow.

The extractor uses a separate temporary folder and validates the game's metadata
before installation. It never overwrites an existing installation. Failure or
cancellation retains partial files/logs, and the original package is kept. Keep
installation paths short.

## Launcher settings

- **Console language**: Windows' language or a selected console language.
  Availability depends on your copy of the game.
- **Field of view**: 70–120 percent (110 by default; over 100 is wider than
  PSVR's own, spreading the same pixels a little thinner). `fov_of=headset` uses the headset's reported view. Test eye alignment.
- **Desktop view**: stereo, single-eye spectator or combined-eye spectator,
  optionally cropping top/bottom to fill the window.
- **PS4 Pro mode**: on by default. Statik renders each eye at 1728×1944, as on
  a PS4 Pro, instead of 1392×1566. Untick to run it as on a base PS4.
- **Frame rate**: 90 fps by default, or 120 fps: Statik's own native modes.
  60 fps is as on PlayStation VR. Set the headset to 90 Hz for 90 fps, and to
  120 Hz for 60 fps and 120 fps (in Virtual Desktop, its frame rate setting).
  For 90 fps and 120 fps the launcher writes `deadlock\saved\config\ps4\engine.ini`
  in the game's folder; choosing 60 fps removes it. 120 fps needs a fast PC.
- **Show this window at every start**: untick to skip the menu next time.

- **Sharpness**: the game's own, or 200% to 260% in steps of 20% (260% is the
  default and the most: at 280% the game runs out of the console's memory
  entering some levels, and giving it more does not help). Statik's PSVR settings draw each eye at a percentage of the 960×1080
  panel: 145% on a base PS4, 180% on a PS4 Pro. 260% is 2496×2808 an eye in Pro
  mode. The launcher writes it to
  the same `engine.ini` (`bOverrideScreenPercentage`, `ScreenPercentage`,
  `ScreenPercentageNeo`). The emulator log states the size the game actually
  draws (`The title's first picture handed to the headset`).
- **Hold the box with both motion controllers**: on by default. With both
  controllers tracked, the game's controller is halfway between them; raising or
  pushing one hand tilts and turns it like a steering wheel, and tipping both
  wrists tips it. With one controller untracked, or the hands together or far
  apart, the chosen hand holds it alone (`two_hands=0` always does).
  `box_depth` (default 8) sets how many centimetres the box sits towards you from
  the controllers, so the hands are inside it and it turns about them rather
  than about its opening; 0 puts it at the controllers' tips. With the hands
  close together the box's tilt and turn come from the wrists rather than the
  line between the hands, which would swing fast; `box_steady=10,30` (cm) is
  where it is the wrists alone and where it is the line alone.
  A tracking blink of under a quarter of a second keeps the box where both hands
  held it. While both hands hold it, the grip + right-stick flick does not turn
  the view (holding the box squeezes both grips).

Upstream's resolution and frame-rate controls patched Astro Bot and cannot
override Statik. Old `fps`, `dynamic`, `pace` and `real_time` settings are not
applied.

Defaults are in `pc-vr/settings.txt`; your choices and game path are saved in
ignored `pc-vr/settings.local.txt`, leaving the tracked template unchanged.
Advanced shared tracking/sharpening/pause settings are in that template.
`headset=0` provides desktop preview with synthetic tracking, not a headset test.

## Saves and testing

The playable emulator is `pc-vr/shadps4.exe`; its profile, logs and caches are
under `pc-vr/user`, with saves under `user/home`. Updating the executable preserves
the profile. Used play folders contain private data: do not upload them as a
release package.

Most levels have been tested, but not all. The current build has passed a headset
play test; full-game completion and broad hardware compatibility remain unverified.

When testing your setup, check stereo depth/eye alignment, head and controller
tracking, recentering, pause/menu overlays and effects in both eyes, sound, a
level transition, save/load and normal exit. Logs are in `pc-vr/user/log`; check
for private paths before sharing them, and never include games, modules or saves.
