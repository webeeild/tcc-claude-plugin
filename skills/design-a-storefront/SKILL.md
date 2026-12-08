---
name: design-a-storefront
description: Designs or redesigns a creator's store on The Creators Company so it looks made by a good designer, using the store design tools (presets, design tokens, in-place edits, a mobile pass, review and preview). Use when the person asks to design, redesign, restyle, refresh or fix the look of their store, home page, product page, sales page, about page, link-in-bio page, header or footer; to change colours, fonts or spacing; to make the store look professional or less generic; to fix how it looks on phones; or to build a whole new store look from a starter theme.
---

# Design a storefront

This skill turns a creator's store into pages that look made by a careful designer, not a template generator. It covers the tool workflow on The Creators Company connector and the design judgment behind each choice.

Every tool named here belongs to The Creators Company connector. If those tools are not available, tell the person to connect The Creators Company connector (on the plugin page under Connectors, or in their app's connector settings) and stop.

Related skills, used instead of repeating them here:
- `write-like-a-person` for every word that goes on a page, in English or Arabic.
- `sell-a-product` for the product's own description, price and status.
- `build-a-course` for the curriculum a course page shows.
- `launch-my-store` for the whole first-time setup, where design is one step.
- `run-my-community` for community pages and the community's own text.
- `weekly-store-check-in` for reading sales and traffic after a redesign.

## Rules that never bend

1. **Every design edit is a draft.** Nothing changes for visitors until the person publishes the theme in the dashboard. You cannot publish. Say so in every report.
2. **`undo-theme-change` reverts your last change.** Use it the moment an edit goes wrong, instead of patching on top.
3. **Never invent proof.** No testimonials, ratings, student counts, logos or "as seen in" that the person did not give you or that `list-reviews` does not return. An empty proof slot is removed, not filled.
4. **Let the store show prices.** Use the live elements (`fn.price`, `fn.buy-buttons`, product lists) so a price change shows everywhere at once. When a button or line must name the price ("Enrol for USD 79"), copy it exactly from `get-product` (cents: 7900 is USD 79.00), write it the way the store shows it, and tell the person that this text won't follow a later price change.
5. **No subscription, instalment or bundle wording.** Every sale on the platform is a one-time payment.
6. **Ask before** `activate-theme` (it changes the live look at once), before converting a page out of section format, and before any price change or a discount of 50% or more (that belongs to `sell-a-product`, but the rule holds here too).
7. **Deleting a page** (`delete-page`) needs the person's confirmation in a form. If the app can't show one, the call is refused: tell the person what you would delete and that they can do it in the dashboard. Hiding a section is usually the better move anyway.

## Step 1: Find the store and read its design

1. If the person has more than one store, or you are not sure which one they mean, call `list-stores` and ask. Pass that store as `store` on every later call. Skip stores with `available: false` and tell the person why. On a `read_only: true` store, explain that edits are blocked on that plan.
2. Call `get-store-design`. Note:
   - the live theme and any other themes,
   - each template's `format`: `sections` (older format) or elements,
   - whether the theme has design tokens (`design_tokens`),
   - the editor link (`links.editor`) and the draft link (`links.preview`), which go in your final report.

   If it says the store is still on the classic page builder (`uses_theme_system: false`), none of the design tools work yet. Tell the person, and with their yes run `convert-store-design` with `dry_run: true` first, then without it. The store looks the same afterwards.
3. Call `get-template` with `template` set to the page you will work on (`home`, `product`, `page/<slug>`, `header`, `footer`). Read the outline and the element ids. (`get-template`, `preview-design`, `review-design`, `polish-design` and `update-template` take the page as `template`; the element tools such as `set-template-nodes`, `add-node`, `update-node`, `move-node` and `fix-for-mobile` take it as `document`.)

**If the page is in section format**, these tools cannot edit it. Tell the person there are two paths:
- small changes: they make them in the theme editor (give the link);
- a new design: you rebuild the page, its header and its footer together as elements.

Rebuild only when they say yes to a new design. Then call `set-template-nodes` with `convert: true` for the page, and in the same turn for `header` and `footer`, carrying over their real text, images and links.

## Step 2: Learn the creator before choosing anything

A good design starts from the person and their buyers, not from a style. Gather this first, from the tools and then from the person:

- **What they sell and to whom.** `list-products` (and `list-communities` if relevant), `get-store-settings` for name, subtitle, language and social links.
- **What already exists.** Logo, photos and product images: `list-store-images`, `get-theme-settings` (current fonts, schemes, tokens).
- **Real proof.** `list-reviews` for reviews that can appear on the page.
- **Language.** Is the store English, Arabic or both? Bilingual stores need every check in both, and Arabic pages read right to left.

Then pick a direction in one or two sentences and say it back to the person before building. Example:

> Direction: warm and quiet, like a good cookbook. Paper-white background tinted toward the terracotta in your logo, one serif display face for headings, your own kitchen photos large, prices plain next to each button.

**When to ask and when to decide:**
- Ask about facts only the person has: who the buyers are, which product matters most, whether they have photos, any proof they can share, colours they must keep.
- Decide the craft yourself: type scale, spacing, section order, scheme alternation, button style. Don't hand the person a menu of five fonts. Make a choice, show it in a preview, and change it if they push back.
- If the person gives a strong brief ("dark, bold, like a gym brand"), follow it, and still apply the restraint rules below.

## Step 3: Set the look once

Set the brand in the theme so every element inherits it. Don't style elements one by one.

1. **Colour.** Take one anchor hue from the logo, the creator's work or their photos. Call `generate-color-schemes` with `colors: {primary: "<hex>"}` and `preview_only: true` first, check the contrast notes, then run it again without `preview_only`. Two or three schemes carry a whole store: a base, a muted alternate, and a brand scheme for one closing call to action. Patch a single scheme with `update-color-scheme`.
2. **A ready-made look**, if one fits the direction: `list-theme-styles`, then `apply-theme-style` with `style`. Only free styles and ones the store owns can be applied. Content is not touched.
3. **Fonts and tokens.** `update-theme-settings` with `values` (for example `{"font_heading": "Cairo"}`), and on token themes a `design` patch for spacing, radius and motion. Store-wide calm motion: `design: {"motion": {"level": "subtle"}}`. Upload a licensed font with `upload-theme-font` only when the person has the web rights.

Font choice:
- Two families at most: a display face with some character and a body face that reads well. One family at strong weight contrast also works.
- Don't use one default sans (Inter, Roboto, Open Sans, system UI) for everything. It reads as "no one decided".
- Pick only from the fonts `get-theme-settings` lists for this theme.
- Arabic needs a face built for Arabic. Body: Vazirmatn, Noto Sans Arabic, IBM Plex Sans Arabic, Estedad. Headings and body: Cairo, Alexandria. Never a calligraphic face (Aref Ruqaa, Reem Kufi, Amiri) for body text or buttons. `get-theme-settings` shows which fonts support Arabic.

## Step 4: Plan the page, then assemble from presets

1. Pick the matching recipe in `references/page-recipes.md` (home, course sales page, digital download, community, about, link-in-bio). Read it before planning.
2. Call `suggest-page-outline` with a specific `goal` ("sell my 6-week watercolour course to beginners", not "course page") and `page_type` (`home`, `page` or `product`). Each section in its reply names a library design in `design`, and `nodes_json` lists them ready for `set-template-nodes`. Ignore `payload` and `payload_json`; they are the section format, for the dashboard. The outline is generic: it can suggest a logo row, a stats row or testimonials. Drop every section the creator has no real material for before you build.
3. Find designs with `list-presets`. Search by `query` ("split hero", "curriculum", "faq") or by `category`: `banners`, `courses`, `products`, `creator`, `social_proof`, `text`, `trust`, `card`, `layout`, `community`, `advanced`. There is no `hero` category; search heroes with `query` or `banners`. `get-preset` shows a preset's elements.
4. Assemble:
   - a whole new page: `set-template-nodes` with `document` and `nodes` (presets as `{"preset": "<handle>"}` mixed with your own elements), `mode: "replace"`;
   - one new section on an existing page: `add-node` with `preset` and `position` (`"after:<id>"`);
   - a new element type you haven't used: check its props first with `list-node-types` filtered by `type`.
5. Keep the required parts each page type needs. They are locked against removal:
   - product page: `fn.buy-buttons`
   - products list and blog: a `repeater` with `main: true` (first child is the card, second the empty state)
   - article: `fn.article-body`; community: `fn.community-join`; privacy and terms: `fn.legal-content`
   - header: `fn.logo`; footer: `fn.legal-links` and `fn.copyright`

For a whole new store look, work in a separate theme so the live store stays untouched:
1. `list-starter-themes` and pick the closest (`studio`, `academy`, `coach`, `link-shop`).
2. `create-theme` with `name` and `starter`. The new theme is unpublished. Pass its name as `theme` in every later call.
3. Set the look (Step 3), then `set-template-nodes` for `home`, `header`, `footer`, then `product`, `products`, `blog` and `article`.

## Step 5: Write real content into every element

Presets arrive with sample text and sample images. Replace all of it.

- Write the words with `write-like-a-person`. Headlines name a result, in 7 words or fewer where possible. Buttons are a verb plus an object, with the price where it fits ("Enrol for USD 79").
- Use `update-node` with `node` and `props`. On a bilingual store, pass text as `{"en": "…", "ar": "…"}`, or set `language` to write one side and keep the other.
- Images: the creator's own photos and real screenshots. Find them with `list-store-images`, or bring one in with `upload-theme-media` from a public URL (it returns a media id; image props take `{"image": <id>}`). Write alt text that says what is in the picture.
- Links: take valid values from `list-link-targets` (`product:<slug>`, `page:<slug>`). Menus go through `save-menu`.
- If a section has no real material (no reviews, no photos of students' work), remove it with `remove-node`, or hide it with `update-node` and `hidden: true` if it is a locked part. Don't keep it with placeholder copy.

## Step 6: Edit in place

Changing part of a page never means rebuilding it.

A typical in-place edit, a hero headline and its phone size:

```json
{"document": "home", "node": "<id from get-template>",
 "props": {"text": {"en": "Paint loose landscapes in 6 weeks", "ar": "ارسم مناظر طبيعية حرّة في 6 أسابيع"}, "tag": "h1", "balance": true},
 "style": {"type": "@type.h1"}}
```

Then the same `node` with `bp: "mobile"` and only what differs on phones. Text elements take `text`, `tag` and `maxWidth` (in characters; 60 keeps body copy readable). Buttons take `label`, `link` and `variant`. Check any other type's props with `list-node-types` and `type`.

- Reorder: `move-node` with `position`, or `to_parent` to move into another container.
- Group siblings: `wrap-nodes` (and `unwrap: true` to reverse).
- Repeat a block: `duplicate-node`.
- Exact values before a fine change: `get-node`.
- Style with tokens only: `"@color.primary"`, `"@color.muted-foreground"`, `"@space.lg"`, `"@gap.md"`, `"@type.h1"`, `"@type.lead"`, `"@radius.md"`, `"@shadow.card"`. Never a hex value, never an HTML or CSS string. Tokens keep dark mode and future rebrands working; literal values break both, and `review-design` flags them.
- Motion: at most one entrance moment on a page, through `set-node-motion` with a preset such as `@motion.fade` or `@motion.rise`, `@dur.base` and `@ease.out`. Content is simply there; it doesn't perform.
- A design worth reusing across pages: `save-preset` with `node` and `name`. Shared presets are edited on `document: "preset/<handle>"` and every instance follows.

## Step 7: Design judgment

What good looks like on a creator store:

**Hierarchy.** Each page has one job and one primary action. The first screen answers three questions: what this is, who it's for, and what it costs or what to do next. The primary button is the most visible thing after the headline. A second action, if any, is quieter (outline or link style).

**Type scale.** About five sizes per page on a steady ratio near 1.25. One H1 per page, then h2 and h3 in order. Display headlines top out around 88 px on desktop, smaller on phones. Body at least 16 px with line height 1.5 to 1.65, and a line length of 45 to 75 characters. Arabic body runs taller, around 1.8, and Arabic is never letter-spaced. No justified text, no all-caps paragraphs, no italic words inside headlines.

**Spacing rhythm.** Group related things tightly and separate groups generously. Put more space above a heading than below it. Vary section padding (a tight band next to a roomy one) using the `@space` tokens; identical padding on every section reads as a template. Text blocks don't stretch to full width; images can.

**Colour with contrast.** Accent goes on the primary button, links, focus and one highlight, nothing else. Body text at least 4.5:1, large text at least 3:1. Use the scheme's tinted near-black and paper-white, never pure `#000` on `#fff`. Grey text on a coloured background usually fails; use the scheme's muted foreground.

**Real imagery.** A real image in the hero and in at least one more section. The creator's face, hands, workspace, finished work and real screenshots of the course player, template or PDF pages beat any stock photo. A text-only page looks unfinished.

**Restraint.** One decorative treatment per page at most. Break the symmetry at least once: not every section centred. Centre only short statements. Keep a page to about 10 sections or fewer; merge or cut beyond that.

Before you build each section, check it against `references/slop-patterns.md`. Read that file once per job, before Step 4. It lists what makes a page look machine-made (gradient blobs, three icon cards, eyebrow labels, fake stats, emoji icons and more) and what to do instead.

Common mistakes:
- Filling every slot a preset offers. A preset is a starting point; delete what the creator has no material for.
- Rebuilding a page with `set-template-nodes` to change one section. Use `update-node`, `move-node` or `add-node`.
- Styling a single button with a literal colour to "make it pop". Change the scheme or use `@color.primary`.
- Designing at desktop and hoping phones work. Creator traffic mostly arrives from social apps on a phone, so check phones first.
- Reporting before looking at a screenshot.

## Step 8: Mobile pass

Run this on every page you touched.

1. `fix-for-mobile` with `document` and `apply: true`. It turns rows into columns, cuts grid columns, steps down display sizes and spacing, and puts the main image first. Values already set for mobile are kept.
2. `preview-design` with `template` set to the page and `devices: ["mobile"]`.
3. Refine with `update-node`, `node`, `bp: "mobile"` and the `layout`, `place` or `style` change.

On a phone, check that:
- nothing scrolls sideways and no button wraps to two lines;
- the hero headline is two or three lines at most;
- the price and the buy button are visible without hunting;
- tap targets are comfortable to hit;
- images are cropped well for a portrait screen.

## Step 9: Review, preview, fix, repeat

1. `review-design` with `template` set to the page (or leave it out to check every page). Fix every high finding: contrast, placeholders, missing alt text, dead links, more than one H1, fixed colours, wrong-language text, empty sections, one-item lists.
2. `polish-design` when schemes don't alternate or padding overrides pile up. It is one undo step. Run `review-design` again after it.
3. `preview-design` at `devices: ["desktop", "mobile"]`. For a bilingual store add `locales: ["en", "ar"]`; if the theme has dark mode add `modes: ["light", "dark"]`. At most 4 screenshots per call, so split the calls. For a product page pass `resource: "product:<slug>"`. Use `node` to shoot one element up close.
4. Look at each screenshot against the slop patterns and the checks above. Fix, then preview again. Stop when a fresh look finds nothing to fix.

If something went wrong several steps back, `get-theme-history` lists versions, `restore-theme-version` goes back to one, and `discard-theme-changes` throws away all drafts (it keeps them as a version first). Ask before discarding work the person may want.

## Step 10: Report

Keep it short:
- what changed, page by page, in plain words;
- anything you left out on purpose and why ("no reviews yet, so there is no proof section");
- anything the person needs to supply (photos, a real testimonial);
- the editor link from `get-store-design` and the draft link from `preview-design`;
- the line: "This is waiting in the draft. Publish the theme in your dashboard when you're happy with it."

Example report:

> I rebuilt the home page around your watercolour course. The hero now leads with "Paint loose landscapes in 6 weeks", your own painting on the right and an "Enrol for USD 79" button. Below it: your three products from the live product list, a short "why learn from me" block with your studio photo, and your four real reviews. I left out the newsletter section because there's no free download yet. Phones get a single column with the button under the headline.
>
> Preview: <draft link>. Editor: <editor link>.
> This is waiting in the draft. Publish the theme in your dashboard when you're happy with it.
