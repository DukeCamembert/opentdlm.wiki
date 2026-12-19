# Improvements over the main game

Everything not listed here behaves as in the original. New menu lines are translated into the
game's six languages (English, French, German, Spanish, Italian and Portuguese).

## New settings

| Setting | Where | Choices | What it does |
|---------|-------|---------|--------------|
| Resolution | *Video Options* | The modes the monitor reports | Includes widescreen and ultrawide. The original offers 4:3 modes only. |
| Display Mode | *Video Options* | Windowed, **Borderless**, Fullscreen | Borderless is a centred window without borders, of the chosen size; at the monitor's resolution it covers the screen. Fullscreen is exclusive, in the monitor's mode of that size. |
| Controller Type | *Controller Options* | Keyboard, Gamepad, Wheel | Picks the device that drives, so a wheel resting off-centre or a drifting stick does not fight the keyboard. Each device keeps its own key map. |
| Sensitivity | *Calibrate Controller* | 0 to 100 | Shown in decimal instead of hexadecimal. Starts at the original's response and can also go lower. |
| Music Source | *Sound Options* | Audio CD, Folder, Media App | Audio CD works as in the original, with any music CD. Folder plays WAV, OGG, MP3 or FLAC files. Media App controls the player already running in Windows (tested with Spotify): *CD Track* skips the song and shows its title, and *Music Volume* sets the player's volume. |
| CD Drive | *Sound Options*, with *Audio CD* | Automatic, or a drive with audio tracks | Picks the drive the music CD is read from. |
| Pause Music | *Sound Options* | **On**, Off | The original keeps the music playing in the pause menu. |
| Channels | *Sound Options* | The original's choices, plus Unlimited | With Unlimited, no engine or effect is cut off on a full grid. |

Bold marks the default.

## Display

- **Wide screens.** The HUD is scaled by the screen height and anchored to the sides, so it keeps
  its proportions at any aspect ratio. The pit-stop view fills the screen.
- **Any frame rate.** List scrolling, sliding boxes and menu timers keep the original's pace at any
  frame rate. The original's arithmetic breaks above 1000 fps and needs a frame-rate cap; Open TDLM
  does not.

## Controllers

- **Gamepads.** DualShock 4 and Xbox controllers work in races, menus and the pause menu. On-screen
  hints show the buttons of the pad in use. Sticks and triggers are read as analogue axes, as the
  original does with an analogue device. Xbox controllers are supported in code but not tested on
  real hardware.
- **Steering wheels.** Read through DirectInput, with the original's force feedback effects and
  formula. They can be connected while the game is running.

## Sound

- **Commentary in every language.** The original installs the commentary of one language only and
  is silent after you switch language. The disc carries all six; `lm24-extract <disc or .iso>
  --commentary` copies them.

## Files and installation

- **Saves** are kept in `%LOCALAPPDATA%` instead of the game folder.
- **Installer.** Installs for the current Windows user without administrator rights. It finds an
  installed copy of the original, or copies the game from the disc or an `.iso` without mounting
  it. It checks for newer releases when it opens.
- **Videos.** The game's Indeo Video 5 videos, which Windows no longer decodes, play through a
  small LGPL build of FFmpeg shipped with each release.

## Car viewer

A separate viewer shows every car of the game on the track, drawn by the game's own renderer. It
has an on-screen interface, filters, previous/next car buttons, wheels and car effects, sky and
darkness settings, and an automatic orbit around the car. **H** hides the menus and **R** resets
the camera.
