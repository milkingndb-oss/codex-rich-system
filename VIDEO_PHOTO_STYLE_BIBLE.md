# Video Photo Style Bible

Source video: `video original.mp4`  
Reference frames: `video_style_refs/contact_sheet.jpg` and sampled frames in `video_style_refs/`

## Core Style

The video uses a cinematic anime/manhwa illustration style with high-detail digital painting, dramatic light, luxury environments, and emotionally intense character posing. Images should feel like stills from a high-budget dark romance / urban power-fantasy anime recap, not flat cartoon frames.

Use a 16:9 cinematic frame, shallow depth of field, detailed faces, glossy eyes, soft painterly skin, sharp hair strands, and rich environmental lighting. The overall look is polished, moody, dramatic, and aspirational.

## Visual Keywords

Use these as the base style language:

`cinematic anime still, luxury manhwa illustration, dark urban fantasy, high-detail digital painting, dramatic rim light, shallow depth of field, glossy eyes, sharp hair strands, painterly skin, moody luxury lighting, atmospheric bloom, high contrast, ultra detailed background, 16:9 widescreen`

## Character Rendering

- Young adult characters with elegant anime proportions.
- Faces are refined, attractive, and emotionally controlled.
- Eyes are glossy and sharp, often half-lidded or intense.
- Hair has many separated strands, usually wind-tousled or slightly messy.
- Male lead: black messy hair, lean face, sharp jaw, dark outfits, calm/intense expression.
- Wealthy women: elegant styling, pale or luminous skin, delicate facial features, jewelry, expensive dresses or fitted luxury outfits.
- Body language is cinematic: looking down, turning over shoulder, leaning close, reaching a hand out, sitting in shadow, or framed in emotional closeup.
- Avoid exaggerated cartoon expressions. Emotions should be subtle, brooding, romantic, or tense.

## Lighting

The lighting is the strongest signature of the video.

- Use strong warm/cool contrast: blue night city light against amber lamps, sunset orange against black silhouettes, neon green/blue UI against dark rooms.
- Interiors are mostly dark, with practical lamps, city windows, candlelight, and gold reflections.
- Exterior sunset scenes use orange skies, glowing skyline edges, wet reflective ground, and silhouetted figures.
- System/interface scenes use neon green or electric blue glow cast onto the face and clothing.
- Closeups often have soft bloom, rim lighting on hair, and blurred city bokeh in the background.

## Color Palette

Primary palette:

- Deep black and charcoal for clothing and shadows.
- Warm amber, gold, and candlelight for luxury interiors.
- Cool blue and cyan for city night windows.
- Neon green for early system/status screens.
- Electric blue for advanced analytical/harem-system screens.
- Sunset orange for dramatic exterior romantic or turning-point scenes.

Avoid bright flat daylight unless the scene is campus or cafe-based. Even daytime scenes should have warm cinematic haze and soft depth of field.

## Composition

- Use closeups and medium shots more than wide shots.
- Place characters off-center with negative space filled by city lights, luxury furniture, screens, or window reflections.
- Use foreground blur where possible: hair, glass, wine, flowers, shoulders, documents, or hands.
- For power/business scenes, compose characters in dark leather seating, low tables, glasses, folders, and logo walls.
- For romance scenes, use intimate framing: faces close together, shoulder-level perspective, glowing background bokeh.
- For humiliation/revenge scenes, use low-key lighting, strong shadows, and the lead framed as isolated but controlled.
- For transition-friendly images, keep the main subject large and readable in the center third while leaving cinematic space around them.

## Environments

Recurring environment types:

- Luxury penthouses with night skyline windows, marble, gold trim, leather couches, wine glasses, and warm lamps.
- Corporate VIP offices and meeting rooms with dark wood, black leather, logo walls, tablets, documents, and whiskey glasses.
- Futuristic city streets with hologram ads, sports cars, glossy reflections, and tall glass towers.
- Cafes/restaurants with warm lamps, polished counters, crowds, uniforms, and upscale branding.
- Bedrooms and private lounges with soft bedding, black furniture, glass, candles, and city light.
- System scenes in small dark rooms or vehicles with holographic panels floating near the character.

## System/UI Overlay Style

Use holographic panels that feel integrated with the scene, not pasted on.

Green UI:

- Early power/status screens.
- Transparent glass panel, neon green border, glowing icons, scan lines, faint particles.
- Light should cast green highlights onto the face, hands, and clothing.

Blue UI:

- Advanced analysis, relationship metrics, business/system prompts.
- Transparent dark-blue glass panel, cyan borders, small readable blocks, icons, progress bars.
- Should look futuristic and premium, like a game status interface.

UI prompt phrase:

`floating translucent holographic system panel, neon glow, thin glass border, clean futuristic icons, scanline texture, soft light spill on character`

## Image Prompt Template

Use this structure for generating new images:

```text
[Scene action], cinematic anime/manhwa still, high-detail digital painting, 16:9 widescreen. 
[Character description and expression]. 
[Environment description with luxury/city/system details]. 
Dramatic warm/cool lighting, shallow depth of field, glossy eyes, sharp hair strands, painterly skin, atmospheric bloom, rich shadows, subtle film grain, premium dark urban fantasy mood.
```

## Example Prompts

### System Awakening

```text
A wounded young man with messy black hair sits on the edge of a bed in a dark small room, blood on his torn shirt, staring at a floating green holographic status panel, cinematic anime/manhwa still, high-detail digital painting, 16:9 widescreen. Neon green light illuminates his tired face and clenched hand. Night city windows behind him, deep blue shadows, scanline UI glow, atmospheric particles, dramatic rim light, glossy eyes, sharp hair strands, premium dark urban fantasy mood.
```

### Luxury Business Meeting

```text
A calm young billionaire in a black suit sits in a dark leather chair during a luxury corporate meeting, cinematic anime/manhwa still, high-detail digital painting, 16:9 widescreen. Executives sit across a polished low table with folders, whiskey glasses, and a glowing company logo on the wall. Warm amber lamps contrast with cold blue city lights through tall windows, shallow depth of field, rich shadows, sharp faces, expensive quiet tension.
```

### Romantic Skyline Scene

```text
A black-haired young man extends his hand toward an elegant woman on a rooftop at sunset, cinematic anime/manhwa still, high-detail digital painting, 16:9 widescreen. The futuristic city skyline glows orange behind them, wet ground reflects tower lights, both figures are partly silhouetted. Warm sunset bloom, dark clothing, emotional restrained expressions, soft wind in hair, dramatic romantic urban fantasy atmosphere.
```

### Elegant Female Closeup

```text
Closeup of an elegant young woman with luminous skin, long dark hair, delicate jewelry, and glossy half-lidded eyes, looking over her shoulder in a luxury penthouse at night, cinematic anime/manhwa still, high-detail digital painting, 16:9 widescreen. Blurred city bokeh and warm gold interior lights behind her, soft rim light on hair, painterly skin, refined romantic expression, premium dark luxury mood.
```

## Negative Prompt

Use this to avoid style drift:

```text
flat cartoon, western comic style, chibi, childish proportions, low detail, blurry face, bad anatomy, extra fingers, distorted hands, mismatched eyes, overexposed daylight, plain background, dull lighting, plastic 3D render, photorealistic live action, cheap stock photo, simple vector art, messy unreadable text, watermark, logo errors, cropped face, extreme fisheye, oversaturated colors
```

## Continuity Rules

- Keep the male lead visually consistent: black messy hair, sharp eyes, slim athletic build, dark wardrobe, composed expression.
- Keep rich/powerful spaces dark, glossy, and expensive.
- Use neon UI only when the system is active; otherwise rely on practical lamps, city windows, and sunset.
- Preserve the emotional tone: humiliation, revenge, controlled ambition, luxury, danger, romance.
- Text inside generated screens may be imperfect, so keep UI labels large, minimal, and secondary to the glowing interface design.
- Avoid cluttering scenes with too many characters unless the story beat is a public confrontation, cafe crowd, or business meeting.

## Best Output Settings

- Aspect ratio: 16:9.
- Preferred resolution for video: 1920x1080 or higher, then downscale if needed.
- Camera feel: cinematic still, 35mm to 85mm lens language, shallow depth of field.
- Detail level: high but not noisy.
- Motion-transition friendly: main subject should remain readable after zoom/pan effects.
