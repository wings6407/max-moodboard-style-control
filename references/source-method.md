# Source-derived method

## Provenance

- Source: 木辛，抖音图文《别再堆提示词了，试试用情绪板控制画风》
- Work URL: https://www.douyin.com/note/7677460225008527359
- Shared short URL: https://v.douyin.com/sxzwzgGHGXM/
- Verified from the caption and all 12 images on 2026-08-24.

The source demonstrates a workflow with a *Water Margin* image series. Its central proposition is: decide what picture you want, collect references, extract and prune their common visible traits, build a moodboard, and only then write theme-specific prompts. A reusable structure comes from a complete case, not from accumulating unrelated style terms.

## What “Shanghai Animation Film Studio feeling” means here

The source explicitly warns that this phrase is not one fixed style. Shanghai Animation Film Studio absorbed many Chinese visual traditions, including ink painting, heavy color, paper cutting, puppetry, New Year pictures, murals, opera, and folk art; individual works therefore differ greatly.

The demonstrated board selects only a hand-drawn subset with these visible traits:

- vivid, simplified character design;
- handmade, expressive contour lines;
- large areas of decorative color;
- traditional painted or pigmented surface texture;
- bold, planar composition.

Do not universalize this subset to every work from the studio.

## Exact workflow represented in the carousel

The published carousel contains a cover, a definition/reference page, Steps 2–8, and three result pages. The definition/reference page performs the initial reference-selection role even though it is not titled “Step 1.” Preserve that distinction when describing the source.

### Reference selection

Start with the desired result and collect examples that embody it. The caption states the order explicitly: determine the desired image, organize references, establish the moodboard, then adjust the prompt.

### Step 2 — Let a language model analyze style

After collecting references, ask a multimodal model to decompose their shared visual traits and turn them into English wording usable by the target generator. The source uses a request equivalent to:

> Analyze the style of these Shanghai Animation Film Studio reference images and organize the result into English style wording suitable for Midjourney.

The first analysis is raw material, not the final prompt.

### Step 3 — More style words are not necessarily better

The model's analysis may be comprehensive but repetitive or over-described. Perform a pruning pass:

- delete terms that are too broad;
- delete semantic duplicates;
- delete terms with little relation to the final picture;
- retain only wording that can visibly affect the result.

The prompt describes vision; it does not need to contain an entire art-history account.

### Step 4 — Moodboard is the real control mechanism

Place the screened references into the target generator's moodboard feature. Screen again: retain images close in character design, palette, line work, and painting method; remove references that lean obviously photorealistic, 3D, or modern-anime.

The source's useful definition is: a moodboard is a filtered **visual rule library** whose job is to keep a series in a stable aesthetic direction.

### Step 5 — Move from theme to prompt

Once the board exists, ask for prompts about the actual subject rather than asking again what the style is. In the source, the request is to use *Water Margin* episodes to produce 10 bilingual Midjourney prompts. The resulting drafts contain characters, plots, actions, scenes, and art direction rather than style keywords alone.

### Step 6 — Make one canonical case

Choose one typical subject, complete every information layer, and generate a standard answer before producing the full series. The source uses “Wu Song fights the tiger” and writes identity, physique, facial features, clothing, action, scene, composition, palette, and the selected hand-painted animation traits in one prompt.

The published example ends with `--ar 3:4 --profile 5zmmma6`. Treat both as properties of that exact Midjourney example. Do not attach the profile code to unrelated boards or engines.

### Step 7 — Distill reusable templates

The source separates two prompt families:

- **Creature scene:** emphasizes creature traits, camera, screen occupancy, movement, environment, light, and atmosphere.
- **Character narrative:** emphasizes character identity and appearance, classic episode, action relationship, composition, scene, and props.

In both families, content fields are replaceable while the moodboard-derived style module stays stable.

### Step 8 — Extend to other themes

After a complete case and reusable template exist, extend the workflow to other classical stories, mythology, creatures, or even Japanese animation with a comparable visual lineage. The source shows extensions to *Romance of the Three Kingdoms*, *Classic of Mountains and Seas*, *Dragon Ball*, and *Demon Slayer*.

The transferable outcome is the workflow, not one image of Wu Song.

## Iteration guidance from the source

- A first result is unlikely to be final.
- Adjust the responsible prompt module instead of rewriting everything.
- In Midjourney, Vary Subtle is for four closely related refinements; Vary Strong is for four broader stylistic alternatives.
- Aspect ratio changes the feeling and may be changed; `3:4` is not mandatory.

