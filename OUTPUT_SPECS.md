# Aspect Ratio And Output Specs

Companion files: `IMAGE_SCENE_BIBLE.csv`, `VIDEO_PHOTO_STYLE_BIBLE.md`

Purpose: define technical output rules before generating scene images.

## Master Format

- Aspect ratio: 16:9
- Preferred working resolution: 1920x1080 or higher
- Minimum acceptable final video image size: 1920x1080
- Style: cinematic anime/manhwa still, high-detail digital painting
- Color: rich warm/cool contrast, deep blacks, amber/gold practicals, blue/cyan city light, green/blue UI when needed
- Frame safety: keep faces, hands, and important props inside the safe center area for pan/zoom transitions

## File Naming

Recommended scene image naming should match the CSV scene IDs:

```text
scene_images/IMG_0001.png
scene_images/IMG_0002.png
scene_images/IMG_0003.png
...
scene_images/IMG_3082.png
```

If a tool requires numeric filenames, keep an export map:

```text
scene_images/scene_0001.png = IMG_0001
scene_images/scene_0002.png = IMG_0002
```

## Folder Layout

```text
scene_images/
  originals/
  approved/
  rejected/
  alternates/
  upscaled/
```

Use `originals` for raw outputs, `approved` for final selected images, `alternates` for usable variants, and `rejected` only when you need to preserve a failed generation for comparison.

## Safe Composition Areas

- Main face/object should fit within the center 70 percent of the frame.
- Avoid placing key details within the outer 8 percent of any edge.
- For slow push-ins, keep eyes/prop near center.
- For left/right pans, leave textured background on the side being revealed.
- For captions/subtitles, keep the bottom 15 percent less visually busy when possible.

## Quality Checklist

Approve an image only if:

- Character identity matches `CHARACTER_BIBLE.md`.
- Location matches `LOCATION_BIBLE.md`.
- Wardrobe matches `WARDROBE_APPEARANCE_CONTINUITY.md`.
- Lighting matches the scene type.
- Hands, eyes, mouth, and face are clean.
- No real brand logos, watermarks, signatures, or accidental text dominate.
- UI panels glow onto the character when present.
- The emotional beat is readable without needing narration.
- The frame remains usable after slow zoom or pan.

## Regeneration Triggers

Regenerate or patch if:

- Jaden's face/hair changes too much.
- Camellia and Tammy become visually interchangeable.
- The system UI appears when `ui_color=none`.
- A scene uses the wrong location or wrong wealth phase.
- Fingers/hands are distorted around key props.
- Text is messy and central.
- The image becomes photorealistic, 3D, flat cartoon, or generic stock-style.
- A romantic scene becomes explicit instead of restrained.

## Batch Output Log

Track generation batches with:

| Field | Example |
| --- | --- |
| Batch IDs | `IMG_0001` to `IMG_0050` |
| Date generated |  |
| Model/tool |  |
| Prompt version |  |
| Approved count |  |
| Needs regeneration |  |
| Notes |  |

