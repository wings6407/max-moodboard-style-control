---
name: max-moodboard-style-control
description: Build reusable moodboards and style-controlled image prompts from a theme and reference images. Use when the user asks to analyze visual references, stabilize art direction across an image series, create a moodboard, or generate theme-specific bilingual prompts from it; do not trigger for an ordinary one-off prompt with no style-consistency goal.
---

# Max Moodboard Style Control

Control a series through a selected visual rule library. Do not substitute a long pile of style words for visual direction.

## Core method

1. Establish the intended picture before collecting references: subject or story, output type, emotional direction, and target generator when known.
2. Gather or accept a coherent reference set. Prefer images that share the desired visual lineage; do not mix photorealism, 3D rendering, modern anime, or another obvious outlier unless the user intends that blend.
3. Analyze the references for common visual traits across these axes: character or form design, silhouette and anatomy, line quality, color organization, paint or material texture, composition and camera, lighting and atmosphere, and historical medium cues.
4. Prune the analysis. Remove broad labels, duplicate meanings, art-history exposition that will not change the image, and words unrelated to the intended output. Keep only traits with visible consequences.
5. Re-screen the reference set against the retained traits. Remove outliers and treat the remaining moodboard as a filtered visual rule library, not a decorative collage.
6. Combine the moodboard with a concrete theme. Stop asking only what the style is; generate usable prompts with subject, identity, action, scene, composition, camera, atmosphere, style rules, and color. When the user requests a prompt pack without a count, produce 10 Chinese-English pairs.
7. Build one complete canonical case before scaling. Make that case a standard answer containing the whole subject-action-scene-composition-style chain. If images are generated, judge the result against the moodboard rather than against keyword presence.
8. Distill the successful case into reusable content modules and a stable style module. Extend to other characters, plots, creatures, or themes by replacing the content modules while preserving the verified visual rules.

For the exact source-derived sequence and its Shanghai Animation Film Studio example, read [references/source-method.md](references/source-method.md). When writing prompts or reusable templates, also read [references/prompt-structures.md](references/prompt-structures.md).

## Deliverable

Return only the sections needed for the request, but preserve this dependency order:

- **Direction:** one sentence naming the intended image and emotional direction.
- **Reference curation:** what belongs, what is excluded, and why.
- **Moodboard rules:** a compact list of visible, non-overlapping traits.
- **Canonical case:** one fully specified prompt or generated example.
- **Prompt pack:** theme-specific Chinese-English pairs when requested.
- **Reusable template:** separate replaceable content slots from the stable style module.
- **Iteration notes:** identify which module to change and whether the change should be subtle or exploratory.

## Constraints

- Let reference images carry the style. Text is a compressed description of the board, not a replacement for it.
- Do not claim that a broad studio, movement, country, or era is one fixed style. State which visual subset the board actually selects.
- Do not keep an exhaustive model-generated style analysis unchanged. Pruning and second-pass image selection are required.
- Keep content and style separable. Character identity, creature features, plot, action, environment, and shot design are replaceable; the verified line, color, texture, composition, and atmosphere rules are stable.
- Preserve the user's target engine and syntax. Never invent a moodboard or profile identifier. A profile code shown in a source case is case-specific unless the user explicitly chooses that same board.
- Treat aspect ratio, resolution language, and generator controls as adjustable parameters, not as universal style traits.
- For Midjourney, use Vary Subtle for local refinement and Vary Strong for broader exploration when those controls are available. Ratios such as `--ar 3:4` are examples, not requirements.
- If the output drifts, correct the moodboard membership or the responsible prompt module before adding more synonyms.

