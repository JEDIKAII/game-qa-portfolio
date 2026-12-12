# Game QA Portfolio — NullRecast

I test PC games on a low-spec laptop with integrated graphics. I explore movement boundaries, investigate launch failures, and review Russian translations in context.

## Projects

| Project | What I tested | Reports |
| --- | --- | --- |
| [Iron Nest Demo](iron-nest/README.md) | Player movement, collision, and Russian UI text | [20 video timestamps](iron-nest/gameplay.md) · [7 localization reports](iron-nest/localization.md) |
| [CityZen Playtest](cityzen/README.md) | A launch failure that blocked access to the game on my laptop | [Reproduction steps and error log](cityzen/README.md#steps-to-reproduce) |

## Testing Skills

- **Exploratory and edge case testing** — Check where players can walk or climb and whether they can get back out.
- **Compatibility testing** — Compare launch options on the same hardware and record how each attempt ends.
- **Russian localization QA** — Identify untranslated text, exposed resource keys, and typos. Suggest corrections alongside screenshots.
- **Bug reporting** — Document player impact, reproduction steps, and evidence for retesting.

## Test Environment

| Component | Primary setup |
| --- | --- |
| Device | Lenovo laptop |
| OS | Windows 10 / 11 |
| CPU | Intel Core i3-1005G1 @ 1.20 GHz |
| GPU | Intel UHD Graphics (integrated) |
| RAM | 8 GB DDR4 (3200 MT/s) |
| Storage | 512 GB NVMe SSD |

## Evidence

- **Iron Nest gameplay** — [Watch the full recording (3:41)](https://youtu.be/c04DSVrqO_Q) or [jump to the blocked return route (1:59)](https://youtu.be/c04DSVrqO_Q?t=119s).
- **Iron Nest localization** — [See the internal keys shown in the Russian controls menu](iron-nest/screenshots/ru-01-controls.webp).
- **CityZen launch** — [View the error message and screenshot from the DirectX 11 test](cityzen/README.md#directx-11-evidence).
