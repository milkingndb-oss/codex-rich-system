# Scene Image Generation Instructions

Purpose: use all project bibles and control files together so every generated scene image stays consistent in character design, location design, wardrobe, props, cinematography, timeline, and style.

Use this file before generating any image batch from `IMAGE_SCENE_BIBLE.csv`.

## Core Rule

Never generate from `IMAGE_SCENE_BIBLE.csv` alone.

Each scene prompt must be checked against:

- `VIDEO_PHOTO_STYLE_BIBLE.md`
- `CHARACTER_BIBLE.md`
- `LOCATION_BIBLE.md`
- `VISUAL_CONTINUITY_BIBLE.md`
- `WARDROBE_APPEARANCE_CONTINUITY.md`
- `PROP_OBJECT_BIBLE.md`
- `BLOCKING_RELATIONSHIP_MAP.md`
- `CINEMATOGRAPHY_GUIDE.md`
- `TIMELINE_CONTINUITY_TRACKER.md`
- `PROMPT_TEMPLATE_SYSTEM.md`
- `NEGATIVE_PROMPT_FORBIDDEN_ELEMENTS.md`
- `OUTPUT_SPECS.md`
- `SCENE_PRIORITY_KEYFRAME_PLAN.md`

## File Use Order

### 1. Start With The Scene Row

Open `IMAGE_SCENE_BIBLE.csv` and read the target row.

Required fields:

- `scene_id`
- `approx_timecode`
- `duration_hint_sec`
- `narration_chunk`
- `visual_role`
- `location`
- `characters`
- `ui_color`
- `camera`
- `transition_hint`
- `single_image_prompt`

The CSV gives the base image idea. The bibles correct and enrich it.

### 2. Confirm Global Style

Open `VIDEO_PHOTO_STYLE_BIBLE.md`.

Apply:

- cinematic anime/manhwa still
- high-detail digital painting
- 16:9 widescreen
- dramatic warm/cool lighting
- glossy eyes
- sharp hair strands
- painterly skin
- shallow depth of field
- premium dark urban fantasy mood

Do not allow the image to drift into photorealistic live action, flat cartoon, 3D render, or generic stock-image style.

### 3. Confirm Character Identity

Open `CHARACTER_BIBLE.md`.

For every character in the row:

- use the canonical name
- use the character prompt anchor
- preserve face, hair, age, body type, personality, and relationship state
- check any continuity notes

If the row says `environment / object only`, do not force a full character into the image unless the narration needs it. Use symbolic objects, reflections, shadows, or partial hands instead.

### 4. Confirm Location Identity

Open `LOCATION_BIBLE.md`.

For the row location:

- use the location prompt anchor
- include the correct lighting mood
- include recurring props and architecture
- avoid props from unrelated locations

If the location seems wrong for the narration, check `TIMELINE_CONTINUITY_TRACKER.md` and `ATOMIC_SCENE_BIBLE.md` before generating.

### 5. Apply Visual Continuity

Open `VISUAL_CONTINUITY_BIBLE.md`.

Check:

- Jaden's current wealth phase
- lighting logic
- system UI rules
- recurring location locks
- emotional tone
- wealth escalation
- object continuity

This file decides whether the image feels like part of the same video.

### 6. Apply Wardrobe And Appearance

Open `WARDROBE_APPEARANCE_CONTINUITY.md`.

Check:

- Jaden's phase: poor, injured, first confidence, rising wealthy, chairman/business, private/intimate
- visible injuries, dirt, wet clothing, or blood
- Camellia vs Tammy visual distinction
- Sophia's arc state
- Royce and Gregory status styling
- business/support character wardrobe

Do not move luxury clothing backward into poverty scenes. Do not carry early injuries forward after recovery.

### 7. Apply Prop Rules

Open `PROP_OBJECT_BIBLE.md`.

Add only props that support the scene:

- Infinite Wealth System panel
- delivery bag
- worn shoes
- apartment keys
- phone
- luxury watch
- wine delivery box
- cafe cups/trays
- Zintec logo/prototypes
- contracts/documents
- Frost marriage documents
- bodyguards

Do not add random weapons, real brand logos, unrelated magical objects, or clutter.

### 8. Apply Blocking

Open `BLOCKING_RELATIONSHIP_MAP.md`.

Check how characters should be placed:

- Jaden vs Royce: rivalry and dominance shift
- Jaden and Camellia: elegant tension and restrained closeness
- Jaden and Tammy: warm domestic closeness
- Jaden vs Gregory: controlled power distance
- Sophia and Jaden/Royce/Lena: regret, betrayal, social pressure
- business scenes: table, documents, seating hierarchy
- public scenes: crowd pressure while keeping the main subject readable

Blocking should communicate the relationship before the viewer hears the narration.

### 9. Apply Cinematography

Open `CINEMATOGRAPHY_GUIDE.md`.

Use the `visual_role`, `camera`, and `transition_hint` fields.

Examples:

- `reaction_closeup`: sharp eyes, subtle expression, blurred background
- `dialogue_two_shot`: both faces readable, relationship distance visible
- `system_ui`: holographic panel integrated into scene lighting
- `object_insert`: key prop fills frame with partial hand/reflection
- `restrained_romantic_closeup`: non-explicit faces, hands, shoulders, soft bokeh
- `crowd_reaction`: crowd visible but main emotional subject still clear

Keep the image usable for slow zooms, pans, and parallax.

### 10. Check Timeline Continuity

Open `TIMELINE_CONTINUITY_TRACKER.md`.

Before each batch, confirm:

- timecode range
- current story arc
- active location
- current Jaden phase
- wardrobe state
- injury state
- emotional state
- active relationships
- required props
- UI allowed or not

Important known flag: verify late Frost Mansion scenes around `IMG_3078` to `IMG_3082`, because one row may list Jaden's Small Apartment while the narration still feels like the Frost Mansion sequence.

### 11. Choose Priority

Open `SCENE_PRIORITY_KEYFRAME_PLAN.md`.

Assign each image:

- P1: hero keyframe, major character reveal, system awakening, romance milestone, business win, public humiliation
- P2: continuity anchor, first location in batch, wardrobe phase change, key relationship beat
- P3: standard narration/dialogue beat
- P4: simple transition, object, or environment insert

Generate P1 and P2 images more carefully. Save the best ones as visual references for later batches.

### 12. Build The Prompt

Open `PROMPT_TEMPLATE_SYSTEM.md`.

Use this assembly order:

1. Base action from `single_image_prompt`
2. Character anchor from `CHARACTER_BIBLE.md`
3. Location anchor from `LOCATION_BIBLE.md`
4. Wardrobe phase from `WARDROBE_APPEARANCE_CONTINUITY.md`
5. Prop details from `PROP_OBJECT_BIBLE.md`
6. Blocking note from `BLOCKING_RELATIONSHIP_MAP.md`
7. Camera note from `CINEMATOGRAPHY_GUIDE.md`
8. UI rule from `ui_color`
9. Global style from `VIDEO_PHOTO_STYLE_BIBLE.md`
10. Negative prompt from `NEGATIVE_PROMPT_FORBIDDEN_ELEMENTS.md`

## UI Rules

If `ui_color=green`:

```text
floating translucent neon green holographic system panel, thin glass border, scanline texture, clean icons, soft green light spilling onto face, hands, and nearby surfaces, minimal readable text
```

If `ui_color=blue`:

```text
floating translucent electric blue/cyan holographic analysis panel, premium glass interface, progress bars and clean icons, soft blue light spill on face and clothing, minimal readable text
```

If `ui_color=none`:

Do not include a system UI panel.

## Negative Prompt Rule

Always attach the global negative prompt from `NEGATIVE_PROMPT_FORBIDDEN_ELEMENTS.md`.

Then add scene-specific negatives:

- romance negatives for `restrained_romantic_closeup`
- UI/text negatives for `system_ui`, `phone_or_screen_insert`, and document scenes
- business/luxury negatives for Zintec, Frost, Wayne, Kingsley, lounges, and private dining
- campus/cafe negatives for public crowd scenes
- anatomy/face negatives for closeups and two-shots

## Output Rule

Open `OUTPUT_SPECS.md`.

Save images using the scene ID:

```text
scene_images/originals/IMG_0001.png
scene_images/originals/IMG_0002.png
scene_images/originals/IMG_0003.png
```

Move approved images to:

```text
scene_images/approved/IMG_0001.png
```

Keep alternates in:

```text
scene_images/alternates/
```

## Batch Workflow

For every batch of 25 to 50 scenes:

1. Select the scene ID range from `IMAGE_SCENE_BIBLE.csv`.
2. Fill the batch continuity sheet from `TIMELINE_CONTINUITY_TRACKER.md`.
3. Mark P1 and P2 scenes using `SCENE_PRIORITY_KEYFRAME_PLAN.md`.
4. Generate P1 scenes first.
5. Use approved P1 scenes as references for nearby P2/P3/P4 scenes.
6. Generate remaining scenes in timecode order.
7. Review all outputs against the approval checklist.
8. Regenerate failed images before moving to the next batch.

## Neighboring Scene Reference Rule

Use approved neighboring scene images as visual references whenever a new scene is part of the same continuous moment, same location, same outfit state, same lighting setup, or same conversation.

For each target scene, check:

- previous approved image: `scene_id - 1`
- next approved image, if already generated: `scene_id + 1`
- nearest approved P1/P2 keyframe in the same location or story beat
- most recent approved image of the same character in the same wardrobe phase

Use neighboring images to preserve:

- character face and hair consistency
- wardrobe and injury continuity
- lighting direction and color
- location layout
- prop placement
- emotional state
- camera distance and transition flow

Do not copy neighboring images blindly. The new scene must still match its own `narration_chunk`, `visual_role`, `camera`, and `transition_hint`.

### When To Use Previous Scene Image

Use the previous approved image as a strong reference when:

- the scene continues the same dialogue or action
- the location has not changed
- the same characters remain present
- clothing, injuries, or props should carry forward
- the transition hint suggests a smooth visual continuation
- the beat is a reaction to the immediately previous event

Example:

```text
Use IMG_0142 as a continuity reference for Jaden's face, black jacket, green UI light direction, and cramped apartment layout. Change only the pose and expression to match IMG_0143's narration beat.
```

### When To Use Next Scene Image

Use the next approved image as a soft reference when:

- the next scene was generated first as a P1/P2 keyframe
- the current scene leads directly into that image
- the same location and wardrobe must connect smoothly
- a pan/zoom transition needs matching background geometry

Do not let the next scene override the current scene's action.

### When To Ignore Neighboring Scene Images

Do not use neighboring images as strong references when:

- the location changes
- the time jumps
- the character changes outfit or status phase
- the neighboring image has a known mistake
- the target scene is a flashback, symbolic insert, phone/screen insert, or environment-only beat
- the target scene has a different emotional purpose

In those cases, use the relevant bible files instead of the neighboring image.

### Neighbor Reference Prompt Add-On

Add this line when a neighboring image should guide consistency:

```text
Continuity reference: match the approved neighboring scene image for character identity, wardrobe, lighting direction, location layout, and prop continuity, while changing pose, expression, camera framing, and action to match this scene's narration.
```

For same-location dialogue or romance sequences, add:

```text
Keep the same room geometry, light sources, wardrobe, hair styling, and emotional continuity from the adjacent approved frame; vary only the camera angle and micro-expression for this beat.
```

For action or public confrontation sequences, add:

```text
Preserve crowd placement, character positions, lighting, and key props from the adjacent approved frame so the sequence feels continuous, while advancing the action described in this scene.
```

## Returning Location Reference Rule

When a location appears again after many scenes, do not redesign it from scratch. Use earlier approved images of that same location as location continuity references.

For each target scene, search for:

- the first approved P1/P2 image of the same location
- the most recent approved image of the same location
- any approved establishing shot of the same location
- any approved image with the same location plus the same scene type, such as romance, business, system UI, crowd, or confrontation

Use returning-location references to preserve:

- room or street layout
- architecture
- window placement
- furniture style
- wall colors and materials
- recurring props
- lighting identity
- status/mood of the place
- scale and spatial geography

The location should feel like the same place seen from a new angle, not a newly invented set.

### Location Anchor Priority

When revisiting a location, use references in this order:

1. Approved P1/P2 establishing image of that location.
2. Most recent approved image of that location.
3. Best approved image of that location with the same emotional scene type.
4. `LOCATION_BIBLE.md` if no approved image exists yet.

### Returning Location Prompt Add-On

Use this when a location returns after a gap:

```text
Returning location continuity: match the approved earlier reference image of [location name] for architecture, room layout, furniture/materials, lighting identity, recurring props, and overall mood. Show a new camera angle or character action, but keep the place recognizable as the same location.
```

For business interiors:

```text
Preserve the same corporate room identity from earlier approved [location name] images: logo wall placement, polished table, glass/metal materials, executive seating, city-window lighting, and restrained luxury mood.
```

For cafes/restaurants/lounges:

```text
Preserve the same public venue identity from earlier approved [location name] images: counter or booth layout, lighting color, crowd density, signage style without readable brand text, recurring furniture, and service props.
```

For mansions/penthouses/private rooms:

```text
Preserve the same private luxury interior identity from earlier approved [location name] images: marble/wood/glass materials, skyline or window placement, furniture arrangement, warm/cool lighting balance, and recurring luxury props.
```

### Returning Location Warnings

- Do not change a returning location's architecture unless the story says it was renovated, damaged, or moved.
- Do not switch a dark luxury location into a bright casual room.
- Do not switch a cafe, lounge, office, mansion, or apartment into a generic version of that place.
- Do not use another location's reference just because it has similar lighting.
- If an earlier approved location image contains a mistake, use the best corrected image or the location bible instead.

## Returning Character Reference Rule

When a character appears again after many scenes, do not redesign their face, hair, body type, or core styling from scratch. Use earlier approved images of that same character as identity references.

For each target scene, search for:

- the approved character profile image, if one exists
- the first approved P1/P2 image where the character appears clearly
- the most recent approved image of the same character
- the best approved closeup or medium shot of the same character
- the best approved image of the same character in the same wardrobe/status phase
- the best approved image of the same character in the same emotional mode, such as arrogant, wounded, romantic, regretful, or businesslike

Use returning-character references to preserve:

- face shape
- eye shape and color impression
- hairstyle and hair color
- age range
- body type
- skin tone
- signature expression
- wardrobe logic
- jewelry/accessory logic
- character-specific mood

The character should look like the same person returning to the story, not a new actor with the same name.

### Character Anchor Priority

When a character returns after a gap, use references in this order:

1. Approved character profile sheet or clearest approved profile image.
2. Best approved P1/P2 character image.
3. Most recent approved image of the same character.
4. Best approved image of the same character in the same wardrobe/status phase.
5. `CHARACTER_BIBLE.md` if no approved image exists yet.

### Returning Character Prompt Add-On

Use this when a character returns after a gap:

```text
Returning character continuity: match the approved earlier reference image of [character name] for face shape, eye style, hairstyle, hair color, age, body type, skin tone, signature expression, and core styling. Change only wardrobe details, pose, lighting, and emotion as required by this scene.
```

For Jaden Cole:

```text
Preserve Jaden Cole's approved identity: messy black hair with sharp strands, sharp dark eyes, lean athletic build, refined tired face, calm intense expression, and current story-phase wardrobe. Do not make him bulky, cheerful, blond, childish, or generic.
```

For Camellia Frost:

```text
Preserve Camellia Frost's approved identity: luminous aristocratic beauty, delicate facial features, guarded glossy eyes, elegant posture, refined jewelry, and high-status wardrobe. Keep her distinct from Tammy and do not make her casual or comedic.
```

For Tammy:

```text
Preserve Tammy's approved identity: warm soft eyes, natural beauty, gentle approachable expression, grounded domestic styling, and cozy emotional presence. Keep her distinct from Camellia and do not make her aristocratic or icy.
```

For Sophia Hartley:

```text
Preserve Sophia Hartley's approved identity: fashionable university beauty, polished but status-conscious styling early, later pale regretful face with tired eyes and less-perfect grooming. Keep her visually consistent while changing her emotional state across the arc.
```

For Royce Kingsley:

```text
Preserve Royce Kingsley's approved identity: handsome wealthy heir, styled dark hair, sharp arrogant features, expensive designer wardrobe, cold smirk, and polished dangerous posture. Do not make him ugly, goofy, or sloppy unless the specific late beat requires visible breakdown.
```

For Gregory Kingsley:

```text
Preserve Gregory Kingsley's approved identity: commanding middle-aged patriarch, severe face, slicked dark or graying hair, immaculate dark suit, cold authoritative eyes, and controlled threatening presence.
```

### Returning Character Warnings

- Do not use a different character's reference just because the pose or lighting is useful.
- Do not let wardrobe change alter the face or body type.
- Do not let emotional state change alter age, hair color, or core identity.
- Do not make Camellia and Tammy visually interchangeable.
- Do not make Jaden more muscular, older, or cheerful over time.
- Do not make villains ugly caricatures if their bible says they are polished and attractive.
- If an earlier approved character image has a mistake, use the best corrected image or `CHARACTER_BIBLE.md` instead.

## Approval Checklist

Approve an image only if:

- character identity matches `CHARACTER_BIBLE.md`
- location matches `LOCATION_BIBLE.md`
- style matches `VIDEO_PHOTO_STYLE_BIBLE.md`
- wardrobe matches current story phase
- props are correct and not random
- blocking matches relationship state
- camera framing matches `visual_role`
- UI appears only when allowed
- hands, face, eyes, and important objects are clean
- no real brand logos, watermarks, signatures, or messy central text
- romantic scenes remain restrained and non-explicit
- the frame works for the planned transition

## Regeneration Checklist

Regenerate if:

- Jaden's face, hair, or body type changes
- Camellia and Tammy look too similar
- Royce looks goofy instead of polished and arrogant
- Gregory looks frantic before the story supports it
- the wrong location appears
- the wrong wardrobe phase appears
- system UI appears when `ui_color=none`
- the image has distorted hands or faces
- text dominates the image
- the image style becomes photorealistic, 3D, or flat cartoon
- the scene becomes explicit when it should be restrained

## Final Instruction

The goal is not just to make each image beautiful. The goal is to make all images feel like frames from the same continuous dark luxury manhwa video.

When in doubt, preserve:

1. Jaden's identity
2. current story phase
3. location identity
4. lighting logic
5. relationship blocking
6. prop continuity
7. cinematic anime/manhwa style
