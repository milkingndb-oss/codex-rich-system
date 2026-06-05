# Cinematography Guide

Companion files: `VIDEO_PHOTO_STYLE_BIBLE.md`, `IMAGE_SCENE_BIBLE.csv`

Purpose: standardize framing, lenses, transitions, and visual-role handling for scene image generation.

## Camera Identity

- Default feel: high-budget anime/manhwa cinematic still.
- Default aspect: 16:9 widescreen.
- Preferred lens language: 35mm for location/action, 50mm for two-shots, 85mm for reaction closeups and romance.
- Depth of field: shallow to medium-shallow; keep faces and key props sharp.
- Motion-transition friendly: leave enough clean space for slow push-in, parallax drift, or gentle pan.
- Avoid extreme fisheye, chaotic dutch angles, and unreadable cropped faces unless a beat explicitly requires panic.

## Visual Role Camera Rules

| `visual_role` | Camera | Composition | Notes |
| --- | --- | --- | --- |
| `narrative_character_beat` | medium cinematic character frame | subject in center third or slight off-center | This is the default workhorse for Jaden's journey. |
| `reaction_closeup` | 85mm closeup | eyes sharp, background blurred | Use subtle expressions, not exaggerated faces. |
| `dialogue_two_shot` | medium two-shot | both faces readable, power distance visible | Avoid accidental third-person intrusion. |
| `phone_or_screen_insert` | object/hand closeup | phone/screen readable as shape, not tiny text | Use large icons, glow, contact silhouette. |
| `system_ui` | medium closeup with UI | panel floats near face/hands | Cast green or blue light onto scene. |
| `object_insert` | closeup | object large, partial hand/reflection | Keep prop story-critical and clean. |
| `location_action` | medium-wide or wide | location readable, action silhouette clear | Use to reset geography. |
| `restrained_romantic_closeup` | intimate closeup | hands, faces, shoulders, soft bokeh | Non-explicit, emotional tension only. |
| `crowd_reaction` | medium-wide crowd | lead or antagonist still readable | Use phones, whispers, public pressure. |
| `action_frame` | dynamic medium-wide | diagonal movement, motion suggestion | Keep anatomy clean and readable. |

## Shot Priority By Story Function

- Humiliation: low or eye-level angle, crowd pressure, Jaden isolated, antagonist higher or more relaxed.
- Revenge reversal: Jaden calm and centered, antagonist off-balance, documents/props visible.
- Business dominance: seated power composition, table/folder/logo wall, controlled posture.
- Romance: close faces, warm/cool bokeh, hands and shoulder lines, no explicit action.
- System reveal: Jaden face plus holographic panel, UI glow reflected in eyes.
- Location reset: wider frame with clear environment signature, then return to closeups.

## Lighting By Lens

- Closeup: soft rim light on hair, glossy eyes, background bokeh.
- Medium two-shot: practical amber light plus cool background separation.
- Wide/location: strong environmental light source, clear silhouette, readable architecture.
- UI shot: UI is key light or fill light, but not so bright that it washes out faces.

## Transition-Safe Composition

Use the `transition_hint` column in `IMAGE_SCENE_BIBLE.csv`:

- Slow push-in: keep face/object near center, leave edge detail for zoom.
- Gentle left/right pan: place subject opposite the pan direction with enough background texture.
- Parallax drift: use foreground blur and midground subject.
- Slow zoom-out: make the location or social situation reveal more information as frame expands.

## Framing Warnings

- Do not crop eyes, chin, hands holding key props, or system panels.
- Avoid crowd scenes where Jaden disappears.
- Avoid tiny full-body shots for emotional beats.
- Avoid huge empty rooms unless isolation is the beat.
- Avoid repeated identical medium shots across long batches. Vary angle, foreground, posture, and camera height while keeping style stable.

