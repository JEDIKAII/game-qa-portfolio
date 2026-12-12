# Iron Nest Demo · Exploratory QA and Russian localization

[Portfolio](../README.md) · [Watch the recording (03:41)](https://youtu.be/c04DSVrqO_Q) · [Gameplay index](gameplay.md) · [Russian LQA](localization.md)

I explored the interior on foot, checked how the game handled unusual paths and compared Russian labels across menus, objects and printed messages. The evidence covers 20 recorded moments and seven localization examples. Several clips show the same symptom in different places.

## Three findings to start with

| Evidence | Observation | Player impact |
|---|---|---|
| [01:59 · Pipes on the right](https://youtu.be/c04DSVrqO_Q?t=119s) | I could climb into the space behind the pipes but could not retrace my steps. | Getting back required dropping to the lower floor and climbing up again. |
| [02:53 · Engine](https://youtu.be/c04DSVrqO_Q?t=173s) | I could walk inside the engine model. | A solid-looking surface gives the player a misleading cue about where movement stops. |
| [RU-01 · Controls](screenshots/ru-01-controls.webp) | The menu displays internal keys next to E and Enter. | Russian players cannot tell what those bindings do from their labels. |

## Test setup

| Item | Configuration |
|---|---|
| Game | Iron Nest Demo, Russian interface |
| Hardware | Lenovo laptop, Intel Core i3-1005G1, Intel UHD Graphics, 8 GB DDR4, 512 GB NVMe SSD |
| Display | 1920 × 1080, Very Low preset, 100% render scale, 60° field of view |
| Method | Manual exploratory testing, recorded movement paths and screenshot-based language review |

## Retest plan

1. Replay each route in [the video index](gameplay.md) from both directions. Check whether a player can leave every reachable space.
2. Compare the [lamp animation](https://youtu.be/c04DSVrqO_Q?t=201s) from a second angle to distinguish an actual overlap from occlusion.
3. Reopen each [localized screen](localization.md) in Russian. Check the corrected strings in context, including line breaks, variable numbers and underlining.

The exact demo build and repeat counts were not recorded in this report. Questions about intended behavior are flagged for design review.
