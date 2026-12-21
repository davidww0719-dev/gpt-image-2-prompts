# GPT Image 2 Prompts

**GPT Image 2 Prompts is a library of 25 original, copy-ready prompts for OpenAI's GPT Image 2, each shown with the image we generated from it and grouped by use: product photos, wallpapers and illustrations, portraits, greeting cards, logos and lettering, and comics.** Every prompt was written by our team rather than collected from social media, and every entry lists the words to change and one thing to watch for.

- 25 prompts, 25 example images, 6 categories, all text-to-image
- **How the examples were made:** generated in October 2026 with OpenAI image generation through ChatGPT / Codex. Our records log the model as GPT Image 2; the backend model was not independently verified. Details in [About these prompts](#about-these-prompts).
- Plain-text prompts you can paste into any image tool. Results in other tools or models may differ from our examples.
- Text and images licensed under [CC BY 4.0](LICENSE)

## How to write a GPT Image 2 prompt: 6 rules we follow

1. **A GPT Image 2 prompt that keeps text readable: put the exact words in quotes and, when layout matters, name the font style and placement.** Then add "no other text".
2. **Say what must not appear.** Every prompt here ends with an exclusion line. All of them exclude logos; most also exclude watermarks, extra text or branded shapes, depending on the subject. In one of our background-swap tests, Nano Banana 2 added a brand nameplate to a vase that had none; a rerun on the same model with one extra line saying not to add any text, logos or nameplates that are not in the original did not (one run each, so treat it as a tip, not a guarantee).
3. **Leave room on purpose.** Wallpapers ask for a quiet area for the clock or icons; banners ask for empty space on one side for a headline.
4. **For realistic portraits, describe a fictional adult.** Give an age, clothing and light, ask for "both eyes and the entire face visible", and add "no resemblance to a celebrity".
5. **Set the aspect ratio in the tool.** Ratios used here: 1:1, 3:4, 4:3, 9:16, 16:9 and 3:2. The ChatGPT / Codex image setup we used offered no 4:5 option, so prompts written for 4:5 were generated at 3:4.
6. **"Pure white" is not always 255.** In one recorded background-swap run where we asked GPT Image 2 for a pure white #FFFFFF background, only 10.5% of the background we measured was exactly 255; the rest read 253–254. If a marketplace needs RGB 255, check the pixels and clean the background after generation.

## Categories

| Category | Prompts | What it covers |
|---|---|---|
| [Product Photos](prompts/product-photos.md) | 4 | Studio and catalog shots of unbranded products. Swap the product and surface; keep the 'No … logos' line so the model does not invent a brand. |
| [Wallpapers & Illustrations](prompts/wallpapers-illustrations.md) | 4 | Phone and desktop wallpapers plus illustration styles (paper-cut, etching, clay, colored pencil). Each prompt reserves a quiet area for clocks or icons. |
| [Portraits](prompts/portraits.md) | 3 | Realistic portraits of fictional adults. Each prompt specifies age, clothing and light, and asks for the whole face to be visible. |
| [Greeting Cards](prompts/greeting-cards.md) | 6 | Holiday cards with exact card text. The text is quoted and the prompt says 'no other text'. |
| [Logos & Lettering](prompts/logos-lettering.md) | 5 | Word marks and lettering studies spelling one exact word. Generic words only, no existing brands. |
| [Comics & Storyboards](prompts/comics-storyboards.md) | 3 | Environment sheets, expression sheets and multi-panel strips that ask for one consistent character. |

## Product Photos

Studio and catalog shots of unbranded products. Swap the product and surface; keep the 'No … logos' line so the model does not invent a brand.

### Handmade Soap Flat Lay

<img src="images/product-handmade-soap-flat-lay.webp" alt="GPT Image 2 example: Handmade Soap Flat Lay" width="360">

**Prompt**

```text
Create an original overhead product photograph of three unbranded handmade oat soap bars on ivory linen, with scattered oats and a small wooden tray. Show the cut texture clearly, soft morning side light, warm neutral colors, generous space between objects. No people, packaging text, logos, watermarks or recognizable branded shapes.
```

**Change these words**

- three unbranded handmade oat soap bars → your product and count
- ivory linen, scattered oats, small wooden tray → surface and props

**Watch out:** Keep 'generous space between objects' if you plan to crop for a marketplace square.

**Aspect ratio:** 1:1

### Trail Backpack Detail

<img src="images/product-hiking-backpack-studio.webp" alt="GPT Image 2 example: Trail Backpack Detail" width="360">

**Prompt**

```text
Photograph a single unbranded rust-orange hiking backpack standing on a pale stone studio plinth. Three-quarter view, believable woven fabric, visible stitching, straps and zipper pulls, soft directional light and a muted blue background. Keep the entire bag inside the frame. No people, labels, text, logos or recognizable branded design.
```

**Change these words**

- rust-orange hiking backpack → product and color
- pale stone studio plinth, muted blue background → set

**Watch out:** 'Keep the entire bag inside the frame' asks the model not to crop the straps; check the edges of the output anyway.

**Aspect ratio:** 3:4

### Sculptural Table Lamp

<img src="images/product-table-lamp-interior.webp" alt="GPT Image 2 example: Sculptural Table Lamp" width="360">

**Prompt**

```text
Create an original interior product photograph of an unbranded sculptural table lamp with a cream pleated shade and walnut base on a simple side table. Warm lamp glow against a cool dusk wall, realistic fabric and wood grain, restrained styling, empty space to the left. No people, lettering, logos or recognizable designer-product replicas.
```

**Change these words**

- sculptural table lamp with a cream pleated shade and walnut base → product
- cool dusk wall → room mood

**Watch out:** 'Empty space to the left' leaves room for a headline if you reuse the image as a banner.

**Aspect ratio:** 4:3

### Ceramic Bowl Collection

<img src="images/product-ceramic-bowls-catalog.webp" alt="GPT Image 2 example: Ceramic Bowl Collection" width="360">

**Prompt**

```text
Create a clean catalog photograph of three original handmade ceramic bowls in chalk white, clay pink and moss green, arranged at different heights on a seamless light-gray background. Show glaze variation and believable contact shadows, crisp edges, broad softbox lighting. No food, people, text, logos or recognizable branded patterns.
```

**Change these words**

- three handmade ceramic bowls in chalk white, clay pink and moss green → items and colors
- seamless light-gray background → backdrop

**Watch out:** Light gray, not white: if a marketplace needs pure white (RGB 255), clean the background after generation.

**Aspect ratio:** 1:1

## Wallpapers & Illustrations

Phone and desktop wallpapers plus illustration styles (paper-cut, etching, clay, colored pencil). Each prompt reserves a quiet area for clocks or icons.

### Paper-Cut Wildflower Meadow

<img src="images/wallpaper-paper-cut-wildflower-meadow.webp" alt="GPT Image 2 example: Paper-Cut Wildflower Meadow" width="360">

**Prompt**

```text
Create an original layered paper-cut illustration of a wildflower meadow with daisies, poppies, grasses and tiny butterflies. Visible paper edges and gentle cast shadows, coral, butter-yellow and sage palette, a calm pale sky occupying the upper third for phone icons. No people, lettering, logos, watermarks or existing characters.
```

**Change these words**

- daisies, poppies, grasses and tiny butterflies → subject
- coral, butter-yellow and sage → palette

**Watch out:** The pale sky in the upper third is there for phone icons; keep it if the image is a lock screen.

**Aspect ratio:** 9:16

### Deep-Sea Light Garden

<img src="images/wallpaper-deep-sea-light-garden.webp" alt="GPT Image 2 example: Deep-Sea Light Garden" width="360">

**Prompt**

```text
Create an original panoramic illustration of a deep-sea garden with translucent jellyfish, branching coral and drifting particles. Luminous cyan and violet against dark navy, delicate etched textures, spacious composition, one clear focal cluster on the right. Natural marine forms rather than humanoid characters. No words, logos, watermarks or references to existing fictional worlds.
```

**Change these words**

- translucent jellyfish, branching coral → scene
- cyan and violet against dark navy → palette

**Watch out:** 'One clear focal cluster on the right' keeps desktop icons on the left readable.

**Aspect ratio:** 16:9

### Tactile Color Waves

<img src="images/wallpaper-abstract-clay-waves.webp" alt="GPT Image 2 example: Tactile Color Waves" width="360">

**Prompt**

```text
Design an original abstract phone wallpaper made of flowing matte clay ribbons in terracotta, peach and dusty blue. Soft tactile surfaces, subtle studio shadows, smooth broad curves, quiet upper quarter with low detail for a clock. No objects from recognizable products, no people, letters, logos or watermarks.
```

**Change these words**

- matte clay ribbons → material
- terracotta, peach and dusty blue → palette

**Watch out:** 'Quiet upper quarter with low detail for a clock' asks for a calm area behind the lock-screen time.

**Aspect ratio:** 9:16

### Woodland Botanical Study

<img src="images/illustration-colored-pencil-botanical.webp" alt="GPT Image 2 example: Woodland Botanical Study" width="360">

**Prompt**

```text
Create an original colored-pencil botanical illustration of woodland mushrooms, fern fronds, acorns and fallen leaves arranged as an airy specimen composition on warm cream paper. Fine pencil grain, earthy reds and greens, balanced negative space. No specimen labels, words, people, logos, watermarks or existing storybook characters.
```

**Change these words**

- woodland mushrooms, fern fronds, acorns and fallen leaves → specimens
- warm cream paper → paper tone

**Watch out:** 'No specimen labels' keeps the sheet free of captions; add names later if you need them.

**Aspect ratio:** 3:4

## Portraits

Realistic portraits of fictional adults. Each prompt specifies age, clothing and light, and asks for the whole face to be visible.

### Ceramic Artist Portrait

<img src="images/portrait-ceramic-artist-environmental.webp" alt="GPT Image 2 example: Ceramic Artist Portrait" width="360">

**Prompt**

```text
Create an original realistic environmental portrait of a fictional Black woman aged about 45 in her pottery studio. She faces the camera with a relaxed smile, both eyes and her entire face clearly visible; her clay-marked hands rest below chest level. Shelves of simple bowls softly blurred behind her, natural side light. No text, logos, celebrity resemblance or face obstruction.
```

**Change these words**

- Black woman aged about 45 → person (keep 'fictional')
- pottery studio, shelves of simple bowls → workplace

**Watch out:** 'Both eyes and her entire face clearly visible' and 'hands below chest level' ask for hands to stay clear of the face; check the output before using it.

**Aspect ratio:** 3:4

### Silver-Haired Studio Portrait

<img src="images/portrait-silver-haired-studio.webp" alt="GPT Image 2 example: Silver-Haired Studio Portrait" width="360">

**Prompt**

```text
Create an original realistic studio portrait of a fictional white man aged about 65 with silver hair and a neatly trimmed beard, wearing a plain forest-green knit shirt. Head and shoulders, facing forward, entire face and both eyes unobstructed, charcoal background, gentle broad lighting and natural skin texture. No text, logos, accessories covering the face or resemblance to a celebrity.
```

**Change these words**

- white man aged about 65 with silver hair and a neatly trimmed beard → person
- plain forest-green knit shirt, charcoal background → wardrobe and backdrop

**Watch out:** Keep 'no resemblance to a celebrity' in every portrait prompt.

**Aspect ratio:** 1:1

### Outdoor Runner Portrait

<img src="images/portrait-outdoor-runner-sunrise.webp" alt="GPT Image 2 example: Outdoor Runner Portrait" width="360">

**Prompt**

```text
Create an original realistic waist-up portrait of a fictional Latina woman aged about 35 after a relaxed morning run on a coastal path. Plain cobalt athletic top, open sky, soft sunrise light, natural expression. Face turned toward the camera, both eyes and all facial features clear, hands below the face. No sunglasses, hats, text, logos, celebrity likeness or other people.
```

**Change these words**

- Latina woman aged about 35 → person
- coastal path, plain cobalt athletic top → place and outfit

**Watch out:** Written for 4:5; the ChatGPT / Codex image setup we used offered no 4:5 option, so it was generated at 3:4.

**Aspect ratio:** 4:5 (generated at 3:4)

## Greeting Cards

Holiday cards with exact card text. The text is quoted and the prompt says 'no other text'.

### Easter Paper Garden

<img src="images/card-easter-paper-garden.webp" alt="GPT Image 2 example: Easter Paper Garden" width="360">

**Prompt**

```text
Design an original Easter greeting card with a layered paper garden of tulips, pastel painted eggs and a small ordinary rabbit silhouette. Cream background, soft lilac and yellow accents, refined paper texture. Set the exact words “Happy Easter” prominently in readable hand lettering; no other text, logos, watermarks or recognizable fictional characters.
```

**Change these words**

- “Happy Easter” → your card text (keep the quotes)
- tulips, pastel painted eggs, rabbit silhouette → motifs

**Watch out:** Quote the exact words and add 'no other text'; every card in this set uses that pairing. Still check the spelling at full size.

**Aspect ratio:** 3:4

### Halloween Pumpkin Porch

<img src="images/card-halloween-pumpkin-porch.webp" alt="GPT Image 2 example: Halloween Pumpkin Porch" width="360">

**Prompt**

```text
Design an original Halloween greeting card showing a welcoming porch with carved pumpkins, autumn leaves and warm candlelight. Playful illustrated style, deep plum and orange palette, no people and no horror imagery. Include exactly “Happy Halloween” in bold readable lettering. No additional words, branded objects, logos, watermarks or existing characters.
```

**Change these words**

- “Happy Halloween” → card text
- deep plum and orange → palette

**Watch out:** 'No people and no horror imagery' keeps it family-friendly.

**Aspect ratio:** 3:4

### Thanksgiving Harvest Table

<img src="images/card-thanksgiving-harvest-table.webp" alt="GPT Image 2 example: Thanksgiving Harvest Table" width="360">

**Prompt**

```text
Design an original Thanksgiving greeting card featuring a still life of pumpkins, pears, wheat stems and a folded linen napkin on a wooden table. Warm ochre and burgundy watercolor, spacious cream border. Include the exact text “Happy Thanksgiving” and, beneath it, “With gratitude”. No people, additional wording, logos, watermarks or branded products.
```

**Change these words**

- “Happy Thanksgiving” / “With gratitude” → two lines of text
- pumpkins, pears, wheat stems → still life

**Watch out:** Two text lines are named in order (title, then 'beneath it'); keep that order when you swap them.

**Aspect ratio:** 4:3

### Valentine Letterpress Hearts

<img src="images/card-valentine-letterpress-hearts.webp" alt="GPT Image 2 example: Valentine Letterpress Hearts" width="360">

**Prompt**

```text
Create an original Valentine’s Day greeting card with two interlocking abstract paper hearts and a subtle letterpress impression on blush cotton paper. Burgundy and rose palette, restrained editorial layout, no people. Show exactly “Happy Valentine’s Day” in clear serif lettering. No additional text, logos, watermarks or references to existing characters or brands.
```

**Change these words**

- “Happy Valentine’s Day” → card text
- burgundy and rose, blush cotton paper → palette and paper

**Watch out:** Naming the type style ('clear serif lettering') helps the text stay readable.

**Aspect ratio:** 3:4

### Mother’s Day Flower Card

<img src="images/card-mothers-day-watercolor-bouquet.webp" alt="GPT Image 2 example: Mother’s Day Flower Card" width="360">

**Prompt**

```text
Design an original Mother’s Day greeting card with a loose watercolor bouquet of peonies, sweet peas and greenery tied with a plain ribbon, against warm white paper. Delicate botanical detail, ample breathing room. Include exactly “Happy Mother’s Day” and “Thank you for everything”. No people, other text, logos, watermarks or branded objects.
```

**Change these words**

- “Happy Mother’s Day” / “Thank you for everything” → card text
- peonies, sweet peas → flowers

**Watch out:** Small second lines can come out tiny; check them at full size before printing.

**Aspect ratio:** 3:4

### Father’s Day Lakeside Card

<img src="images/card-fathers-day-lakeside-canoe.webp" alt="GPT Image 2 example: Father’s Day Lakeside Card" width="360">

**Prompt**

```text
Design an original Father’s Day greeting card with an empty wooden canoe beside a quiet lakeside dock, reeds and soft morning reflections. Contemporary gouache illustration, navy and warm sand colors. Include exactly “Happy Father’s Day” and “Here’s to more adventures”. No people, additional wording, logos, watermarks or recognizable branded equipment.
```

**Change these words**

- “Happy Father’s Day” / “Here’s to more adventures” → card text
- empty wooden canoe, lakeside dock → scene

**Watch out:** 'No recognizable branded equipment' keeps outdoor gear logo-free.

**Aspect ratio:** 4:3

## Logos & Lettering

Word marks and lettering studies spelling one exact word. Generic words only, no existing brands.

### GROW Botanical Lettermark

<img src="images/lettering-grow-botanical-lettermark.webp" alt="GPT Image 2 example: GROW Botanical Lettermark" width="360">

**Prompt**

```text
Create an original flat vector-style lettering study using exactly “GROW” in uppercase. Integrate a small abstract sprout into the letter G while keeping every letter immediately readable. Forest green on warm white, balanced spacing, centered single composition. This is a generic word study, not an existing company identity. No other text, mockups, gradients, existing logos or watermarks.
```

**Change these words**

- “GROW” → your word (keep 'exactly' and the quotes)
- small abstract sprout in the letter G → the symbol and which letter

**Watch out:** A lettering study, not a trademark: check any word mark for conflicts before using it as a real logo.

**Aspect ratio:** 1:1

### NORTH Compass Type

<img src="images/lettering-north-geometric-wordmark.webp" alt="GPT Image 2 example: NORTH Compass Type" width="360">

**Prompt**

```text
Design an original geometric wordmark study spelling exactly “NORTH”. Use sturdy uppercase letterforms with a subtle original compass notch in the O, black and muted orange on white, crisp flat edges and clear small-size readability. Treat it as conceptual typography with no connection to an existing business. No other words, existing symbols, branded mockups, watermarks or copied logos.
```

**Change these words**

- “NORTH” → your word
- compass notch in the O → the detail and letter

**Watch out:** 'Clear small-size readability' pushes the model toward simple, sturdy letterforms.

**Aspect ratio:** 1:1

### FLOW Monoline Script

<img src="images/lettering-flow-monoline-script.webp" alt="GPT Image 2 example: FLOW Monoline Script" width="360">

**Prompt**

```text
Create an original monoline lettering design spelling exactly “FLOW”. Four connected yet clearly distinguishable uppercase letters, one continuous flowing stroke, deep blue on ivory, generous negative space, a clean flat graphic rather than a three-dimensional object. Generic lettering exercise, no existing brand reference. No extra text, icons, mockups, copied logos or watermarks.
```

**Change these words**

- “FLOW” → your word
- deep blue on ivory → colors

**Watch out:** 'Connected yet clearly distinguishable' balances script flow and legibility; drop it and letters may merge.

**Aspect ratio:** 1:1

### MAKE Cut-Paper Type

<img src="images/lettering-make-cut-paper-type.webp" alt="GPT Image 2 example: MAKE Cut-Paper Type" width="360">

**Prompt**

```text
Create an original typographic emblem spelling exactly “MAKE”, built from bold cut-paper letter shapes in cobalt, coral and yellow. Keep the four uppercase letters fully readable, use a compact rectangular arrangement on off-white, subtle paper grain with flat graphic lighting. No existing brand reference, additional words, sticker sheets, mockups, copied logos or watermarks.
```

**Change these words**

- “MAKE” → your word
- cobalt, coral and yellow → paper colors

**Watch out:** 'Flat graphic lighting' keeps it a graphic instead of a photo of paper.

**Aspect ratio:** 4:3

### Stay Curious Editorial Lettering

<img src="images/lettering-stay-curious-editorial.webp" alt="GPT Image 2 example: Stay Curious Editorial Lettering" width="360">

**Prompt**

```text
Design an original two-line hand-lettered composition reading exactly “STAY CURIOUS”. Use expressive cream serif lettering on a dark aubergine background, carefully balanced swashes that never hide a letter, subtle print texture, centered layout. A generic phrase poster mark with no existing brand reference. No other words, borrowed logos, characters, mockups or watermarks.
```

**Change these words**

- “STAY CURIOUS” → your two-line phrase
- cream serif on dark aubergine → colors

**Watch out:** 'Swashes that never hide a letter' is the guard against decorative strokes covering text.

**Aspect ratio:** 4:3

## Comics & Storyboards

Environment sheets, expression sheets and multi-panel strips that ask for one consistent character.

### Rooftop Greenhouse Cutaway

<img src="images/comic-rooftop-greenhouse-cutaway.webp" alt="GPT Image 2 example: Rooftop Greenhouse Cutaway" width="360">

**Prompt**

```text
Create an original comic environment sheet showing a rooftop greenhouse as one coherent cutaway view: potting bench, water tank, seed shelves, glass roof and an exterior stair. Clear spatial relationships, clean ink lines with muted green watercolor, daylight, no people. Leave all labels and signs blank. No text, logos, watermarks or elements copied from existing fictional settings.
```

**Change these words**

- rooftop greenhouse → location
- potting bench, water tank, seed shelves, glass roof, exterior stair → parts to show

**Watch out:** 'Leave all labels and signs blank' avoids garbled signage; add text later in an editor.

**Aspect ratio:** 16:9

### Adult Explorer Expression Sheet

<img src="images/comic-character-expression-sheet.webp" alt="GPT Image 2 example: Adult Explorer Expression Sheet" width="360">

**Prompt**

```text
Create an original six-expression comic character sheet of the same fictional adult woman aged 40, with short dark curls and a plain orange field jacket: neutral, joyful, puzzled, worried, determined and relieved. Arrange six equally sized head-and-shoulders views in two rows, consistent features and lighting, full faces and both eyes visible. No text, logos, face-covering accessories or existing character likeness.
```

**Change these words**

- adult woman aged 40, short dark curls, plain orange field jacket → character
- neutral, joyful, puzzled, worried, determined, relieved → six expressions

**Watch out:** Listing the six expressions in order and asking for 'two rows' requests a fixed grid; check that each cell holds one expression and the character stays the same.

**Aspect ratio:** 3:2

### Silent Repair Storyboard

<img src="images/comic-three-panel-repair-strip.webp" alt="GPT Image 2 example: Silent Repair Storyboard" width="360">

**Prompt**

```text
Draw an original three-panel horizontal comic with equal panels and clear gutters. The same fictional adult male mechanic aged 50 repairs a small plain desk fan: left, he examines the stopped fan; middle, he tightens its base screw with the fan unplugged; right, the reassembled fan runs and he smiles. Keep his full face visible, consistent clothing and workshop. No dialogue, sound effects, panel numbers, logos or existing characters.
```

**Change these words**

- adult male mechanic aged 50 → character
- repairs a small plain desk fan → the three beats

**Watch out:** Describe each panel left, middle, right; 'no dialogue, sound effects, panel numbers' keeps the strip text-free.

**Aspect ratio:** 16:9

## About these prompts

- **Who wrote them:** Ethan Chen, Pix2AI Labs. No prompt in this repository was copied from another prompt collection.
- **How the images were made:** each image was generated from the exact prompt above it in October 2026, using OpenAI image generation through ChatGPT / Codex. Our records log the model as GPT Image 2; the backend model was not independently verified.
- **Source:** the same prompts are used as ready-made templates at https://image2ai.cloud/templates
- **License:** text and images are under [CC BY 4.0](LICENSE). You can reuse and adapt them, including commercially, with attribution.
- **Corrections:** if a prompt does not reproduce for you, open an issue with the prompt title and your settings.
