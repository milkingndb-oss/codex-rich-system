# Scene Priority And Keyframe Plan

Companion file: `IMAGE_SCENE_BIBLE.csv`

Purpose: decide which image beats deserve the most attention, regeneration, and continuity checking.

## Scene Bible Overview

- Total beats: 3,082
- Duration: approximately 2 hours, 56 minutes, 34 seconds
- Dominant beat type: `narrative_character_beat`
- High-risk beat types: `reaction_closeup`, `dialogue_two_shot`, `system_ui`, `phone_or_screen_insert`, `restrained_romantic_closeup`

## Priority Tiers

| Tier | Use For | Generation Attention |
| --- | --- | --- |
| P1 Hero Keyframes | first appearance of major characters, major reversals, system awakenings, romance milestones, business wins, public humiliations, boss/patriarch confrontations | Generate multiple variants, inspect carefully, use as continuity references |
| P2 Continuity Anchors | first scene in a new location, wardrobe phase change, important prop reveal, relationship state change | Generate at least one strong clean version, save as reference |
| P3 Standard Beats | regular narration character beats and dialogue support | Use standard prompt pipeline |
| P4 Transitional Inserts | simple objects, environment-only beats, short 2-second connective lines | Generate efficiently, prioritize readability and transition space |

## Priority By Visual Role

| `visual_role` | Default Priority | Notes |
| --- | --- | --- |
| `system_ui` | P1/P2 | UI style must stay consistent; green/blue light spill matters. |
| `restrained_romantic_closeup` | P1/P2 | High continuity and safety risk; inspect faces/hands carefully. |
| `dialogue_two_shot` | P2 | Relationship blocking must be clear. |
| `reaction_closeup` | P2 | Face consistency is critical. |
| `phone_or_screen_insert` | P2/P3 | Avoid unreadable text and hand errors. |
| `object_insert` | P3/P4 | Prop must be clear; partial human context helps. |
| `location_action` | P2 | Use as location anchor when entering a new place. |
| `crowd_reaction` | P2/P3 | Main subject should not vanish into crowd. |
| `action_frame` | P1/P2 | Anatomy and motion clarity matter. |
| `narrative_character_beat` | P3, upgrade to P1/P2 when story-important | Most common beat; vary composition. |

## Hero Keyframe Categories

Create and save especially strong reference images for:

- Jaden poor in Cloud Bridge.
- Jaden injured in his small apartment with first green system UI.
- Jaden at Sky High University fountain near Camellia.
- Sophia/Royce public betrayal or humiliation beat.
- Jaden buying the apartment building from Collins.
- Monarch Cafe turning-point or crowd-pressure beat.
- Jaden in Zintec chairman/business power framing.
- Wayne/Kingsley strategic confrontation.
- Gregory Kingsley patriarch threat frame.
- Camellia under Frost family pressure.
- Jaden and Camellia restrained romantic milestone.
- Jaden and Tammy domestic warmth contrast.

## First Ten Minutes Rule

The first ten minutes need denser visual variety because the viewer is deciding whether to stay.

- Treat the opening wealth-gap shots as P1/P2.
- Use clear Jaden identity from the beginning.
- Show luxury city contrast, worn shoes, delivery bag, humiliation, injury, and system glow distinctly.
- Avoid repeated generic city shots.
- Make system awakening visually unforgettable but still consistent with the rest of the series.

## Long Middle Section Rule

The middle contains many business, cafe, and relationship beats.

- Use location anchor frames whenever moving between Monarch Cafe, Zintec, Wayne, Kingsley, Frost, and Jaden's spaces.
- Use wardrobe phase as the main way to show Jaden's progress.
- Use props to prevent repetitive talking-head scenes: tablets, folders, cups, keys, phones, prototype car, contracts.
- For repeated Jaden solo beats, vary camera height, foreground blur, hand action, and environment interaction.

## Late Section Rule

Late romance and family-pressure beats need extra continuity control.

- Confirm exact location before generation, especially if the CSV jumps between Frost Mansion and Jaden's Small Apartment.
- Keep romantic scenes non-explicit and emotionally framed.
- Use Camellia's aristocratic wardrobe and guarded softness.
- Use warm/cool private lighting, not bright casual apartment lighting unless the scene truly moves location.

## Keyframe Review Sheet

| Scene ID | Priority | Reason | Approved Reference? | Notes |
| --- | --- | --- | --- |
|  | P1 |  |  |  |
|  | P2 |  |  |  |
|  | P3 |  |  |  |
|  | P4 |  |  |  |

