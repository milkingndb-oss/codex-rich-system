# Prompt Template System

Companion files: `IMAGE_SCENE_BIBLE.csv`, `VIDEO_PHOTO_STYLE_BIBLE.md`, `CHARACTER_BIBLE.md`, `LOCATION_BIBLE.md`

Purpose: convert each scene row into consistent image-generation prompts.

## Standard Scene Prompt Formula

```text
[Primary subject and action from scene row].
Characters: [character prompt anchors from CHARACTER_BIBLE.md].
Location: [location prompt anchor from LOCATION_BIBLE.md].
Narration beat: "[narration_chunk]".
Camera: [camera] with [transition_hint] composition.
Continuity: [wardrobe phase, relationship/blocking note, required props, injury/emotional state].
Style: cinematic anime/manhwa still, high-detail digital painting, 16:9 widescreen, dramatic warm/cool lighting, shallow depth of field, glossy eyes, sharp hair strands, painterly skin, atmospheric bloom, rich shadows, premium dark urban fantasy mood.
[UI line if ui_color is green or blue].
Negative prompt: [global negative plus scene-type negatives].
```

## Minimal Prompt Formula

Use for fast generation when the CSV row already has a strong `single_image_prompt`:

```text
[single_image_prompt]
Continuity additions: [wardrobe phase], [relationship/blocking rule], [required prop], [lighting rule].
Negative prompt: [global negative prompt].
```

## Character Anchor Insertion

When `characters` names a character, add the matching prompt anchor from `CHARACTER_BIBLE.md`.

Example:

```text
Jaden Cole, young adult man with messy black hair, sharp dark eyes, lean athletic build, calm intense expression, black luxury outfit, expensive watch
```

If the row says `environment / object only`, do not force a full character into frame. Use:

```text
environmental story beat with symbolic object, partial reflection, hand silhouette, or empty space shaped by the character's recent presence
```

## Location Anchor Insertion

Use the exact location name from the row, then add the location prompt anchor from `LOCATION_BIBLE.md`.

Example:

```text
Cloud Bridge, futuristic luxury city with towering glass skyscrapers, hologram ads, supercars, wet reflective streets, blue neon skyline and amber window lights
```

## UI Rules

If `ui_color=green`:

```text
floating translucent neon green holographic system panel, thin glass border, scanline texture, clean icons, soft green light spilling onto face, hands, and nearby surfaces, minimal readable text
```

If `ui_color=blue`:

```text
floating translucent electric blue/cyan holographic analysis panel, premium glass interface, progress bars and clean icons, soft blue light spill on face and clothing, minimal readable text
```

If `ui_color=none`, do not add a system UI panel.

## Visual Role Prompt Additions

| `visual_role` | Add This |
| --- | --- |
| `narrative_character_beat` | emotionally readable character moment, posture tells the story, not overly crowded |
| `reaction_closeup` | closeup on eyes and controlled expression, blurred background, subtle emotion |
| `dialogue_two_shot` | two characters clearly framed, relationship distance visible, no accidental extra lead |
| `phone_or_screen_insert` | closeup of phone/screen in hand, large simple notification shapes, no tiny text |
| `system_ui` | holographic panel integrated into lighting, UI glow reflected in eyes |
| `object_insert` | key prop fills frame, partial hand/reflection for human context |
| `location_action` | wider location-readable frame, action silhouette clear |
| `restrained_romantic_closeup` | non-explicit intimate framing, faces/hands/shoulders, warm soft bokeh |
| `crowd_reaction` | crowd pressure visible, main emotional subject still readable |
| `action_frame` | dynamic pose, motion suggestion, clean anatomy |

## Example Built Prompt

```text
Jaden Cole stands alone among luxury traffic and hologram ads, feeling out of place but watching the city with controlled intensity.
Characters: Jaden Cole, young adult man with messy black hair, sharp dark eyes, lean athletic build, tired but calculating expression, worn early-phase clothes and battered shoes.
Location: Cloud Bridge, futuristic luxury city with towering glass skyscrapers, hologram ads, supercars, wet reflective streets, blue neon skyline and amber window lights.
Narration beat: "Jaden Cole is a boy who doesn't fit in this world."
Camera: medium cinematic character frame with slow push-in composition.
Continuity: early poverty phase, delivery bag visible, no luxury watch, isolated blocking with rich crowds around him.
Style: cinematic anime/manhwa still, high-detail digital painting, 16:9 widescreen, dramatic warm/cool lighting, shallow depth of field, glossy eyes, sharp hair strands, painterly skin, atmospheric bloom, rich shadows, premium dark urban fantasy mood.
Negative prompt: flat cartoon, chibi, childish proportions, bad anatomy, distorted hands, real brand logo, watermark, photorealistic live action, plastic 3D render, cropped face.
```

## Prompt Assembly Checklist

- Pull `scene_id`, `narration_chunk`, `visual_role`, `location`, `characters`, `ui_color`, `camera`, and `transition_hint` from `IMAGE_SCENE_BIBLE.csv`.
- Add character anchor(s) from `CHARACTER_BIBLE.md`.
- Add location anchor from `LOCATION_BIBLE.md`.
- Add wardrobe phase from `WARDROBE_APPEARANCE_CONTINUITY.md`.
- Add blocking relationship from `BLOCKING_RELATIONSHIP_MAP.md`.
- Add required props from `PROP_OBJECT_BIBLE.md`.
- Add style from `VIDEO_PHOTO_STYLE_BIBLE.md`.
- Add negatives from `NEGATIVE_PROMPT_FORBIDDEN_ELEMENTS.md`.
- Check output requirements in `OUTPUT_SPECS.md`.

