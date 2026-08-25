# Prompt structures

Use these structures only after the references have been analyzed, pruned, and screened into a coherent moodboard. Replace the example style module when the user's board differs.

## Moodboard rule card

Compress the selected board into one rule card:

```text
Intent: [what picture should feel like]
Forms: [silhouette, anatomy, shape simplification]
Lines: [weight, rhythm, edge behavior, handmade quality]
Color: [large color relationships, contrast, palette]
Surface: [paint, paper, grain, bleed, cel or material cues]
Composition: [planarity/depth, framing, camera, visual center]
Light and atmosphere: [source, weather, pressure, softness]
Exclude: [visual outliers that would destabilize the series]
```

Every retained rule must be visible in several references or be an explicit user decision. Merge synonyms and delete purely historical commentary.

## Separate content from style

### Replaceable content modules

- theme and output type;
- subject identity or creature concept;
- physical traits and wardrobe;
- plot or action relationship;
- camera and composition;
- environment and props;
- lighting, weather, and emotional pressure;
- dominant palette.

### Stable style module

Derive this from the moodboard's shared line, shape, color, surface, composition, and atmosphere rules. Keep it identical across a series until visual evaluation shows that one part must change.

For the source's selected hand-drawn Shanghai Animation Film Studio subset, the style module is approximately:

```text
vintage Shanghai Animation Film Studio aesthetic, traditional Chinese hand-drawn 2D animation, Chinese ink wash and gouache hand-painted animation texture, traditional mineral pigment colors, bold simplified contours, soft hand-painted edge diffusion, slightly blurred painted edges, delicate gouache bleeding texture, imperfect brushstroke outlines, simulated animation film grain, soft color halo around the contours, rich Chinese fantasy aesthetics
```

This module belongs only to a compatible board. Do not reuse it for unrelated references merely because the user asked for a moodboard.

## Creature-scene structure

```text
[Theme] beat scene,
[creature name or theme],
[identity and core creature features],
[shot type: cinematic medium shot / close-up / low-angle wide shot],
[screen occupancy and visible body parts],
[action, expression, and direction of movement],
[environment and key landform],
[light source, weather, and atmospheric pressure],
[stable moodboard-derived style module],
[dominant color palette],
[target-engine parameters]
```

Prioritize creature features, camera, occupancy, action, environment, lighting, and atmosphere. Do not let a generic style tail erase the subject's anatomy or staging.

## Character-narrative structure

```text
[Theme] character poster,
[character name or subject],
[identity and base setting],
[age, build, face, hair, and clothing],
[composition: full-body vertical composition / close-up portrait / cinematic medium shot],
[classic episode, action, or pose],
[camera angle, compositional tension, and visual center],
[matching environment and key props],
[stable moodboard-derived style module],
[dominant color palette],
[target-engine parameters]
```

Prioritize character identity, classic episode, action relationship, camera, scene information, and readable props.

## Bilingual prompt pack

When the user does not specify a quantity, make 10 pairs. Each pair should describe a distinct theme, episode, or shot while retaining the same style module.

```markdown
### 01 | [short title]

中文：...

English: ...
```

Translate meaning and image logic, not word order. Keep generator parameters only in the English prompt unless the user asks otherwise.

## Canonical-case evaluation

Evaluate the first complete case before expanding:

- Does the subject read correctly without relying on the title?
- Is the intended action or story relationship visible?
- Are camera, visual center, and environment coherent?
- Do multiple moodboard traits appear in form, line, color, surface, and composition?
- Has any excluded visual language re-entered, such as photorealism, 3D, or modern anime?
- Which single module is responsible for the largest mismatch?

Correct that module first. If the style drifts, revise the board or style module; if identity or staging fails, revise the relevant content module. Do not answer either problem by stacking synonyms.

