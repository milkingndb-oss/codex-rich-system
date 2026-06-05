# Prop And Object Bible

Companion files: `CHARACTER_BIBLE.md`, `LOCATION_BIBLE.md`, `IMAGE_SCENE_BIBLE.csv`

Purpose: define recurring objects before scene-image generation so plot objects, status symbols, and UI inserts do not drift.

## Prop Rules

- Props should support the story beat, not crowd the frame.
- If an object marks Jaden's status change, keep it visually readable.
- If an object is a phone/screen/document, avoid small generated text. Use icon blocks, signatures, stamps, glow, or large short labels instead.
- Hands holding important objects should be clean and anatomically correct. Regenerate if hands obscure the prop or look distorted.
- In object inserts, keep a partial character cue in frame when useful: sleeve, hand, reflection, shadow, or face blur.

## Core Recurring Props

| Prop | Visual Lock | Story Use | Continuity Notes |
| --- | --- | --- | --- |
| Infinite Wealth System panel | Floating translucent glass UI, neon green early, electric blue/cyan advanced, thin border, scan lines | Tasks, rewards, stats, alerts, relationship/business analysis | Cast colored light onto Jaden or nearby surfaces. Keep text minimal. |
| Jaden's delivery bag | Worn soft delivery bag, cheap straps, used fabric | Poverty, humiliation, early identity | Use only early or as emotional contrast/memory. |
| Worn shoes | Old battered shoes, dusty, scuffed soles | Shows Jaden's poor condition | Best as closeup or low-angle campus/city shot. |
| Bloodstained towel/shirt | Torn cloth, controlled blood detail | After beating/recovery | Do not over-gore. Keep cinematic and restrained. |
| Phone | Premium smartphone or cheap phone depending phase | Calls, betrayal, proof, system-like screen inserts | Avoid readable tiny text. Use contact silhouettes and large notification shapes. |
| Apartment keys | Metal keys/key ring, document folder, transfer papers | Jaden buying the building | Use with Collins, tenants, lobby/courtyard, caretaker desk. |
| Cash bag/payment proof | Dark bag, receipt, signed papers, bank-like UI | Wealth reversal and purchases | Use as status signal, not random money rain. |
| Luxury watch | Slim dark metal or silver watch | Jaden's rising-power and business phase | Do not show before system wealth unless scene is post-rise. |
| Wine delivery box | Box/bottle crate, lounge counter, VVIP booth | Silver Horn humiliation | Pair with security, velvet ropes, rich crowd laughter. |
| Wine glasses/bottles | Polished glasses, amber liquid, reflections | Penthouses, lounges, private dining | Use for luxury mood, not party chaos unless beat requires. |
| Supercar/Lamborghini | Low, glossy, black/red/silver luxury car, neon reflections | Cloud Bridge status, Jaden's rise, elite travel | Keep cars premium and clean; avoid generic compact cars. |
| Cafe cups/trays | Ceramic cups, latte steam, trays, counter tools | Monarch Cafe operations and crowd scenes | Tie to Melinda/Reese/Harper/George when staff appear. |
| Cafe kitchen/back counter | Stainless tools, cups, paper order slips, warm lamps | Investigation and service pressure | Keep location distinct from front cafe seating. |
| Zintec logo wall | Premium automotive corporate logo, glass/metal, backlit | Chairman/business scenes | Use logo-like design without real brand marks. |
| Prototype car/parts | Sleek vehicle silhouette, blueprints, metal body panels | Zintec power and innovation | Use in labs, boardrooms, executive reveals. |
| Business folders/contracts | Dark folders, signatures, seals, tablets | Wayne/Kingsley/Zintec/Frost power moves | Make documents visually official but not text-heavy. |
| Frost marriage documents | Formal papers, wax seal or elegant folder | Camellia arranged marriage pressure | Use in Frost mansion, cool marble light. |
| Luxury jewelry | Earrings, necklace, bracelet, delicate metal | Camellia/Frost wealth, elite women | Keep refined, not oversized costume jewelry. |
| Bodyguard earpiece | Black suit, earpiece, folded hands | Frost/Kingsley/security pressure | Use sparingly in background or interruptions. |

## Prop By Location

| Location | Must-Have Props |
| --- | --- |
| Jaden's Small Apartment | cheap bed, worn desk, phone, bloodstained towel, green UI panel |
| Cloud Bridge | supercars, hologram ads, wet road reflections, luxury crowds |
| Sky High University | fountain, phones, expensive bags, student groups, lecture screens |
| Silver Horn Lounge | velvet ropes, wine delivery box, black leather booths, glasses, security |
| Jaden's Purchased Apartment Building | keys, tenant notices, documents, caretaker desk, renovation signs |
| Monarch Cafe | cups, counter, trays, uniforms, receipt/order slips, kitchen tools |
| Zintec | logo wall, tablets, car prototypes, board folders, presentation screens |
| Frost Mansion | marble, formal documents, jewelry, bodyguards, high windows |
| Kingsley Estate | dark wood, luxury chairs, family portraits, contract folders |
| Wayne Residence/Villa | old-money furniture, strategic documents, formal seating |

## Object Insert Prompt Pattern

```text
closeup of [prop] held by [character or partial hand/sleeve/reflection], [location anchor], cinematic anime/manhwa still, high-detail digital painting, 16:9 widescreen, dramatic warm/cool lighting, shallow depth of field, glossy reflections, story-critical object clearly readable, no small text
```

## Forbidden Prop Drift

- No random guns unless the beat explicitly requires weapons or law-enforcement threat.
- No real-world brand logos on cars, cafes, clothing, phones, or corporate walls.
- No extra magical artifacts outside the Infinite Wealth System unless the story beat names them.
- No excessive cash piles in serious business scenes.
- No old delivery bag in late high-status scenes unless used as deliberate contrast.
- No UI panel on paper-only document beats unless `ui_color` says green or blue.

