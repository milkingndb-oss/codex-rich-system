# Timeline And Continuity Tracker

Companion files: `IMAGE_SCENE_BIBLE.csv`, `ATOMIC_SCENE_BIBLE.md`

Purpose: keep time, location order, emotional state, wardrobe, injuries, and plot objects consistent during batch image generation.

## Scene Bible Summary

- Source scene file: `IMAGE_SCENE_BIBLE.csv`
- Total image beats: 3,082
- Time range: `00:00:00` to `02:56:34`
- Most common visual roles: narrative character beats, reaction closeups, dialogue two-shots, phone/screen inserts, system UI, object inserts.
- Most common locations: Zintec Automobiles Headquarters, Monarch Cafe, Jaden's Purchased Apartment Building, Sky High University Campus, Wayne Family Residence, Jaden's Small Apartment, Frost Family Mansion, Kingsley Mansion / Estate, Cloud Bridge.

## Timeline Pass Rules

- Always generate in increasing `approx_timecode` order unless intentionally creating test samples.
- Keep Jaden's wardrobe phase moving forward: poor to injured to rising power to business/penthouse status.
- Do not carry blood, dirt, or torn clothes into later scenes after recovery unless narration says so.
- Do not carry luxury watch/suit backward into poverty scenes.
- If a scene follows a phone call or system prompt, the next image may show emotional aftereffect but should not automatically show the phone/UI unless the row calls for it.
- If a location suddenly changes, use a wider or medium establishing frame for the first beat after the change.

## Broad Arc Tracker

| Arc | Visual Continuity |
| --- | --- |
| Opening wealth gap | Cloud Bridge luxury contrasts with Jaden's poor clothes, worn shoes, delivery bag. |
| Humiliation and injury | Silver Horn/social pressure, torn clothes, bruises, emotional isolation, cramped apartment recovery. |
| System awakening | Green UI panel, Jaden's room, tired face, first glow in eyes/hands. |
| Campus and Camellia | Elite campus daylight, fountain, public risk, Camellia's aristocratic contrast. |
| First purchases | Apartment building, keys, documents, tenants, Collins, Jaden's cleaner rising-power look. |
| Cafe/business climb | Monarch Cafe warmth, staff/crowd pressure, management props, public reputation shifts. |
| Zintec expansion | Boardrooms, logo walls, prototypes, chairman wardrobe, executives, documents. |
| Wayne/Kingsley conflict | Old-money residences, dark offices, strategic documents, restrained patriarchal tension. |
| Frost/Camellia pressure | Marble mansion, arranged marriage documents, formal wardrobe, romance against family control. |
| Late romance/status | Private interiors, warm/cool light, restrained intimate closeups, soft emotional framing. |

## Character State Tracker

| Character | Early State | Later State | Continuity Risk |
| --- | --- | --- | --- |
| Jaden Cole | poor, humiliated, injured, isolated | wealthy, strategic, chairman-like, romantically pursued | wardrobe jumping backward/forward |
| Camellia Frost | distant heiress, guarded | emotionally drawn to Jaden, pressured by family | looking too casual or too similar to Tammy |
| Tammy | warm domestic partner | possible emotional tension through Jaden/Camellia dynamic | becoming aristocratic or overly glamorous |
| Sophia Hartley | status-seeking, dismissive | betrayed, regretful, broken | staying visually smug after betrayal |
| Royce Kingsley | arrogant dominant heir | unstable when challenged | becoming comedic or visually sloppy too early |
| Gregory Kingsley | controlled patriarch | strategic enemy under pressure | overacting or panic before defeat |

## Open Continuity Flags

These should be checked before generation:

| Flag | Source | Issue | Suggested Fix During Prompting |
| --- | --- | --- | --- |
| Late Frost-to-apartment location jump | `IMG_3078` to `IMG_3082` | Late beats are at Frost Family Mansion, but `IMG_3082` lists Jaden's Small Apartment while narration continues the intimate Frost scene. | Verify against `ATOMIC_SCENE_BIBLE.md` before generating. If it is still the Frost mansion sequence, override location to Frost private bedroom/corridor or mansion private suite. |
| Environment-only emotional beats | multiple rows | Some emotional lines use `environment / object only`. | Add symbolic props, empty room, reflected silhouettes, or hands/objects so the image still carries emotion. |
| UI color mismatch | any row with `ui_color=none` | System panels should not appear unless called for. | Keep UI absent; use phone/document/lamp instead. |
| Repeated Jaden solo beats | many rows | Long sequences may become visually repetitive. | Vary camera height, foreground blur, body posture, location props, and lighting while preserving identity. |

## Batch Continuity Sheet

Use this mini-sheet for each generation batch:

| Field | Fill Before Generation |
| --- | --- |
| Batch scene IDs |  |
| Timecode range |  |
| Current Jaden phase |  |
| Active location(s) |  |
| Active wardrobe changes |  |
| Active injuries/dirt/wet clothing |  |
| Required props |  |
| Relationship/emotional state |  |
| UI allowed? |  |
| Known continuity risk |  |

