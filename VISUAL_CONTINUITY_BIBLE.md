# Visual Continuity Bible

Companion files: `VIDEO_PHOTO_STYLE_BIBLE.md`, `CHARACTER_BIBLE.md`, `LOCATION_BIBLE.md`, `IMAGE_SCENE_BIBLE.csv`

Purpose: keep the full scene-image generation pass visually consistent across all 3,082 beats. Use this after the style, character, and location bibles, and before generating any batch of images.

## Global Continuity Locks

- Format: cinematic anime/manhwa still, high-detail digital painting, 16:9 widescreen.
- Emotional world: dark urban luxury, humiliation, revenge, wealth escalation, controlled romance, dangerous social pressure.
- Lighting identity: warm amber practical light against cool blue/cyan city light; neon green or electric blue only when the system/UI is active.
- Detail level: sharp faces, glossy eyes, separated hair strands, painterly skin, detailed but readable environments.
- Camera language: closeups and medium shots dominate; wide shots are used for establishing status, public humiliation, and major location resets.
- Character age band: young adult elite university and luxury-drama styling for the main cast. Avoid childish, chibi, or exaggerated cartoon proportions.
- Generated text: avoid relying on readable text inside UI panels, documents, signs, or phones. Use short large labels only when needed.

## Jaden Continuity

Jaden Cole is the main visual anchor. If a scene feels inconsistent, correct Jaden first.

- Face: lean, sharp, pale-to-light skin, tired but controlled expression.
- Hair: messy black hair with sharp separated strands.
- Build: slim athletic, never bulky.
- Early poverty phase: worn hoodie or cheap shirt, battered shoes, delivery bag, bruises, torn or bloodstained fabric when the story calls for it.
- Rising power phase: black leather jacket, open-collar white shirt, dark hoodie, luxury watch.
- Business phase: tailored black suit, dark shirt or white open-collar shirt, expensive watch, calm posture.
- Emotional progression: wounded and isolated early; more composed, strategic, and dangerous later.

## Wealth Escalation

The visuals should show Jaden's climb without changing the world itself.

- Early Cloud Bridge: same luxury city, but Jaden looks poor and swallowed by it.
- First system scenes: cramped room, green glow, damaged clothes, exhausted face.
- First purchases: modest locations become symbols of power through keys, documents, cash, and posture.
- Business rise: darker suits, formal rooms, assistants, logo walls, documents, prototypes, luxury cars.
- Romance/status rise: penthouses, mansions, skyline windows, marble, gold trim, wine glasses, bodyguards.

## Location Continuity Locks

- Cloud Bridge: glass towers, hologram ads, supercars, wet reflective roads, blue/cyan night light.
- Jaden's Small Apartment: tiny, worn, cold blue shadows, cheap bed and desk, system glow when active.
- Jaden's Purchased Apartment Building: modest concrete courtyard or lobby, tenants, keys, notices, renovation details.
- Sky High University: elite campus, manicured lawns, glass academic buildings, wealthy student crowds.
- Silver Horn Lounge: dark VVIP lounge, black leather, gold trim, low amber light, velvet ropes.
- Monarch Cafe: warm cafe lighting, counters, cups, uniforms, staff activity, public crowd pressure when needed.
- Zintec: modern automotive corporate power, logo walls, prototypes, boardrooms, glass, metal, polished executives.
- Frost Family Mansion: grand marble, high ceilings, cool aristocratic atmosphere, formal elegance.
- Kingsley Mansion: dark patriarchal wealth, polished corridors, severe lighting, threat and control.
- Wayne locations: old-money business power, villa/residence formality, restrained luxury.

## Lighting Rules

Use lighting to identify scene type:

| Scene Type | Lighting |
| --- | --- |
| Poverty / injury | Cold blue shadows, small practical light, green UI if system active |
| Campus humiliation | Bright but cinematic daylight, soft haze, public visibility |
| Luxury lounge | Low amber lamps, black shadows, glossy reflections |
| Business power | Amber offices plus blue skyline, crisp rim light |
| System UI | Green for early prompts, blue/cyan for advanced analysis |
| Romance | Warm lamps, sunset orange, skyline bokeh, soft rim light |
| Threat / revenge | Hard shadows, low angle light, cool city edges |

## Recurring Object Continuity

Keep recurring objects stable enough to be recognized:

- Infinite Wealth System: translucent green or blue holographic panel with thin glass border and scan lines.
- Jaden's delivery bag: worn, practical, poor-condition object from early phase only unless used as memory/contrast.
- Apartment keys/documents: power-transfer props for the purchased building.
- Luxury watch: appears after Jaden's rise, not in early poverty scenes.
- Phones: use for screen inserts, calls, system notifications, betrayal, and relationship tension.
- Cars: luxury/supercar status signals; never make them cheap taxis unless the beat says so.
- Cafe items: cups, counters, trays, employee uniforms, kitchen/back-counter props.
- Zintec materials: logo walls, car prototypes, tablets, folders, boardroom screens.
- Frost/Kingsley/Wayne documents: contracts, family orders, arranged marriage pressure, business betrayal evidence.

## Continuity Risk Rules

- Do not change Camellia from aristocratic and guarded into a casual comic-relief figure.
- Do not make Tammy look like Camellia. Tammy is warmer, simpler, domestic, and grounded.
- Do not make Royce visually ugly. He should be polished, arrogant, and dangerous.
- Do not make Gregory frantic or sloppy. He should look controlled and patriarchal.
- Do not add extra major characters into intimate two-shots or reaction shots.
- Do not put the system UI into scenes where the `ui_color` field is `none`.
- Do not use bright flat daylight for dark luxury locations unless the scene requires public daytime visibility.
- Do not make every shot a skyline shot. Use the skyline as a status backdrop, not the whole image.

## Per-Batch Continuity Pass

Before generating each batch of 25 to 50 images:

1. Read the row range in `IMAGE_SCENE_BIBLE.csv`.
2. Check all referenced characters in `CHARACTER_BIBLE.md`.
3. Check all referenced locations in `LOCATION_BIBLE.md`.
4. Apply this document's lighting and object rules.
5. Confirm wardrobe phase from `WARDROBE_APPEARANCE_CONTINUITY.md`.
6. Confirm no known conflict from `TIMELINE_CONTINUITY_TRACKER.md`.
7. Use `PROMPT_TEMPLATE_SYSTEM.md` to build the final prompt.

