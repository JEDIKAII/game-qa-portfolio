# Gameplay evidence · Iron Nest Demo

[Project overview](README.md) · [Full video](https://youtu.be/c04DSVrqO_Q) · [Russian localization](localization.md)

Each link starts at the beginning of an example. The ten groups below organize related symptoms for retesting. The number of independent causes is unknown.

| Time | Group | Observation |
|---|---|---|
| [00:00](https://youtu.be/c04DSVrqO_Q?t=0s) | G-01 · State feedback | A shot occurs while the panel indicators still appear unconfirmed. |
| [00:13](https://youtu.be/c04DSVrqO_Q?t=13s) | G-02 · Game state | Iron Nest appears to remain operational with the engine off. Is this intended in the demo? |
| [00:27](https://youtu.be/c04DSVrqO_Q?t=27s) | G-03 · Traversal | The player can walk along the curved track on the right. Is this area meant to be accessible? |
| [00:47](https://youtu.be/c04DSVrqO_Q?t=47s) | G-03 · Traversal | The player can walk along the curved track on the left. Is this area meant to be accessible? |
| [01:01](https://youtu.be/c04DSVrqO_Q?t=61s) | G-04 · Unsupported movement | The player appears to walk in mid-air at the first location. |
| [01:09](https://youtu.be/c04DSVrqO_Q?t=69s) | G-04 · Unsupported movement | The player appears to walk in mid-air at a second location. |
| [01:20](https://youtu.be/c04DSVrqO_Q?t=80s) | G-05 · Collision | The player appears to pass through the wall near the pipes. |
| [01:24](https://youtu.be/c04DSVrqO_Q?t=84s) | G-05 · Collision | The player can walk through the black metal column and the adjacent equipment table. |
| [01:38](https://youtu.be/c04DSVrqO_Q?t=98s) | G-05 · Collision | The player can move through the lamp hanging above the map table. |
| [01:42](https://youtu.be/c04DSVrqO_Q?t=102s) | G-05 · Collision | The player can pass through the pipes next to the map table. |
| [01:50](https://youtu.be/c04DSVrqO_Q?t=110s) | G-05 · Collision | The player can pass through the pipe opposite the map table. |
| [01:59](https://youtu.be/c04DSVrqO_Q?t=119s) | G-06 · Traversal | I could not return over the pipes on the right. I had to drop to the lower floor and climb back up. |
| [02:09](https://youtu.be/c04DSVrqO_Q?t=129s) | G-04 · Unsupported movement | The player appears to walk in mid-air behind the pipes. |
| [02:20](https://youtu.be/c04DSVrqO_Q?t=140s) | G-05 · Collision | The player can move partway into the pipes along the wall. The wall itself still blocks movement. |
| [02:29](https://youtu.be/c04DSVrqO_Q?t=149s) | G-07 · Collision | The player can enter solid-looking geometry beneath the left gun in the game. |
| [02:47](https://youtu.be/c04DSVrqO_Q?t=167s) | G-07 · Collision | The player can enter solid-looking geometry beneath the right gun in the game. |
| [02:53](https://youtu.be/c04DSVrqO_Q?t=173s) | G-08 · Collision | The player can enter the engine model and walk around inside it. |
| [03:11](https://youtu.be/c04DSVrqO_Q?t=191s) | G-05 · Collision | The player can pass through the main typewriter. |
| [03:21](https://youtu.be/c04DSVrqO_Q?t=201s) | G-09 · Animation | The mounted lamp appears to clip into the adjacent model during the animation. |
| [03:29](https://youtu.be/c04DSVrqO_Q?t=209s) | G-10 · Map UI | The pencil cursor stays visible and the map cell coordinates keep changing during the post-shot camera animation. |

## G-01 · Panel feedback

[00:00](https://youtu.be/c04DSVrqO_Q?t=0s) Panel indicators

The panel appears unconfirmed when the shot animation starts. The recording establishes the visible state only.

**Retest** — Confirm whether the panel should show a different state. Compare the display with the intended UI behavior.

## G-02 · Engine-off state

[00:13](https://youtu.be/c04DSVrqO_Q?t=13s) Engine off

The demo appears to continue operating with the engine off. The specific functions and prior inputs need confirmation.

**Retest** — Record which functions remain available and compare them with the intended engine-off state.

## G-03 · Access to curved tracks

[00:27](https://youtu.be/c04DSVrqO_Q?t=27s) Right track · [00:47](https://youtu.be/c04DSVrqO_Q?t=47s) Left track

Walk along the curved surfaces on the right and left. The player can enter both paths.

**Retest** — Confirm whether these paths belong to the playable area. If accessible, check for a way back on both sides.

## G-04 · Walking in mid-air

[01:01](https://youtu.be/c04DSVrqO_Q?t=61s) First location · [01:09](https://youtu.be/c04DSVrqO_Q?t=69s) Second location · [02:09](https://youtu.be/c04DSVrqO_Q?t=129s) Behind the pipes

Follow the three recorded routes, including the area behind the pipes. At each location the player appears to move without visible support.

**Retest** — Compare the player position with the visible floor. Verify that every supported position corresponds to a surface.

## G-05 · Solid objects allow passage

[01:20](https://youtu.be/c04DSVrqO_Q?t=80s) Wall near the pipes · [01:24](https://youtu.be/c04DSVrqO_Q?t=84s) Black column and equipment table · [01:38](https://youtu.be/c04DSVrqO_Q?t=98s) Hanging lamp · [01:42](https://youtu.be/c04DSVrqO_Q?t=102s) Pipes beside the map table · [01:50](https://youtu.be/c04DSVrqO_Q?t=110s) Pipe opposite the map table · [02:20](https://youtu.be/c04DSVrqO_Q?t=140s) Pipes along the wall · [03:11](https://youtu.be/c04DSVrqO_Q?t=191s) Main typewriter

Walk into the surfaces at the linked locations. At 02:20 the player enters the pipes only partway before the wall stops movement.

**Retest** — Check each object individually. Distinguish the camera entering the model from the player crossing its boundary.

## G-06 · No direct return from behind the pipes

[01:59](https://youtu.be/c04DSVrqO_Q?t=119s) Return route

Climb over the pipes on the right, turn around and try to return. I had to drop to the floor below and climb back up.

**Retest** — Verify that the space either has a reachable exit or cannot be entered. The lower route allowed play to continue.

## G-07 · Geometry beneath the two models

[02:29](https://youtu.be/c04DSVrqO_Q?t=149s) Left side · [02:47](https://youtu.be/c04DSVrqO_Q?t=167s) Right side

Compare the matching left and right routes. On both sides the player appears to enter a visible surface.

**Retest** — Check both sides independently and confirm whether the surfaces are meant to be traversable.

## G-08 · Walking inside the engine

[02:53](https://youtu.be/c04DSVrqO_Q?t=173s) Engine model

Approach the casing from the recorded side, walk into it and continue moving. The player can move around inside the model.

**Retest** — Check that the casing blocks entry along the recorded path and that nearby walkways remain usable.

## G-09 · Moving lamp overlaps adjacent geometry

[03:21](https://youtu.be/c04DSVrqO_Q?t=201s) Moving lamp

Watch the lamp housing where it meets the adjacent model during the animation. Part of the housing appears to enter the surface.

**Retest** — Use a second viewpoint to check the overlap throughout the animation.

## G-10 · Map cursor during camera animation

[03:29](https://youtu.be/c04DSVrqO_Q?t=209s) Map overlay

Leave the cursor over the map as the camera animation begins. The pencil remains visible and the cell readout keeps changing.

**Retest** — Compare with the cursor positioned away from the map. Confirm whether hover feedback should remain active during the sequence.
