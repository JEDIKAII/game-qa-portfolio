# Russian localization review

[Project overview](README.md) · [Gameplay index](gameplay.md)

Each entry links to one original screenshot. The Russian replacements are suggestions. For artwork, the first check is whether the asset is covered by the localization plan.

## RU-01 · Controls display internal keys

**Settings > Controls > Interaction**

The actions bound to E and Enter display resource keys in the Russian menu. A player cannot tell what either binding does from its label.

| On screen | Suggested Russian copy |
|---|---|
| [STR_ACTIVATE] | Взаимодействовать |
| [STR_CONTINUE_SKIP] | Продолжить / Пропустить |

**Retest** — Check both labels after reopening Controls. No bracketed key should be visible.

<details>
<summary>View RU-01 screenshot</summary>

![Controls display internal keys](screenshots/ru-01-controls.webp)

</details>

## RU-02 · Map guide remains in English

**Map table > Illustrated guide**

The prompt at the bottom is in Russian. The title and section captions on the same screen are in English.

| On screen | Suggested Russian copy |
|---|---|
| TACTICAL MAP | ТАКТИЧЕСКАЯ КАРТА |
| Delete Markers | Удаление меток |
| Corrections | Поправки |

**Retest** — If the guide is in scope, verify that Russian captions match the interface and fit the printed layout.

<details>
<summary>View RU-02 screenshot</summary>

![Map guide remains in English](screenshots/ru-02-map-guide.webp)

</details>

## RU-03 · Coffee station mixes languages

**Coffee station > Counter and tray**

The prompt is in Russian, but the two placement labels remain in English.

| On screen | Suggested Russian copy |
|---|---|
| Coffee Can Slot | Место для банки кофе |
| Cup Slot | Место для чашки |

**Retest** — Check both labels from the normal interaction distance, including line breaks on the smaller tray.

<details>
<summary>View RU-03 screenshot</summary>

![Coffee station mixes languages](screenshots/ru-03-coffee.webp)

</details>

## RU-04 · English nouns interrupt Russian sentences

**Typewriter > Mission results**

The highlighted warning contains “Hospital”. The first line also contains “Target#1”. A direct substitution for “Target” would leave the Russian verb in the wrong gender.

| On screen | Suggested Russian copy |
|---|---|
| Дружественный Hospital уничтожен. | Госпиталь союзников уничтожен. |
| Target#1 уничтожен. | Цель № 1 уничтожена. |

**Retest** — Check the complete sentences. Preserve the dynamic number and use feminine agreement with «цель».

<details>
<summary>View RU-04 screenshot</summary>

![English nouns interrupt Russian sentences](screenshots/ru-04-messages.webp)

</details>

## RU-05 · Map legend has an English heading

**Map > Icon legend**

The heading reads “MAP ICON KEYS” above Russian labels such as «Союзник» and «Противник».

| On screen | Suggested Russian copy |
|---|---|
| MAP ICON KEYS | УСЛОВНЫЕ ОБОЗНАЧЕНИЯ |

**Retest** — Open the legend in Russian and check that the full heading fits above the divider.

<details>
<summary>View RU-05 screenshot</summary>

![Map legend has an English heading](screenshots/ru-05-legend.webp)

</details>

## RU-06 · Recruit poster remains in English

**Engraving Registry > Recruit poster**

The clipboard includes Russian text, while the central poster is in English. The intended language coverage of supporter artwork is unconfirmed.

| On screen | Suggested Russian copy |
|---|---|
| ENGRAVING REGISTRY | РЕЕСТР ИМЁН |
| RECRUIT TIER SPONSORS | СПОНСОРЫ УРОВНЯ «РЕКРУТ» |

**Retest** — Confirm whether this poster is included in localization. If so, review the body copy as well as the headings below.

<details>
<summary>View RU-06 screenshot</summary>

![Recruit poster remains in English](screenshots/ru-06-recruit.webp)

</details>

## RU-07 · Missing space in the rest message

**Typewriter > Lower paragraph**

The preposition «в» runs into the underlined word «кровать». Look below the yellow highlight, in the sentence beginning with «Отправляйтесь».

| On screen | Suggested Russian copy |
|---|---|
| Отправляйтесь вкровать и отдохните. | Отправляйтесь в кровать и отдохните. |

**Retest** — Verify a single space before the underlined noun and check that the underline still aligns with it.

<details>
<summary>View RU-07 screenshot</summary>

![Missing space in the rest message](screenshots/ru-07-spacing.webp)

</details>
