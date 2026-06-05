# Negative Prompt And Forbidden Elements

Companion file: `VIDEO_PHOTO_STYLE_BIBLE.md`

Purpose: provide global and scene-type negative prompts for cleaner, more consistent image generation.

## Global Negative Prompt

```text
flat cartoon, western comic style, chibi, childish proportions, low detail, blurry face, bad anatomy, extra fingers, missing fingers, fused fingers, distorted hands, broken wrists, mismatched eyes, lazy eye, bad teeth, overexposed daylight, plain empty background, dull lighting, plastic 3D render, photorealistic live action, cheap stock photo, simple vector art, messy unreadable text, watermark, signature, real brand logo, cropped face, cropped hands, extreme fisheye, oversaturated colors, random weapons, duplicate character, extra people in intimate scene, inconsistent outfit, wrong hair color, wrong age, sexual explicitness, nudity
```

## Style Drift Negatives

Use when results stop matching the reference style:

```text
realistic photo, live action, 3d game render, western superhero comic, flat cel shading, children's animation, gag expression, goofy face, meme style, low-budget webtoon panel, washed-out colors, beige monotone, purple gradient background, simple studio portrait
```

## Anatomy And Face Negatives

Use for character closeups and romance:

```text
asymmetrical face, warped face, melted features, dead eyes, mismatched pupils, bad mouth, deformed ear, overly large head, childlike body, stiff mannequin pose, twisted neck, broken shoulders, distorted hands, extra fingers, fused fingers, missing thumb
```

## UI And Text Negatives

Use for system, phone, document, and screen inserts:

```text
tiny unreadable paragraphs, gibberish text covering screen, messy typography, fake brand logo, real company logo, watermark, QR code, cluttered UI, opaque flat rectangle, pasted-on interface, no light spill, UI blocking face
```

## Romance Safety Negatives

Use for `restrained_romantic_closeup`:

```text
explicit sexual content, nudity, exposed underwear, bed scene nudity, aggressive pose, coercive framing, fetish pose, excessive skin, vulgar expression, comedic romance, exaggerated blush, third person watching in private scene
```

## Business And Luxury Negatives

Use for Zintec, Wayne, Frost, Kingsley, lounges, private dining:

```text
cheap office, cluttered desk mess, plastic furniture, casual streetwear on executives, silly pose, party club chaos, random cash flying, real brand logos, empty white room, flat fluorescent lighting
```

## Campus And Cafe Negatives

Use for public/crowd scenes:

```text
empty campus, empty cafe, faceless crowd blob, duplicate faces, unreadable phone screens everywhere, schoolchildren, high-school uniforms unless specified, slapstick comedy, overly bright noon lighting
```

## Location-Specific Forbidden Elements

| Location | Avoid |
| --- | --- |
| Jaden's Small Apartment | luxury furniture, marble, huge skyline window, expensive watch in early phase |
| Cloud Bridge | rural streets, old village, cheap cars, empty roads without status contrast |
| Sky High University | medieval campus, children, uniforms that read as high school |
| Silver Horn Lounge | bright family restaurant, cheap plastic chairs, nightclub chaos unless beat calls for it |
| Monarch Cafe | mansion decor, corporate boardroom props, empty counter during crowd beats |
| Zintec | cafe props, random fantasy magic, real car brand logos |
| Frost Mansion | cheap apartment props, casual clutter, warm domestic Tammy-style kitchen mood |
| Kingsley Estate | comedic villain lair, fantasy castle, sloppy cartoon villain visuals |

## Character-Specific Forbidden Elements

| Character | Avoid |
| --- | --- |
| Jaden Cole | bulky body, cheerful comic grin, blond hair, childish face, luxury suit in poverty scenes |
| Camellia Frost | casual domestic apron look, bubbly expression, same styling as Tammy |
| Tammy | aristocratic icy heiress styling, heavy royal jewelry, cold Camellia expression |
| Sophia Hartley | monstrous villain face, unchanged smugness after betrayal |
| Royce Kingsley | ugly caricature, sloppy clothes before downfall, goofy expression |
| Gregory Kingsley | panic posture too early, clownish villain expression |

