# Page recipes for creator stores

Contents:
- How to use a recipe
- Content inventory and the creator interview
- Rich landing or home page
- Rich product page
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

## Content inventory and the creator interview

A page with only a hero, a product grid and a button usually means nobody looked for more material. Before you plan sections, list what the store already holds, then ask the creator for what's missing.

**1. Take the inventory.** One pass, and write the answers down:

| Material | Where it comes from |
|---|---|
| The creator's promise and voice | `get-store-settings` (name, subtitle, search engine description), the product descriptions |
| Who buys and what they struggle with | product descriptions, any "who it's for" text, the creator |
| What's inside each product | `get-product`; for a course `get-course-outline` (sections, lessons, free previews) |
| Product images and photos of the creator | `get-product` images, `list-store-images` |
| The creator's story and credentials | an existing about page (`get-template` on `page/<slug>`), the creator. Store settings hold no bio |
| Proof | `list-reviews` (visible ones only); student or sales counts only from `customer-stats`, `order-stats` or the creator |
| Refund and guarantee terms | `list-store-policies`, then `get-store-policy` with `type: "refund"` and the page's `locale` (`ar` or `en`) |
| Objections | product FAQ text, review comments, questions the creator gets in DMs |

**2. Decide if it's thin.** It is thin when you can't fill at least five of the rich recipe's sections below with real words: no stated audience, no description beyond a line, an empty course outline, no creator story, no photos. Test data counts as nothing.

**3. If thin, interview before you design.** Ask five or six questions in one message, in the creator's language, and say why: the answers become the page. Ask for facts and stories, not copy. Good questions:

1. Who is this for? Describe one real buyer: what they do, what they've tried, what keeps going wrong.
2. What does that person say when they come to you? Their words, as close as you remember them.
3. What's different for them after your product? One concrete before and after.
4. Why you? What happened in your life or work that taught you this, and since when?
5. What do people ask before they buy? List the three questions you hear most.
6. Do you have anything real to show: reviews, messages from students (with their permission), numbers you've counted, photos of you or your work?

Turn the answers into copy with `write-like-a-person`, keeping their phrases where they're good. Show the person the draft lines for the hero and the "who it's for" section before you build, since those carry the page.

**4. When an answer doesn't come**, don't invent it and don't drop to three sections. Build every section you do have material for, leave the gap out, and list it in your report as the next thing to send ("a photo of you would let me add the 'about the teacher' block"). Never fill a gap with a made-up quote, number, credential or guarantee.

## Rich landing or home page

**Job:** take a visitor who arrived from a post or a search to a purchase, on one page. Use it for the store home, a landing page (`page/<slug>`), or a home that sells one main product. Aim for seven to nine sections; cut any that would be filler.

Order and source for each section:

1. **Hero with the creator's promise.** The result the buyer wants, in their words, not the topic. A one-line subhead with what it is and who it's for. The main button to the flagship product (`product:<slug>` from `list-link-targets`), a quieter second link to all products. A real image beside the text. *Fill from:* store subtitle, the flagship product's description. *Ask if missing:* interview questions 1 and 3.
2. **Who it's for, the problem in the buyer's words.** Three or four short lines a buyer would say about themselves ("I explode over small things and regret it an hour later"). Plain text or a short list, start-aligned, no icon cards. *Fill from:* product descriptions, review comments. *Ask:* questions 1 and 2.
3. **What changes after.** Three to five outcomes, each a verb and a concrete situation, or a two-column before and after. *Fill from:* the product's outcomes. *Ask:* question 3.
4. **What's inside.** For one course, `fn.curriculum` with its `product` prop set to the course (it works on any page, not only the product template), or `fn.curriculum-summary` for a shorter list. Don't type lesson titles: the live elements stay correct when lessons change. For several products, the live product list element. Never typed prices. *Fill from:* `get-course-outline`, `list-products`.
5. **The creator and why them.** A photo beside three to five sentences: the moment that started it and one checkable fact (years, sessions, a qualification the creator named). *Fill from:* an existing about page. *Ask:* question 4 and a photo.
6. **Proof, only real.** Reviews from `list-reviews` quoted exactly, with the reviewer's name as the store shows it. A student count only if `customer-stats` or the creator gives it. None: remove the section. Never keep a preset's sample quotes or stats.
7. **FAQ from real objections.** Four to six questions: time needed, level, access and device, language, what happens after buying, refunds. Each answer starts with the fact. *Fill from:* product FAQ text, review comments. *Ask:* question 5.
8. **Guarantee or refund, only if the policy says so.** One or two sentences that restate the refund policy (`get-store-policy` with `type: "refund"` and `locale`) in plain words, next to the closing button or as its own quiet band. If the policy offers no refund, say nothing about refunds on the page.
9. **Closing call to action.** The promise again in one line, the same button wording as the hero, on the brand scheme. One risk reducer the store really offers (the refund terms, instant access, a free preview lesson).

Shape: alternate schemes, vary padding, keep at least one section image-led and at least one section start-aligned and text-led. A page with nine centred sections on one background still reads as a template.

## Rich product page

**Job:** the purchase of this product. Built on `document: "product"` with bindings, so every product shares it. The words that differ per product (audience, outcomes, FAQ) live in the product description, not in fixed text on the template; write them there with `sell-a-product`, structured with clear `h2` headings, and show them with `{"$bind": "product.description"}`.

1. **Hero with buy block.** `fn.product-gallery` on one side; on the other the bound title (`h1`) and `fn.buy-buttons`, which shows the live price. On phones: gallery, title, buy block.
2. **Description.** `{"$bind": "product.description"}` in a readable column (about 65 characters). This carries who it's for, what changes after and the FAQ, so the description must hold them. If it's one line, fix the product first (interview questions 1, 3 and 5).
3. **What's inside.** `fn.curriculum` for a course, under a short heading that doesn't repeat a heading in the description. For a download, `fn.product-files` lists the files.
4. **The creator.** A reusable "about the teacher" block (save it with `save-preset` so the home and product pages share it): photo and three sentences. It is fixed text, so keep it about the creator, not the product.
5. **Reviews.** `fn.reviews`, so each product shows its own. Put the condition `when: {"path": "product.reviews_count", "op": "gt", "value": 0}` on its section, so a product with no reviews shows no empty block. Leave `fn.rating` and `fn.course-stats` out until there are real reviews and sales to show.
6. **Refund line, only if the policy says so,** near the closing button.
7. **Closing call to action.** A second `fn.buy-buttons` or a button back to the top buy block, on the brand scheme.

Leave out of the product template: anything naming one product (a fixed title, price or testimonial), stats rows, and "related products" when the store has fewer than three products.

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
