# Page recipes for creator stores

Contents:
- How to use a recipe
- Store home page
- Course sales page
- Digital download page
- Community page
- About page
- Link-in-bio page
- Header and footer
- The closing call to action

## How to use a recipe

1. Call `suggest-page-outline` with the recipe's goal, made specific to this creator, naming the page itself ("store home page that…", "sales page for…"), and the right `page_type` (`home`, `product` or `page`). Check that the outline's key matches the page, and delete stats, testimonial and logo entries from `nodes_json` that you have no real material for.
2. Match each section below to a preset from the outline or from `list-presets`.
3. Build with `set-template-nodes` (new page) or `add-node` (one section), then write the store's real content into every element with `update-node`. Copy rules live in the `write-like-a-person` skill.
4. Skip any section the creator has no real material for. A recipe is an upper bound, not a checklist.

Where each page lives:
- Store home: `document: "home"`, unless the store has set one of its own pages as the homepage. Then visitors never see `home`; design `page/<that slug>` instead (Step 1 of the skill says how to tell).
- Product pages: `document: "product"`, or `"product/<alternate>"` for a special layout on some products. The product's own description is product HTML, changed through the `sell-a-product` skill, not through design tools; show it with `{"$bind": "product.description"}` and the title with `{"$bind": "product.title"}` (see `tool-notes.md`). The page must keep `fn.buy-buttons`, which already shows the price.
- Products list: `document: "products"` (keeps its main `repeater`).
- Other pages: `document: "page/<slug>"`. The page must already exist. If it doesn't, the person creates it in the dashboard first; then set its title, address and SEO with `update-page`.
- Community: `document: "community"` (keeps `fn.community-join`).

Prices come from the product. Prefer the live price and buy elements; when copy names a price, read the cents from `get-product` and show the currency (7900 cents is USD 79.00). Never write a price the creator hasn't set, and never "per month", "payment plan" or "bundle": every sale is a one-time payment.

## Store home page

**Job:** send each visitor to the right product quickly.

1. **Hero.** Who the store is for and what it sells, in the creator's voice ("Watercolour lessons for people who think they can't paint"). Primary button to the best seller, secondary button (quieter style) to all products. A real photo of the creator or their work, beside the text rather than behind it, sized so the headline stays the first thing you read. On phones the text and button come first and the photo follows.
2. **Products.** The live product list element, showing best sellers or the latest 4 to 8. Check `list-best-selling-products` to pick the order.
3. **Why learn from me.** One image beside three to five sentences and one concrete credential ("I've taught 40 in-person workshops since 2019", if the person told you so).
4. **Reviews.** Only reviews from `list-reviews`, quoted exactly.
5. **Free item or newsletter** (optional). One line on what people get.

Skip: a blog strip when there's no blog, a "why buy here" icon trio, stats with no data.

## Course sales page

**Job:** enrolments. Built on the product template for that course.

1. **Hero.** A headline that names the result, not the topic ("Build a portfolio that gets interviews", not "Portfolio masterclass"). One subhead with the scope: lessons, hours, format. The buy block (`fn.buy-buttons`), which shows the live price. A real lesson still or the course cover.
2. **Who it's for, and who it isn't for.** Two short lists. Saying who shouldn't buy builds trust.
3. **What you'll be able to do.** Three to six outcomes, each starting with a verb.
4. **Curriculum.** The live course outline element, which reads the product's sections and lessons and marks free previews. Check the outline with `get-course-outline`; if lesson titles are weak or no lesson is a free preview, fix that with the `build-a-course` skill first. One or two free preview lessons work well.
5. **Instructor.** A photo and why this person can teach this: a fact, a number, a year.
6. **Proof.** Real reviews, student work the person shares, or the creator's own before and after. With none, leave the section out or point to the free preview.
7. **Price and what's included.** Format, how access works, and the refund terms as the store states them (`get-store-policy` with `type: "refund"` and the page's `locale`).
8. **FAQ.** Four to six real objections: time needed, level, access, device, refunds. Each answer starts with yes, no or the fact.
9. **Final call to action.** Restate the result, show the price, same button wording as the hero.

Avoid: hiding the price, lesson titles with no outcome, countdown timers that lie, invented scarcity.

## Digital download page

**Job:** purchases of a template, ebook, preset pack or printable.

1. **Hero that shows the product itself.** A real screenshot or page spread. One line on what it is and who it's for. "Buy the template for USD 29".
2. **What's inside.** Exact contents and counts ("42 Lightroom presets, 3 install guides, works on desktop and mobile").
3. **Preview gallery.** Three to six real pages or screenshots, in a manual swipe row on phones.
4. **How it works after buying.** For example: "You get a download link by email right after paying."
5. **Proof.** Only if it's real.
6. **FAQ.** File format, which app and version, licence (personal or commercial), refunds.
7. **Final call to action.**

A Notion or Canva template sold as an access link is a link product (type `url`). Say plainly that buyers get a link to duplicate it.

Avoid: "boost your workflow" copy with no preview of the actual thing.

## Community page

**Job:** joins. A community is free or paid once to join. Never write "/month" or "cancel anytime".

1. **Hero.** Who the room is for and what happens inside it, in one line. The join button with the price.
2. **What members do there.** The real categories (`list-community-categories`) and the courses in the classroom (`list-classroom-products`). Perks only if they exist.
3. **Who runs it.** The host's photo and why they host this room.
4. **What a week looks like.** Concrete posts and rhythms the host will really keep up. Ask; don't invent a schedule.
5. **FAQ.** Price, how access works, rules, what happens to classroom courses.
6. **Final call to action.**

The page needs `fn.community-join`. The community's own title and description are changed through the `run-my-community` skill.

## About page

**Job:** trust that leads to products.

1. **A short, personal headline**, not a mission statement.
2. **The story with a real photo.** How it started, the specific moment, what changed. Two to four short paragraphs.
3. **Track record** (optional). Only real numbers: years, students, products.
4. **What I make now.** The live product list element.
5. **One call to action**, to the products or to contact.

Avoid: stock photos, a values grid, "passionate about".

## Link-in-bio page

**Job:** turn a tap from Instagram into the right product. There is no dedicated link-in-bio template; build it as a short store page (`document: "page/<slug>"`) designed for phones first.

1. The creator's photo and name, plus one line on what they teach or make.
2. Three to six full-width buttons, one per destination, with valid links from `list-link-targets`. The product the current reel talks about goes first. Short labels that name the product, with the price where it helps ("Watercolour basics, USD 49").
3. One free item, if there is one.
4. Social links.

Hide or slim the header and footer with `set-template-nodes` `layout: {header: "hidden", footer: "hidden"}` or with `update-template` and `layout: {header: false, footer: false}`. Big tap targets, no long copy, light images. Preview at `devices: ["mobile"]` first and desktop second. When you give the person the link to put in their bio, use `share-store-link` with `channel: "instagram_bio"`. This page's title and address are set with `update-page`, which changes the live store at once.

## Header and footer

- **Header:** the logo (`fn.logo`, required), a short menu of three to five items, and at most one button. On phones the menu moves to a bottom bar and the header shows the logo; check the bar in `preview-design`.
- **Menus are live.** `save-menu` changes the store's navigation at once, whatever theme is a draft. To change the menu for a draft theme, save a new handle and point the header's `fn.menu` and the footer's menu column at it with `update-node` `props: {"menu": "<handle>"}`. Ask before you edit a menu the live store uses. Remove leftovers such as test pages, app names or English items on an Arabic store.
- **Footer:** `fn.legal-links` and `fn.copyright` (both required), social links from the store settings, and a support contact if the creator wants one. No sitemaps of every product, no newsletter form if there's already one on the page above.
- When a page was converted from section format, the header and footer are converted in the same turn. Converting can drop an announcement bar without warning; read the old header with `get-template` `detail: "full"` first and rebuild the bar if the person wants it.

## The closing call to action

Every page has one action, with the same wording everywhere on the page and across the store. Put a risk reducer next to it, but only one the store really offers: its real refund terms, "instant access", or a free preview lesson. Use the brand scheme for this one section so it stands apart from the rest of the page.
