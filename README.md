<div align="center">

# QuranGest — Hands-free Quran Reader

**Mobile UI/UX design · Gesture, voice and touch control**

![QuranGest cover](cover.jpg)

</div>

## Overview

QuranGest is a Quran reading and listening app designed to be used **without touching the screen**. Readers can turn pages, play recitations and navigate the app with **hand gestures** (through the camera), **spoken commands** in Arabic and English, or ordinary **touch**. Each of the three works on its own, so the reader can always fall back on another one.

This is the final UI design (v2) for my senior graduation project (SGP-II).

| | |
|---|---|
| **Role** | UI/UX Designer |
| **Platform** | Mobile (iOS / Android, RTL-first) |
| **Tools** | Figma |
| **Scope** | User flows, 8 key screens, light & dark themes, design system |

## The problem

Reading the Mushaf on a phone usually means touching the screen to turn pages and control audio. That gets in the way when your hands are busy or wet (for example after wudu), when you are holding something, or when touching a screen is hard because of a motor impairment.

## Design principles

- **Hands-free first.** Every action has a gesture or a spoken command.
- **Always a backup.** Touch, voice and gesture can each do everything.
- **See it and hear it.** Each action shows an on-screen (HUD) message and plays a sound.
- **Calm and legible.** Large Mushaf text, at least 4.5:1 contrast, right-to-left first.

## Screens

| Welcome & permissions | Home | Reader · gesture HUD | Reader · voice (dark) |
|:---:|:---:|:---:|:---:|
| ![](screens/01-welcome.png) | ![](screens/02-home.png) | ![](screens/03-reader-gesture.png) | ![](screens/04-reader-voice-dark.png) |

| Gesture guide | Camera denied state | Prayer times | Settings & accessibility |
|:---:|:---:|:---:|:---:|
| ![](screens/05-gesture-guide.png) | ![](screens/06-camera-denied.png) | ![](screens/07-prayer-times.png) | ![](screens/08-settings.png) |

### Key design decisions

- **Privacy-first onboarding.** Camera, microphone and location are each marked *optional*. The welcome screen tells users that video is processed on the device and is never recorded or uploaded, and a "Use touch only" option is always available.
- **Gesture HUD.** When a gesture is recognised, a small pill at the bottom of the reader names it and its action (for example, *Swipe right → Next page*), so users can tell the app understood them.
- **Voice panel.** A listening sheet shows the transcribed command in Arabic or English, confirms the action, and suggests other commands the user can say.
- **Graceful failure.** If camera permission is denied, the app doesn't stop working. It explains how to turn the camera on and keeps voice and touch active.
- **13 remappable gestures.** The gesture guide lists each gesture with how to do it and what it does. Every gesture can be remapped or switched off.
- **Accessibility settings.** Users can adjust gesture sensitivity and hold time, turn on audio confirmation and a mirrored camera preview, use dual-language voice, and switch between Light, Dark and Auto themes in Arabic, English, French or Urdu.

## Design system

![QuranGest design system](design-system.png)

- **Colour tokens** for light and dark themes (primary green `#0B5D4B`, gold accent `#C8962E`, warm Mushaf paper `#FFFDF6`)
- **Typography:** Manrope for the interface, Amiri Quran for Mushaf text
- **Components:** buttons, chips, toggles, gesture cards
- **Gesture icon set:** 13 gestures

## Figma

The design file is available on request.

---

<sub>Designed by **Lual Maror** · UI/UX Designer</sub>
