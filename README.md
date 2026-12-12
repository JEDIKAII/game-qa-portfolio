# Game QA Portfolio — NullRecast

I test PC games on a low-spec laptop with integrated graphics. I investigate launch failures, explore where players can get stuck, and check Russian translations in context.

**[Browse all projects](https://github.com/NullRecast/game-qa-portfolio)** — Open any game folder to read its QA report.

## Selected work

| Project | Finding | Evidence |
| --- | --- | --- |
| [Iron Nest Demo](iron-nest/README.md) | I could climb behind a row of pipes, but getting back required dropping to the floor below. | [Watch at 1:59](https://youtu.be/c04DSVrqO_Q?t=119s) · [20 timestamps](iron-nest/gameplay.md) |
| Iron Nest Demo · Russian localization | The controls menu showed internal resource keys in place of two action labels. | [Screenshot](iron-nest/screenshots/ru-01-controls.webp) · [7 reports](iron-nest/localization.md) |
| [CityZen Playtest](cityzen/README.md) | The game exited silently on launch. A separate DirectX 11 test produced an error message. | [Reproduction steps](cityzen/README.md#steps-to-reproduce) · [Error log and screenshot](cityzen/README.md#directx-11-evidence) |

## Testing skills

- **Exploratory and edge case testing** — Check movement boundaries and try to leave each reachable area by the same route.
- **Compatibility testing** — Compare launch settings on the same hardware and record what changes.
- **Russian localization QA** — Review text in context and pair each suggested correction with a screenshot.
- **Bug reporting** — Document player impact, reproduction steps, and what to check after a fix.

## Test environment

| Component | Primary setup |
| --- | --- |
| Device | Lenovo laptop |
| OS | Windows 10 / 11 |
| CPU | Intel Core i3-1005G1 @ 1.20 GHz |
| GPU | Intel UHD Graphics (integrated) |
| RAM | 8 GB DDR4 (3200 MT/s) |
| Storage | 512 GB NVMe SSD |
