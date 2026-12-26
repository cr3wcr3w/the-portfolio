# Blog Cover Image Prompt

Use this prompt when creating a cover for a blog post. Replace the bracketed fields and follow any image-specific instructions from the author.

```text
Create a 1200 × 675 px (16:9) cover illustration for blog post [POST NUMBER], titled “[POST TITLE]”.

The article is about: [TOPIC].
Show this idea through one clear visual metaphor: [VISUAL CONCEPT].

Make it feel like a thoughtful modern newspaper or magazine illustration, consistent with the existing covers in src/assets/blog-*.svg. Use clean editorial vector shapes, crisp linework, strong visual hierarchy, and generous whitespace. Keep the composition balanced and readable at thumbnail size. Use only a few short labels when they materially improve understanding; do not put paragraphs or dense text in the image.

Use the same warm paper background (#F5F2EA) and subtle gray texture/rules (#C9C5BB) as the other blog covers. Keep the background treatment consistent from cover to cover. Use black/charcoal (#171717) and muted gray (#686868) for the main artwork. Add accents only where they clarify meaning: muted red (#9E2929) for warnings or important actions, blue (#2B5F8A) for information or process, and green (#3F6B45) for success or valid states. Use accents sparingly, ensure text remains legible, and do not rely on color alone to communicate meaning. On dark surfaces, use lighter tints from the same color family for contrast. If the author requests monochrome or another specific palette, follow that request instead.

Avoid photorealism, gradients, heavy shadows, saturated colors, prominent patterns, decorative clutter, and generic stock imagery. Do not include unrelated labels, fake UI, logos, or watermarks.

Output a standalone SVG with width="1200", height="675", and viewBox="0 0 1200 675". Include an accessible <title> and <desc>. Do not use scripts, external resources, or embedded raster images. Keep all important artwork and text inside the canvas with comfortable margins.

Save it as src/assets/blog-[POST NUMBER]-[short-topic].svg and set the matching Markdown post's heroImage to that asset.
```

Before finishing, compare the result with nearby covers and verify the SVG builds as a blog hero image.
