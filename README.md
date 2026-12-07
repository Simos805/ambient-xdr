# Ambient XDR

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="AmbientXDR-Dark.png">
  <img src="AmbientXDR-Light.png" alt="Ambient XDR icon" width="128">
</picture>

Ambient-light automatic brightness for a MacBook's built-in XDR display when
using **BetterDisplay Direct XDR Upscaling**. It learns your brightness
adjustments and can also switch macOS between light and dark appearance using
the ambient light sensor of the primary display.

**Current release: 1.15 · Apple Silicon · macOS 26.3 or later**

[Download Ambient XDR 1.15](https://github.com/Simos805/ambient-xdr/releases/tag/v1.15)

## Screenshot

<img src="ambient-xdr-screenshot.png" alt="Ambient XDR settings in English" width="420">

## Features

- Adjusts Direct XDR brightness as ambient light changes, with fractional smooth
  transitions and a deadband to avoid repeated tiny corrections.
- Remembers manual brightness adjustments for similar lighting, including a
  quick screen-off/sleep immediately after an adjustment.
- Rechecks light promptly after display wake, using a faster smooth brightness
  transition rather than waiting through the ordinary adjustment interval.
- Separate **System / Sensor** light/dark appearance mode, with an adjustable
  threshold, stability delay and hysteresis.
- Native Control Center pause/resume toggle for automatic brightness.
- Optional quiet login startup; hide the menu bar icon and reopen the app to
  show settings. No Dock icon is required.
- Native layered Liquid Glass icon with light/dark variants.
- 12 languages, including separate Portuguese variants for Portugal and Brazil.

## Installation and setup

1. Download the DMG from Releases, open it and drag **Ambient XDR** to Applications.
2. Install and open BetterDisplay Pro separately. Enable **CLI access and notification-
   based integration** in its integration settings.
3. Enable **Direct XDR Upscaling** for the built-in XDR display. This workflow
   uses native macOS brightness at 100%, with native automatic brightness off,
   while BetterDisplay controls Direct XDR brightness.
4. Open Ambient XDR and enable automatic brightness. Adjust the limit and your
   preferred brightness as needed.

BetterDisplay is required and is not included. External display brightness is
not controlled by this app. Automatic Light/Dark Mode can still use the ambient light sensor of a supported external display through BetterDisplay. This was tested on the Apple Studio Display XDR.

The app is ad-hoc signed and has not been notarized by Apple. macOS may block it on first launch. See [Apple's opening guidance](https://support.apple.com/en-us/102445).

## How the controls behave

The header switch and Control Center tile pause **brightness**, independently of
the appearance setting. A highlighted pause tile means automatic brightness is
paused. Manual brightness changes are held and learned; **Resume now** resumes
ambient control without erasing saved preferences.

For appearance, **System** delegates to native macOS automatic appearance.
**Sensor** reads the primary display's ambient light, switching dark below your
threshold and light above a higher threshold after the selected delay. Display
wake bypasses that normal delay once fresh readings are available. An orderly
quit returns appearance control to native macOS Auto after the app has taken
control. Other appearance-changing apps should not run alongside Sensor mode.

The app uses passive sleep/wake notifications. It does not schedule wakes,
request power-on events or prevent system sleep. Polling stops when it is not
needed. A paused brightness controller may still update a visible settings
preview, and the independent appearance controller runs if Sensor mode is on.

## Languages

English, Greek, German, French, Spanish, Italian, Portuguese (Portugal and Brazil),
Dutch, Polish, Russian, Japanese and Simplified Chinese. The app follows the
preferred supported macOS language and falls back to English. A per-app override
can be selected in **System Settings → General → Language & Region → Applications**.
Translations include settings, accessibility labels, errors and Control Center.

## Compatibility and privacy

- Apple Silicon only in this release; Intel builds are not provided.
- Appearance changes use private macOS APIs resolved at runtime. Future macOS
  updates can change behavior; a missing API is reported rather than assumed.
- The MacBook ALS prefers a direct powered IORegistry reading; BetterDisplay
  supplies external readings and built-in fallback. Missing external readings
  never silently select the laptop sensor instead.
- The app can request an appearance change while the session is locked, but
  macOS may defer the visible redraw until unlocking. FileVault/pre-login
  screens are outside the logged-in app's session.
- Settings and learned preferences stay locally in
  `local.ambientxdr.AmbientXDR`. The app has no analytics or cloud account.

## Downloads and feedback

This repository distributes the application binaries and documentation. Source
code is not published here. Download the DMG from Releases. For questions or
compatibility reports, open an issue with the app version, macOS version and
display model.
