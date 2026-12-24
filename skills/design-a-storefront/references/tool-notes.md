# Tool notes: bindings, layout and known quirks

Contents:
- Showing live data in a template
- Colour scheme ids
- Keeping boxes start-aligned
- Live store elements
- Images
- Known quirks and what to do

These are the details that cost the most calls when they aren't known. Check props you haven't used before with `list-node-types` and `type`, and copy shapes from a preset with `get-preset` when in doubt.

## Showing live data in a template

On the product template, a text prop can read from the product instead of holding fixed words:

```json
{"text": {"$bind": "product.title"}, "tag": "h1"}
```

`{"$bind": "product.description"}` shows the product's own description. Use bindings so one product template serves every product, and so the creator's edits through `sell-a-product` show up without touching the design.

Inside a repeater card (a product list, a blog list) the paths start from the item, not the product. Read a product-list preset with `get-preset` and copy the exact paths it uses.

Never type a product's title, price or description into a fixed text element on the product template. It would show on every product.

## Colour scheme ids

Elements and sections pick a scheme by id, not by name. After `generate-color-schemes`, read the ids and names from `get-theme-settings` (ask for the colour category only) before setting one. A generated set often comes out as `scheme-1` Light, `scheme-2` Light accent, `scheme-3` Inverse, `scheme-4` Brand and `scheme-5` Accent, but confirm on each theme and check the result in a screenshot.

## Keeping boxes start-aligned

A stack box inside a section shrinks to fit its content, and a shrunk box sits in the middle even with `layout.align: "start"` and `style.align: "start"`. Give it `place: {"width": "100%"}` and it lines up with the section's start edge. This is the usual cause of "everything ended up centred" on a page you built start-aligned.

On Arabic pages "start" is the right edge. Use start and end, never left and right, so one design serves both directions.

## Live store elements

- `fn.buy-buttons` shows the price, the buy button and the payment line ("one-time payment, lifetime access" in the store's language). Don't add `fn.price` or your own reassurance line next to it; the page would say both twice.
- `fn.product-gallery` shows the product's images. Put it beside the title and buy column on desktop; on phones it goes first.
- `fn.curriculum` shows the course's sections and lessons from the product. Fix weak lesson titles with `build-a-course`, not here.
- `fn.menu` shows a menu by handle (`props.menu`). Point it at a new handle to try a menu in a draft theme without touching the live one.

## Images

- Image props take a media id: `{"image": <id>}`. `get-node` shows it stored as `{"media": <id>}`; that is the same image.
- Set `priority: true` on images in the first screen. Others load lazily, and a screenshot can be taken before they arrive.
- `aspect` is one value for all screen sizes; it can't differ on phones. Pick a crop that works at both sizes (1:1 or 4:5 suits portraits), or crop the photo before uploading it.

## Known quirks and what to do

| What happens | What to do |
|---|---|
| `create-theme` refused with "Your plan doesn't include Homepage Builder" | Only creating a theme is gated. Offer an existing unpublished theme (ask first, its drafts get overwritten) or an upgrade: compare plans with `list-plans`; the person upgrades in the dashboard under Settings → Billing |
| `get-template` says "This theme has no such template yet. create-template makes one." | Check the reference with `list-templates` first. If the person wants a separate design for some products, pages, blog posts or communities, make it with `create-template` (`page_type`, a `name` up to 25 characters, and `based_on` to copy a template), then put them on it with `assign-template`. It makes no other kind of template: for those, tell the person and work on the ones that exist |
| Some messages name tools you can't see, such as `publish-theme` | Ignore the name. Publishing happens in the dashboard |
| `generate-color-schemes` with `preview_only` answers only "Nothing changed." | Run it for real; it is a draft and `undo-theme-change` reverts it |
| `get-theme-settings` returns a result too large to read | Ask for one category at a time and read only what you need |
| `set-template-nodes` with `convert: true` drops an announcement bar or another part silently | Read `get-template` `detail: "full"` first, then rebuild what's missing |
| `fix-for-mobile` puts a hero image above the headline, stacks the header, or leaves a sticky column | Fix each with `bp: "mobile"` (see Step 8 in the skill) |
| On an Arabic store, the lesson counter on product cards and in `fn.curriculum` reads "1 دروس" | Hide the counter on cards where the card allows it. A prefix such as "الدروس: " loses its space, so it doesn't help. `fn.curriculum`'s counter can't be changed here; mention it to the person |
| `fn.curriculum` centres itself at a fixed width | Centre its heading too, or put the heading and the curriculum in one narrow column so their edges line up |
| `fn.product-gallery` ignores `aspect` | Crop product images to one shape before uploading them |
| `preview-design` with `node` fails: "The page could not be rendered" | Preview the whole page |
| `preview-design` on the product template fails for one product but works for another | The product's URL handle is in Arabic letters and the screenshot can't load it. Preview with a product that has a Latin handle, or give the product one with `update-product` `slug` (ask first if it already has sales or shared links) |
| Product-card and other images below the first screen show blank in a desktop screenshot | They load lazily. Set `priority: true` on the one you need to check, or check the mobile shot, before treating it as broken |
| `update-node` refuses `unset: ["bp.mobile.place"]` ("not a field that can be cleared") | Set the mobile value you want with `bp: "mobile"` instead, or set the same value on desktop so the override no longer differs |
| A screenshot misses an image | Set `priority: true` on it and preview again before treating it as broken |
| `preview-design` with `locales: ["ar"]` shows English chrome | Check you aren't previewing a template the store doesn't show (Step 1 of the skill) |
| On phones the header shows only the logo | That is the design: navigation moves to a bottom bar. Check the bar's links instead |
