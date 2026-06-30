# [BRAND_NAME] — Instagram Branding System
Premium self-adhesive Alcantara automotive interior wrap. Generated via Higgsfield (`marketing_studio_image`, 1k, 2 credits/image).

**Budget used:** 20 images × 2 credits = 40 credits spent of 75 → **~35 credits remaining.**

## 1. Finalized Visual Direction
Dark charcoal/anthracite studio backgrounds, single-source dramatic side or cinematic light, subtle cool silver rim highlights, deep matte blacks, photorealistic suede microfiber texture, centered hero compositions with generous negative space for text overlay, no clutter, no bright colors, no logos/text baked into images (add text in Canva/Photoshop per post). Reference: `branding-direction/01_brand_direction_hero.png` — use this as the north star for any future generation prompts.

**Core prompt skeleton to reuse for new assets:**
> "[subject], dark charcoal/anthracite studio or cabin background, soft directional studio lighting with subtle silver rim highlights, cinematic minimal luxury automotive product photography, ultra-realistic suede microfiber texture, shallow depth of field, clean negative space for text overlay, photorealistic, 8k commercial quality, no text, no logo, no watermark"

## 2. Asset Inventory (20 generated masters)

| # | File | Category | Description | Intended Use |
|---|------|----------|-------------|---------------|
| 1 | branding-direction/01_brand_direction_hero.png | Foundation | Upright roll, dramatic side light, deep black bg | Brand mood reference, profile/bio imagery |
| 2 | product-shots/01_hero_front.png | Product | Front-on symmetrical roll, e-commerce framing | Catalog/shop, website, link-in-bio |
| 3 | product-shots/02_side_angle.png | Product | 3/4 side angle, edge lighting | Feed post, carousel slide |
| 4 | product-shots/03_unrolled_section.png | Product | Roll with cascading unrolled section | Feed post, shows material drape |
| 5 | texture-details/01_macro_texture.png | Texture | Extreme macro suede weave | Reels cover, texture-focused post |
| 6 | texture-details/02_rolled_edge.png | Texture | Rolled edge cross-section | Detail post, quality-proof content |
| 7 | use-cases/01_headliner.png | Use-case | Roof/headliner application | Use-case post, carousel slide |
| 8 | use-cases/02_door_trim.png | Use-case | Door trim insert | Use-case post |
| 9 | use-cases/03_dashboard.png | Use-case | Dashboard trim | Use-case post |
| 10 | use-cases/04_center_console.png | Use-case | Center console | Use-case post |
| 11 | use-cases/05_pillar.png | Use-case | A-pillar trim | Use-case post |
| 12 | before-after/01_door_trim.png | Before/After | Split door trim transformation | Reels cover, carousel, story |
| 13 | before-after/02_dashboard.png | Before/After | Split dashboard transformation | Reels cover, carousel, story |
| 14 | instagram-posts/01_hero_post.png | IG Post | Hero shot, top negative space | Feed hero post w/ headline text |
| 15 | instagram-posts/02_usecase_lifestyle.png | IG Post | Multi-surface cabin lifestyle shot | Feed post, "why Alcantara" content |
| 16 | instagram-stories/01_story_background.png | Story | Vertical, roll lower-third, top space | Story template base for all CTAs |
| 17 | reels-covers/01_premium_texture.png | Reels Cover | Vertical macro texture, bottom space | "Premium texture" reel topic |
| 18 | reels-covers/02_before_after.png | Reels Cover | Vertical split before/after | "Before/after" / "installation" reel topic |
| 19 | carousel-covers/01_where_can_it_be_applied.png | Carousel Cover | Roll + faint surface silhouettes | "Where can it be applied" carousel opener |
| 20 | ad-creatives/01_premium_hero_ad.png | Ad/Promo | Cinematic single-shaft-light hero | Paid ad creative, premium-feel angle |

## 3. How the Remaining Brief Categories Are Covered (Template Reuse, No Extra Credits)
The full brief asked for 150+ unique images; at 2 credits/image and a 20-image cap, this set instead delivers one strong master per category plus the most-reused shots (use-cases got 5, since that's the highest-value pillar). Everything else in the brief is produced by **relabeling/recropping these masters** in Canva, Figma, or Photoshop — not by generating near-duplicates:

- **Highlight covers (10 needed):** Use `branding-direction/01_brand_direction_hero.png` or `texture-details/01_macro_texture.png` as a base circle crop; drop a simple white-line icon (roof, door, dash, etc.) + label per topic. One base, ten relabels.
- **Extra IG post variants (benefit posts, offer/sale, "new arrival"):** Reuse `instagram-posts/01_hero_post.png` and `product-shots/*` with different headline/badge text overlays.
- **Extra story variants (promo, swipe-up/CTA, close-up):** Reuse `instagram-stories/01_story_background.png` and crop `texture-details/*` to 9:16 with different CTA text.
- **Extra reels covers (roof lining, dashboard, door trims, "why Alcantara"):** Crop `use-cases/*` (already dark/premium) to 9:16 and add a title bar.
- **Extra carousel covers:** Crop any `use-cases/*` or `before-after/*` to 1:1/4:5 with a new headline.
- **Extra ad creatives (transformation, use-case-specific, offer):** Reuse `before-after/*` and `use-cases/*` directly — they're already ad-ready.
- **Templates (Section L):** Each category above functions as its own template — same composition, swap only the text layer.

## 4. How to Use on Instagram
- **Feed:** Alternate product shots, texture macros, and use-case shots to keep the grid visually varied but tonally consistent (always dark/charcoal, never bright).
- **Stories/Reels:** Use the negative-space masters (#16–18) as backgrounds; add text/CTA in-app or via Canva.
- **Carousels:** Open with #19 (the "where applied" cover), follow with use-case shots (#7–11), close with a before/after (#12–13).
- **Ads:** Lead with #20 or a before/after for transformation-angle campaigns.
- Keep all text overlays in a bold modern sans-serif, minimal, white or silver on the dark backgrounds — never busy or playful.

## 5. Reusable Generation Instructions (for future expansion)
1. Always start from the **core prompt skeleton** above and swap only the `[subject]` clause.
2. Use `marketing_studio_image` model, 1k resolution, 2 credits/image (confirm with `get_cost:true` before any new batch).
3. Aspect ratios: 1:1 or 4:5 for feed/carousel, 9:16 for stories/reels.
4. Keep palette restricted to black/charcoal/anthracite/silver — reject any output that introduces bright colors or busy backgrounds.
5. For new use-cases, follow the pattern: "[surface] wrapped in dark charcoal Alcantara suede, [cabin type] interior, soft ambient/cinematic lighting, dark refined automotive tones, photorealistic, no text, no logo, no watermark."
6. Batch in groups of 4-5 parallel calls, poll via job status, download immediately to keep credit spend visible and avoid losing URLs (assets expire if not saved).
