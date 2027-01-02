# Changelog

## Unreleased

- Add Brown Butter Lemon Pancakes: boxed mix with brown butter, lemon, and vanilla, under a strained raspberry-blueberry sauce topped up with maple syrup.

- Structured data names the author in full, Antonio Rodríguez Martínez, the same as antoniwan.online and the other sites. The pages still say Antonio.

- Ingredient group labels such as "The mix:" and "El pollo:" no longer show up as ingredients, or stuck to the end of one, in the recipe JSON, the recipe structured data, and the home page search. The recipe pages look the same.

- Add Beef and Chicken Heart Burgers: ground beef, chicken hearts, and bacon on brioche, with the smash version in the notes.

- Add Pan-Fried Salmon Alfredo Spaghetti, the first recipe written for Cookbook instead of copied from Notes. The build check now requires every migrated recipe to be present and counts the feed from the recipe list, so a new recipe no longer needs a migration record.

- Pin a kitchen notice over the book on the first visit: the cookbook is still in the oven, browse at your own peril. It speaks Spanish on Spanish recipes, closes with its button, the ×, Escape, or a tap outside, and stays closed after that. The screensaver waits while it is open.

- Say each thing once. Drop the labels that repeated the page titles, the recipe count in the home intro, the visible recipe breadcrumb, the "Recipe photo to come" label on every card, the second "Made to be used" page, the 404's extra sentence, and the footer's second wordmark and Antonio link. Tighten the About page.
- Phones read top to bottom. The header fits on one line, page numbers and mid-page shelves are gone, recipes open with the title and then the photo, ingredients, method, and notes, and the home page lists recipes as compact rows instead of full-width tiles.

- Redesign Cookbook as an open book. The site is the book: every page is a two-page spread from edge to edge of the screen, the header and footer are its running head and foot, and each page has a page number. It has graph paper, big Bricolage Grotesque titles, Newsreader for reading, and photo cards. The home page keeps search and filters on the left page while the recipes scroll on the right. Recipe pages put the photo, quantities and ingredients on the left page and the title, method and a taped Notes card on the right. Quantities start collapsed.
- Draw each ingredient. Checklist lines get a hand-drawn ingredient beside them (garlic, recao, ajíes, salt, and 20 more), matched in English and Spanish.
- The garlic and strawberry leave notes. The home page suggests starting with sofrito.
- Tap the step you're on and it stays marked while you cook; the strawberry's note says which step you're on.
- Add a home page screensaver. After a minute without input, the book opens full screen to the recipes that have photographs. Any movement, tap, or key closes it; `?idle=off` turns it off and `?idle=now` shows it at once.

- Send the site's uncaught script errors to Stats, shown in its Errors tab (Umami 3.5.0). Umami strips emails, tokens, and query strings from each report.

- The home page answers a request for Markdown (`Accept: text/markdown`) with the site's `llms.txt` as `text/markdown`, and both versions of the home page carry `Vary: Accept`. Browsers still get the HTML page.
- Agents that ask for Markdown (`Accept: text/markdown`) at an address with no page now get a short Markdown 404 that links to `/llms.txt`, the sitemap, and the home page. The status stays 404, and browsers get the same HTML 404 page as before.

- Add the shared coding standards (antoniwan/ai `shared/standards` v1): `.editorconfig`, LF line endings, Prettier, ESLint correctness rules, and no unused locals or parameters. CI now fails on unformatted code or a lint error.

- Count each call to action in Stats as a `cta` click event with a `label`: Browse recipes, the recipe filters and Clear filters, kitchen mode, Print, the multipliers, Copy ingredients, Reset checklist, the language link, and the footer links. One that leaves the site also carries `to` and `url` instead of a second `outbound` event. Tasteless lists every label beside the site's views, so the unused ones can go.

- Count visits in Stats, the self-hosted Umami shared with antoniwan.online, next to Vercel Web Analytics: no cookies, no stored IP addresses, Do Not Track respected. Clicks to other sites are recorded as an `outbound` event. It loads only when the build has `PUBLIC_UMAMI_HOST` and `PUBLIC_UMAMI_WEBSITE_ID`.

- Add a photo rulebook with reasons and practice drills, a keep, edit, or retake scorecard, recipe writing rules, and a photo and layout audit.

- Add Vercel Web Analytics to every page.

- Let readers collapse quantity controls while keeping the selected multiplier visible.
- Collapse quantity controls when kitchen mode starts.
- Use a pearl-white paper texture and remove decorative borders and panel backgrounds.
- Clarify the homepage note about fun, curiosity, creative direction, and personal expression.

- Add a recipe-specific photography checklist for all 28 dishes, with 26 missing covers and two optional cover refreshes.

- Move the Patatas y Batatas Bravas preparation photograph into method step 3 and use the pattern as its cover.

- Restrict recipe photographs to confirmed original images; use placeholders for third-party and unverified images, including social previews.

- Replace illustrated recipe covers with a shared picnic-cloth placeholder until actual photographs are available.
- Keep decorative placeholders out of Recipe image markup and expose photo availability in recipe JSON.

- Add a personal homepage note about curiosity, creative freedom, and the pleasure of making things.

- Simplify the homepage label and replace footer attribution with an aside while retaining authorship in metadata.

- Apply a reversible warm, muted palette treatment to recipe cards and covers without changing mascot colors or original assets.

- Compact the recipe toolbar and give quantity controls a dedicated panel.
- Add half-batches, custom multipliers, original-amount comparisons, and ingredient copying.
- Scale ranges, optional amounts, and explicit equivalents while flagging ambiguous numeric lines for review.
- Preserve the original recipe data and include the active multiplier when printing scaled ingredients.

- Document the recipe photography direction, capture workflow, and 28-dish completion checklist.

- Replace decorative asterisks and wordmark punctuation with garlic and strawberry icons.
- Add the angry garlic to caution and missing-result states.
- Add named, linkable method steps and structured equipment.
- Add recipe gallery, breadcrumb, and site identity structured data.
- Expose supported recipe yields, total durations, categories, and regional tags.
- Test structured data and document the source of each added recipe fact.

## 0.1.0 — 2026-10-16

- Establish the Astro cookbook and its public recipe collection.
- Preserve published recipe bodies, image credits, and translation relationships.
- Add browsing, search, kitchen controls, printing, and machine-readable recipes.
- Introduce garlic and strawberry companion mascots.
