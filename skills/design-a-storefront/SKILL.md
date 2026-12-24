---
name: design-a-storefront
description: Designs or redesigns a creator's store on The Creators Company with the store design tools (presets, design tokens, in-place edits, a mobile pass, review and preview). Use when the person asks to design, redesign, restyle or fix the look of their store, home, product, sales, about or link-in-bio page, header or footer; to change colours, fonts or spacing; to make the store look less generic; to fix it on phones; or to build a new store look from a starter theme. First-time setup goes to launch-my-store, product copy and prices to sell-a-product.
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

1. **Every design edit is a draft, except store data.** Nothing in a theme changes for visitors until the person publishes it in the dashboard. You cannot publish. Say so in every report. Menus, page settings and store settings are not theme drafts: `save-menu`, `update-page` (title, address, SEO) and `update-store-settings` change the live store at once (see Step 5).
2. **`undo-theme-change` reverts your last change.** Use it the moment an edit goes wrong, instead of patching on top.
3. **Never invent proof.** No testimonials, ratings, student counts, logos or "as seen in" that the person did not give you or that `list-reviews` does not return. An empty proof slot is removed, not filled.
4. **Let the store show prices.** Use the live elements (`fn.buy-buttons`, `fn.price`, product lists) so a price change shows everywhere at once. `fn.buy-buttons` already shows the price and the payment line, so don't put `fn.price` beside it. When a button or line must name the price ("Enrol for USD 79"), copy it exactly from `get-product` (cents: 7900 is USD 79.00), write it the way the store shows it, and tell the person that this text won't follow a later price change.
5. **No subscription, instalment or bundle wording.** Every sale on the platform is a one-time payment.
6. **Ask before** `activate-theme` (it changes the live look at once), before `save-menu` on a menu the live store uses, before converting a page out of section format, before working in an existing theme whose drafts you would overwrite, and before any price change or a discount of 50% or more (that belongs to `sell-a-product`, but the rule holds here too).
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
4. **Check which page visitors really see at `/`.** A store can set one of its own pages as the homepage, and then the `home` template never renders. `get-store-design` doesn't say so. Signs: `preview-design` of `home` shows an empty body or none of the content you built, or `list-link-targets` shows a page linked to `/`. If so, design `page/<that page's slug>` instead and tell the person why. If `get-template` answers that the theme has no such template yet, the connector cannot create one: tell the person, give them the editor link, and work on templates that exist.

**If the page is in section format**, these tools cannot edit it. Tell the person there are two paths:
- small changes: they make them in the theme editor (give the link);
- a new design: you rebuild the page, its header and its footer together as elements.

Rebuild only when they say yes to a new design. Before converting, call `get-template` with `detail: "full"` on the page, `header` and `footer`, and write down every text, image, link and announcement bar you must carry over. Converting does not carry them for you, and parts with no element equivalent (an announcement bar, for one) are dropped without a warning. Then call `set-template-nodes` with `convert: true` for the page, and in the same turn for `header` and `footer`. Afterwards compare the new outline with your list and rebuild anything missing by hand.

## Step 2: Learn the creator before choosing anything

A good design starts from the person and their buyers, not from a style. Gather this first, from the tools and then from the person:

- **What they sell and to whom.** `list-products` (and `list-communities` if relevant), `get-store-settings` for name, subtitle, language and social links.
- **What already exists.** Logo, photos and product images: `list-store-images`, `get-theme-settings` (current fonts, schemes, tokens).
- **Real proof.** `list-reviews` for reviews that can appear on the page.
- **Language.** Is the store English, Arabic or both? Bilingual stores need every check in both, and Arabic pages read right to left.

**Inventory the real content before designing.** List what the store holds for each section of the rich recipes in `references/page-recipes.md`: the promise, the buyer and their problem, what changes after, what's inside, the creator's story, proof, objections, refund terms. The table there says which tool answers each. If fewer than five sections have real material, the content is thin: run the short creator interview from that file (five or six questions in one message) before you plan a single section. When content is thin, ask; don't build three sections and stop. Questions the person can't answer become gaps you name in the report, never text you make up.

**Stop for real material.** Before building, ask for two or three real photos (the creator, their hands or workspace, the finished work) and check that product names, descriptions and images are real. If the store holds test data (placeholder names, "description here" text, unrelated sample images, a misspelt support email), name each item and fix it first: products with `sell-a-product`, store details with `update-store-settings`. Build without them only if the person says to go ahead, and tell them the page will read as a template until real photos and product content arrive.

Then pick a direction in one or two sentences and say it back to the person before building. Example:

> Direction: warm and quiet, like a good cookbook. Paper-white background tinted toward the terracotta in your logo, one serif display face for headings, your own kitchen photos large, prices plain next to each button.

**When to ask and when to decide:**
- Ask about facts only the person has: who the buyers are, which product matters most, whether they have photos, any proof they can share, colours they must keep.
- Decide the craft yourself: type scale, spacing, section order, scheme alternation, button style. Don't hand the person a menu of five fonts. Make a choice, show it in a preview, and change it if they push back.
- If the person gives a strong brief ("dark, bold, like a gym brand"), follow it, and still apply the restraint rules below.

## Step 3: Set the look once

Set the brand in the theme so every element inherits it. Don't style elements one by one.

1. **Colour.** Take one anchor hue from the logo, the creator's work or their photos. Call `generate-color-schemes` with `colors: {primary: "<hex>"}` and `preview_only: true` first, check the contrast notes, then run it again without `preview_only`. If the preview only answers "Nothing changed." with no scheme list, run it for real (it is a draft, and `undo-theme-change` reverts it). Two or three schemes carry a whole store: a base, a muted alternate, and a brand scheme for one closing call to action. Elements refer to schemes by id; find the ids as described in `references/tool-notes.md` before you set one. Patch a single scheme with `update-color-scheme`.
2. **A ready-made look**, if one fits the direction: `list-theme-styles`, then `apply-theme-style` with `style`. Only free styles and ones the store owns can be applied. Content is not touched.
3. **Fonts and tokens.** `update-theme-settings` with `values` (for example `{"font_heading": "Cairo"}`), and on themes with `design_tokens` a `design` patch for spacing, radius and motion. The element tokens (`@space`, `@gap`, `@type`, `@radius`) work in element styles on every theme, including ones where `design_tokens` is false. Ask `get-theme-settings` for one category at a time; the typography category alone can be too large to read in one go. Store-wide calm motion: `design: {"motion": {"level": "subtle"}}`. Upload a licensed font with `upload-theme-font` only when the person has the web rights.

Font choice:
- Two families at most: a display face with some character and a body face that reads well. One family at strong weight contrast also works.
- Don't use one default sans (Inter, Roboto, Open Sans, system UI) for everything. It reads as "no one decided".
- Pick only from the fonts `get-theme-settings` lists for this theme.
- Arabic needs a face built for Arabic. Body: Vazirmatn, Noto Sans Arabic, IBM Plex Sans Arabic, Estedad. Headings and body: Cairo, Alexandria. Never a calligraphic face (Aref Ruqaa, Reem Kufi, Amiri) for body text or buttons. `get-theme-settings` shows which fonts support Arabic.

## Step 4: Plan the page, then assemble from presets

1. Pick the matching recipe in `references/page-recipes.md` (rich landing or home page, rich product page, course sales page, digital download, community, about, link-in-bio). Read it before planning. When the inventory found real material, use the rich recipes: a home or landing page of seven to nine sections and a product page that carries the description, curriculum, creator and reviews. A page of a hero, a product grid and a button is right only when the store truly has nothing more and the person declined the interview.
2. Call `suggest-page-outline` with a specific `goal` and `page_type` (`home`, `page` or `product`). The outline type follows the goal's wording more than `page_type`: a home page goal that mentions a course can come back as a course sales outline. Name the page in the goal ("store home page that sends visitors to my courses", "sales page for my 6-week watercolour course"), check the outline's key (for example `storefront-home`), and call again if it doesn't match the page. Each section in its reply names a library design in `design`, and `nodes_json` lists them ready for `set-template-nodes`. Ignore `payload` and `payload_json`; they are the section format, for the dashboard. `nodes_json` still contains stats, testimonial and logo-row presets whatever the store has. Delete every entry the creator has no real material for before you pass it on.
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

Creating a theme depends on the plan. A store on a trial or a plan without the Homepage Builder gets "Your plan doesn't include Homepage Builder" from `create-theme`, for a starter and for a plain copy alike. Only creating is gated: the design tools still work on themes the store already has. Tell the person and offer two paths:
- work in an existing unpublished theme from `get-store-design`. Ask first, and say that its current drafts will be overwritten (`get-theme-history` and `restore-theme-version` can bring them back);
- upgrade the plan: `list-plans` shows which plans have it and what they cost, and the person upgrades in the dashboard under Settings → Billing.

## Step 5: Write real content into every element

Presets arrive with sample text and sample images. Replace all of it. Some library presets ship invented proof and scarcity, and `review-design` does not flag it: `banners/hero_creator` (a student count, a star rating, a named sample creator and a quote), `text/call_to_action_on_brand` (a "seats are limited" line) and `featured_products` (English sample headings, even on an Arabic store). After adding any preset, read its text with `get-template` `detail: "full"` and delete every number, quote, name and urgency line the person didn't give you.

- Write the words with `write-like-a-person`. Headlines name a result, in 7 words or fewer where possible. Buttons are a verb plus an object, with the price where it fits ("Enrol for USD 79").
- Use `update-node` with `node` and `props`. On a bilingual store, pass text as `{"en": "…", "ar": "…"}`, or set `language` to write one side and keep the other.
- Images: the creator's own photos and real screenshots. Find them with `list-store-images`, or bring one in with `upload-theme-media` from a public URL. It returns a media id; image props take `{"image": <id>}`, and `get-node` shows it stored back as `{"media": <id>}`, which is the same thing. Set `priority: true` on images in the first screen so they load straight away. Write alt text that says what is in the picture.
- Links: take valid values from `list-link-targets` (`product:<slug>`, `page:<slug>`).
- Menus: `save-menu` edits live navigation at once, even while the theme is a draft. For a draft theme, save the new menu under a new handle (for example `main-new`), then point the theme's `fn.menu` at it with `update-node` and `props: {"menu": "<handle>"}`, and do the same for the footer's menu column. Ask before you change a menu the live store uses, such as `main`.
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

Read `references/tool-notes.md` before building a product page or any section with live data. It covers data bindings such as `{"$bind": "product.title"}`, scheme ids, why a box drifts to the centre and how to stop it, and known quirks of `fn.curriculum`, `fn.product-gallery` and lesson counters on Arabic stores.

## Step 7: Design judgment

What good looks like on a creator store:

**Hierarchy.** Each page has one job and one primary action. The first screen answers three questions: what this is, who it's for, and what it costs or what to do next. The primary button is the most visible thing after the headline. A second action, if any, is quieter (outline or link style).

**Type scale.** About five sizes per page on a steady ratio near 1.25. One H1 per page, then h2 and h3 in order. Display headlines top out around 88 px on desktop, smaller on phones. Body at least 16 px with line height 1.5 to 1.65, and a line length of 45 to 75 characters. Arabic body runs taller, around 1.8, and Arabic is never letter-spaced. No justified text, no all-caps paragraphs, no italic words inside headlines.

**Spacing rhythm.** Keep related things close and leave clear air between groups. A heading sits nearer the text it introduces than the section before it. Vary section padding (a tight band next to a roomy one) using the `@space` tokens; identical padding on every section reads as a template. Text blocks don't stretch to full width; images can.

**Colour with contrast.** Accent goes on the primary button, links, focus and one highlight, nothing else. Body text at least 4.5:1, large text at least 3:1. Use the scheme's tinted near-black and paper-white, never pure `#000` on `#fff`. Grey text on a coloured background usually fails; use the scheme's muted foreground.

**Real imagery.** A real image in the hero and in at least one more section. The creator's face, hands, workspace, finished work and real screenshots of the course player, template or PDF pages beat any stock photo. A text-only page looks unfinished.

**Restraint.** One decorative treatment per page at most. Break the symmetry at least once: not every section centred. Centre only short statements. Keep a page to about 10 sections or fewer; merge or cut beyond that.

Before you build each section, check it against `references/slop-patterns.md`. Read that file once per job, before Step 4. It lists what makes a page look machine-made (gradient blobs, three icon cards, eyebrow labels, fake stats, emoji icons and more) and what to do instead.

Common mistakes:
- Stopping at three sections when the store has a curriculum, a bio, reviews or a refund policy that could fill more.
- Filling every slot a preset offers. A preset is a starting point; delete what the creator has no material for.
- Rebuilding a page with `set-template-nodes` to change one section. Use `update-node`, `move-node` or `add-node`.
- Styling a single button with a literal colour to "make it pop". Change the scheme or use `@color.primary`.
- Designing at desktop and hoping phones work. Creator traffic mostly arrives from social apps on a phone, so check phones first.
- Reporting before looking at a screenshot.

## Step 8: Mobile pass

Run this on every page you touched.

1. `fix-for-mobile` with `document` and `apply: true`. It turns rows into columns, cuts grid columns, steps down display sizes and spacing, and puts the main image first. Values already set for mobile are kept.
2. Check what it changed before you trust it:
   - **Order.** Image first is right for a product gallery. On a hero where the image supports the text, it pushes the headline and button below a full-width photo; put the text first again with `bp: "mobile"` and a `place.order` on the image.
   - **Header.** If it turned the header's row into a column, undo that change. The header already collapses on phones, with navigation in a bottom bar and the logo on top.
   - **Sticky parts.** It can report "Nothing to fix" while a buy column is still sticky. Set `bp: "mobile"` `place: {"position": "flow"}` on any sticky element.
3. `preview-design` with `template` set to the page and `devices: ["mobile"]`.
4. Refine with `update-node`, `node`, `bp: "mobile"` and the `layout`, `place` or `style` change.

On a phone, check that:
- nothing scrolls sideways and no button wraps to two lines;
- the hero headline is two or three lines at most;
- the price and the buy button are visible without hunting;
- tap targets are comfortable to hit;
- images are cropped well for a portrait screen.

## Step 9: Review, preview, fix, repeat

1. `review-design` with `template` set to the page (or leave it out to check every page). Fix every high finding: contrast, placeholders, missing alt text, dead links, more than one H1, fixed colours, wrong-language text, empty sections, one-item lists. It does not catch invented stats, sample quotes, scarcity lines or preset sample text in the wrong language, so read the page's text yourself. Run it again after your last rebuild of a page, not only after the first.
2. `polish-design` when schemes don't alternate or padding overrides pile up. It is one undo step. Run `review-design` again after it.
3. `preview-design` at `devices: ["desktop", "mobile"]`. For a bilingual store add `locales: ["en", "ar"]`; if the theme has dark mode add `modes: ["light", "dark"]`. At most 4 screenshots per call, so split the calls. For a product page pass `resource: "product:<slug>"`. Use `node` to shoot one element up close.
4. Look at each screenshot against the slop patterns and the checks above. Fix everything a round shows in one batch, then preview again. Two or three rounds is normal; stop when a fresh look finds nothing to fix.

Before calling something broken in a screenshot:
- A missing image may be lazy loading, since screenshots can be taken before it arrives. Set `priority: true` on it and preview again.
- English chrome on an Arabic store ("EN", "Home", "All rights reserved") or an empty body can mean you previewed a template visitors don't see (Step 1).
- If `preview-design` with `node` fails with "The page could not be rendered", preview the whole page instead.

If something went wrong several steps back, `get-theme-history` lists versions, `restore-theme-version` goes back to one, and `discard-theme-changes` throws away all drafts (it keeps them as a version first). Ask before discarding work the person may want.

## Step 10: Report

Keep it short:
- what changed, page by page, in plain words;
- anything you left out on purpose and why ("no reviews yet, so there is no proof section");
- anything the person needs to supply (photos, a real testimonial, real product names and descriptions);
- if you worked in an existing theme, which of its drafts you replaced, and that `restore-theme-version` brings them back;
- any menu you created, and that the live menu is unchanged;
- the editor link from `get-store-design` and the draft link from `preview-design`;
- the line: "This is waiting in the draft. Publish the theme in your dashboard when you're happy with it."

Example report:

> I rebuilt the home page around your watercolour course. The hero now leads with "Paint loose landscapes in 6 weeks", your own painting on the right and an "Enrol for USD 79" button. Below it: your three products from the live product list, a short "why learn from me" block with your studio photo, and your four real reviews. I left out the newsletter section because there's no free download yet. Phones get a single column with the button under the headline.
>
> Preview: <draft link>. Editor: <editor link>.
> This is waiting in the draft. Publish the theme in your dashboard when you're happy with it.
