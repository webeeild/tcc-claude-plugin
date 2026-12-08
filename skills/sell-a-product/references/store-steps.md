# Store steps: the tools behind each step

## Contents
- Choose the product type
- Start from a template
- Create the draft
- Update a product that already exists
- Images and files
- Change a price
- The product page design
- Launch discount
- Publish and share
- Reviews after launch
- Common mistakes
- Example run

## Choose the product type

| What they sell | `type` | Notes |
|---|---|---|
| A file: PDF, ebook, presets, printable, spreadsheet, design files | `download` | Files are attached after the product exists. |
| Access to something hosted elsewhere: a Notion or Canva template link, a booking page, a private video | `url` | `link_url` is where buyers go after paying. By default the link opens inside the store's page; if that site refuses to be shown inside another page (many booking tools do), set `urlDisplayMode: "redirect"` with `update-product`. Say plainly on the page that buyers get a link. |
| A members area, paid once or free | `community` | Create it with `run-my-community`, which sets up categories, join mode and first posts. If the plan doesn't allow a paid community, the call is refused: read `get-plan` and tell the person. Come back here for its sales page, as for any existing product. |
| Lessons in order | `course` | Hand off to `build-a-course`. |

A Notion template is usually a `url` product (the buyer gets the duplicate link), unless the creator ships a PDF with the link inside, which is a `download`.

## Start from a template

`list-product-templates` (optionally `sells: ["downloads"]` or `["community"]`) returns full drafts for an ebook, a template pack, a paid community, a mini course and a coaching session. Each has a `draft` with the fields `create-product-draft` takes, and a `locked` note when the plan doesn't include it. A paid community template goes to `run-my-community` instead of being created here.

Use a template for its structure, never its words or its price. Rewrite every sentence with the creator's real details and pass the template id as `template`. Skip templates when the person already described the product well.

(`get-template` is a different tool: it reads a page of the store design. It belongs to `design-a-storefront`.)

## Create the draft

1. `list-product-categories`, then pick a **subcategory** id (a child). Mention the pick in your summary.
2. `create-product-draft` with:
   - `type`, `title`
   - `price_cents`, or `free: true`
   - `description_html`: h3 headings, paragraphs, lists, bold; up to 4000 characters. Move a long FAQ to `update-product` later (`description` takes up to 65,000 and h2).
   - `category_id`, `seo_title` (60), `seo_description` (160)
   - `link_url` for a `url` product
   - `files_hint` for a download: one line on which file to upload ("The 48-page PDF, exported at A4")
   - `template` if it came from `list-product-templates`
3. Keep the product id.

Use `create-product` only for a field the draft tool lacks, such as a compare-at `salesPrice` or a fixed `slug`. Its names differ: `price` (cents), `subcategoryId`, `description`, `linkUrl`, `seoTitle` (70), `seoDescription` (170). It can't make a community. Don't pass `images` to either tool.

If a create call fails or times out, call `list-products` and look for the title before you try again.

If the reply gives only the dashboard link and no id, the id is the number after `/products/` in that link, or find it with `list-products` and the title.

## Update a product that already exists

A course from `build-a-course`, or any product made earlier, is updated, not created again.

1. `get-product` for the current description, SEO fields, slug and price.
2. `update-product` with `product` and only the fields that change: `description` (up to 65,000 characters, h2 and h3), `seoTitle` (70), `seoDescription` (170), `slug`.
3. `slug`: for a non-Latin title, set a short Latin handle (letters, numbers, `-`) before the first share. On a published product whose link is out already, change it only with the person's yes, since old links break.
4. `price` and `salesPrice` only after the yes described in "Change a price".
5. `get-product` again to check what saved.

## Images and files

`attach-media-from-url` with exactly one of `url` or `base64`:

| What | `slot` | `record` |
|---|---|---|
| Product images, up to 5, first is the cover | `product.image` | product id |
| The file buyers download | `product.file` | product id |
| Community cover | `community.cover` | community id |

- A URL must open without signing in and must not redirect. Google Drive and Dropbox share pages usually fail; ask for a direct link or the file. Base64 works up to 10 MB; larger files are uploaded in the dashboard.
- `reorder-product-images` takes every image uuid once, cover first.

## Change a price

Read the current price with `get-product`. Then: "I'll change the price of *Freelance finance template* from 2900 cents (USD 29.00) to 3900 cents (USD 39.00). People who already bought aren't affected. OK?" After a yes, `update-product` with `product` and `price`.

`salesPrice` is the crossed-out compare-at price, never charged, and must be higher than `price`. Use it only when the product really sold at that price. A launch price is better as a discount with an end date.

## The product page design

The product's own copy lives in its description. Change the page layout only when the default fails the product, for example a template pack that needs a big preview gallery. Hand that to `design-a-storefront`: it reads the `product` template, edits it with presets and tokens, keeps the buy element, and checks with `preview-design` using `resource: "product:<slug>"`. Design edits stay drafts until the person publishes the theme.

## Launch discount

For a launch with a dated plan and announcements, use `plan-a-launch`; it owns the offer. This is the short version for one product.

1. Agree the details: percentage or amount, products, start and end with timezone, usage cap. 50% or more needs an explicit yes on the number.
2. The code: a short readable one the person can type from a post ("LAUNCH20"), checked free with `list-discounts` and `search`. `generate-discount-code` only suggests 8 random letters and digits and saves nothing, so use it for a private code nobody types from a post.
3. The person creates the discount on the Discounts page of the dashboard with those values. There is no create tool.
4. `list-discounts` finds it. `update-discount` fixes `startsAt` and `endsAt` (ISO 8601 with offset), `percentage` (0.01 to 100) or `amount` in cents, `includedProductIds` (ids from `list-product-options`) with `appliesToAllProducts: false`, and `maxUses`. A product-list field replaces the whole list, so send every id each time.
5. `set-discounts-active` with `active: false` to switch it off by hand.

"Price goes up Friday at 18:00 Riyadh time" is fine when `endsAt` says so. "Only 3 left" on a PDF is not.

## Publish and share

1. `get-product`: title, price, category, images, file (downloads), link (url products), SEO fields.
2. Ask: `published` (on the store, for sale) or `unlisted` (by link only, good for a soft launch to an email list).
3. `set-product-status` with `product` and `status`.
4. `share-store-link` with `productId` and, if known, `channel` (`instagram_bio`, `whatsapp`, `x`, `facebook`, `telegram` or `copy`). Always use it when handing over a product link; it records the share.

## Reviews after launch

Reviews are the proof the page didn't have at launch.
- `list-reviews` with `product_id` and `reply: "awaiting"` finds reviews without a reply.
- Draft replies per `write-like-a-person`: thank them for something specific they said, answer any question in it, no sales pitch. Show the drafts, then post each with `reply-to-review` (`review_id`, `response`).
- With the creator's yes, quote real reviews on the page exactly as written, with the name the reviewer used. Never edit a review's words.

## Common mistakes

- Publishing a download with no file attached. Buyers pay and get nothing.
- Keeping template sample copy or sample price.
- "Lifetime access" or "free updates" without the creator saying so.
- `salesPrice` as a fake "was" price.
- Two drafts after a timeout.
- A separate landing page for one product when the product page would do.
- Promising that Claude will publish the theme or create the discount.
- Sharing a link with an Arabic, URL-encoded handle when a short Latin `slug` would have read cleanly.
- Pointing buyers to a support email that looks mistyped. Check `supportEmail` in `get-store-settings` and ask the person to fix it in the dashboard.

## Example run

Person: "I want to sell my wedding photography Lightroom presets. 15 presets, 39 dollars."

1. `list-stores`: one store, available.
2. Ask: "Do they work on Lightroom mobile too, and is there an install guide? Can you share 3 before/after images? What do people ask you before buying?"
3. Draft and show the copy. Title "Soft film wedding presets for Lightroom". Opening: "You shoot a wedding in mixed light and spend the next week fixing skin tones one photo at a time." Inside: "15 presets (.xmp and .dng), a PDF install guide for desktop and mobile, 3 before/after examples." FAQ answers "Will they work on my photos?" with the before/afters and the creator's note on which light they suit.
4. After a yes: `list-product-categories`, then `create-product-draft` with `type: "download"`, `price_cents: 3900`, the copy, `files_hint: "The .zip with 15 presets and the install PDF"`.
5. `attach-media-from-url` three times to `product.image`, once to `product.file`.
6. `get-product`, run the five buyer questions. Ask: "Publish now, or unlisted for your email list first?"
7. `set-product-status`, then `share-store-link` with `channel: "instagram_bio"`.
8. Report: live at 3900 cents (USD 39.00), the link, one next step.
