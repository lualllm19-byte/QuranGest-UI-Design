<div align="center">

# QuranGest — Hands-free Quran Reader

**Mobile UI/UX design · Gesture, voice and touch control**

[![Live app](https://img.shields.io/badge/Live_app-Try_QuranGest-0B5D4B?style=for-the-badge)](https://qurangestweb-3.onrender.com/)
[![Source code](https://img.shields.io/badge/Source_code-GitHub-181717?style=for-the-badge&logo=github)](https://github.com/Islamic-University-final-project/QuranGestWeb-3)
[![Figma](https://img.shields.io/badge/Design-Figma-F24E1E?style=for-the-badge&logo=figma&logoColor=white)](https://www.figma.com/design/t0w0NW956qmC4UjgJ3TBqO/QuranGest-UI-Design-v2--SGP-II-Final-)

![QuranGest cover](cover.jpg)

</div>

## Overview

QuranGest is a Quran reading and listening app designed to be used **without touching the screen**. Readers can turn pages, play recitations and navigate the app with **hand gestures** (through the camera), **spoken commands** in Arabic and English, or ordinary **touch**. Each of the three works on its own, so the reader can always fall back on another one.

This is the final UI design (v2) for our graduation project (Graduation Project II) at the Faculty of Computer and Information Systems, Islamic University of Madinah. **The app is live:** [qurangestweb-3.onrender.com](https://qurangestweb-3.onrender.com/). The first load can take up to a minute while the server wakes up.

| | |
|---|---|
| **My role** | UI/UX design (Figma) and development |
| **Team** | Lual Maror, Samer Alghamdi, Ahmadou Dandi · Supervisor: Dr. Benaida |
| **Platform** | Installable, offline-capable web app (PWA), mobile-first and RTL-first |
| **Design tools** | Figma (design system and screens), Lucidchart (architecture and flow diagrams) |
| **Tech stack** | Python (Flask, gunicorn), JavaScript (ES modules), MediaPipe, Web Speech API |
| **Quality** | 47 JavaScript and 59 Python tests pass · 24 of 24 gesture end-to-end checks pass |

## The problem

Touch-only Quran apps are hard to use for many people: readers who are blind or have low vision, people with tremors or arthritis, people whose hands are busy, and people sharing one screen in a mosque.

## How it works

1. The camera and microphone feed recognition that runs **on the device** (MediaPipe hand and face landmarks, and Web Speech).
2. A rule-based engine and a command matrix turn gestures and speech into actions.
3. The reader responds with visual and audio feedback. **Video never leaves the device.**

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

## Links

- 🌐 **Live app:** https://qurangestweb-3.onrender.com/
- 💻 **Source code:** https://github.com/Islamic-University-final-project/QuranGestWeb-3
- 🎨 **Figma (design system and screens):** https://www.figma.com/design/t0w0NW956qmC4UjgJ3TBqO/QuranGest-UI-Design-v2--SGP-II-Final-

---

<sub>Designed by **Lual Maror** · UI/UX Designer</sub>
