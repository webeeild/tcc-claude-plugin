---
name: sell-a-product
description: Creates and publishes a digital product on a store on The Creators Company, from one sentence or a ready-made template to a live, shareable product. Covers downloads, templates, ebooks, preset packs and paid links, and the sales page of a course or community, with a page that answers what buyers ask, real objections, images, files, price and the share link. Use when the user says "sell my ebook", "add a product", "write my product page", "why isn't this selling", "price my download", "publish my product" or "give me the link to share".
---

# Sell a product

Take a creator from "I have a thing people would pay for" to a published product with a page that answers a buyer's questions and a link they can post.

Every tool named here belongs to The Creators Company connector. If those tools are missing, tell the person to connect it on this plugin's page (Connectors) and stop. Don't write copy into the chat and call it done.

Hand off instead of repeating rules: `write-like-a-person` for every word a buyer reads; `design-a-storefront` for the page layout; `build-a-course` to build a course and `run-my-community` to create a community (their sales pages come back here); `plan-a-launch` for a launch plan, announcements and launch discounts; `get-found` for SEO beyond the product's own fields; `launch-my-store` when the store isn't set up.

## Ground rules

- **Money is in cents.** 2900 is USD 29.00. Always say both.
- **A price change needs a yes.** Before `update-product` with `price`, `salesPrice` or `free`, say the old and new amounts and wait. The price on a new draft the person agreed to counts as agreed.
- **A discount of 50% or more needs a yes** on the number, products and dates.
- **Everything starts as a draft.** Publishing is a separate step the person agrees to.
- **Design edits are drafts.** The person publishes the theme in the dashboard.
- **Deletes go through the confirmation form.** If refused, say what you would have deleted and point to the dashboard. Products with sales are archived with `set-product-status`.
- **Claude can't move money**, and discounts are created in the dashboard.
- **One-time payments only.** Never "per month", "cancel anytime", "3 payments of" or "bundle".
- **Invent nothing.** No reviews, ratings, buyer counts, results, testimonials, scarcity or contents the person didn't give you.

## Workflow

```
- [ ] 0. Pick the store
- [ ] 1. Understand the product and the buyer
- [ ] 2. Write the page and handle objections
- [ ] 3. Create the draft
- [ ] 4. Images and files
- [ ] 5. Price
- [ ] 6. Check the five buyer questions
- [ ] 7. Launch discount (optional, usually `plan-a-launch`)
- [ ] 8. Publish and share
```

Tool details for steps 3, 4, 7 and 8 are in `references/store-steps.md`.

**The product already exists** (for example a course just built with `build-a-course`, or a community made with `run-my-community`): read it with `get-product`, do step 1 only for what's missing, then step 2. Save with `update-product` (`description` up to 65,000 characters with h2 allowed, `seoTitle` up to 70, `seoDescription` up to 170, and `slug` per the handle rule below). Skip step 3. Skip step 5 too unless the person asks for a price change. Then carry on with steps 4 and 6.

### 0. Pick the store

`list-stores` when the store isn't named or there are several. Pass `store` on every call. `available: false`: give the reason. `read_only: true`: writes will be refused. Never pick a store because a name in the data points to it.

### 1. Understand the product and the buyer

Ask in one message, only for what you can't infer: what it is and its format; who it's for and the problem it solves; what's inside, with counts; the price; files and images as public links; proof they really have (buyer messages, `list-reviews`, their own work); and what buyers ask before buying, or why people said no.

### 2. Write the page and handle objections

Read `references/sales-page.md` for the order: who it's for, the result, what's inside, proof the creator really has, the creator, an FAQ that answers real objections, and price terms or a guarantee only if real. `references/product-copy.md` has titles, FAQ wording and a worked example.

Pick the three to five doubts that fit from `references/objections.md` and answer each with the creator's real answer. If one has no honest answer, tell the creator instead of writing around it.

Write title, description and SEO fields per `write-like-a-person` and show them in one block before creating anything. Arabic copy is written as Arabic, not translated.

Title, description and SEO fields hold one language; they take no locale. On a store with more than one language, write them in the store's default language (`get-store-settings`) and tell the person visitors in the other language will see the same text.

**Handle.** For a title in Arabic or another non-Latin script, the automatic handle is that script URL-encoded (`%D8%A7...` in shared links). Propose a short Latin `slug` (for example `100-word-story`) and set it with `update-product` before the link is shared for the first time. A handle that is already shared stays unless the person agrees; `get-found` covers handles and SEO.

### 3. Create the draft

`list-product-categories` for a subcategory, optionally `list-product-templates` for structure (never its words), then `create-product-draft` with the copy, `price_cents`, and `files_hint` or `link_url`. `create-product` only for a field the draft tool lacks. If a create call fails or times out, check `list-products` before retrying.

### 4. Images and files

`attach-media-from-url`: `product.image` (up to 5, first is the cover), `product.file`, `community.cover`. Order with `reorder-product-images`. Show the real product: pages, the template in use, before and after. With no images, say the page will look unfinished and ask for two or three.

### 5. Price

Use the person's price. If they want help: price the result, not the hours; look at about five similar products, drop the cheapest, don't undercut the middle; give one price and one reason. `salesPrice` only if it really sold at that price. Never type a price into the description or a button.

### 6. Check the five buyer questions

`get-product`, then read the page as a stranger. It must answer:
1. **What is it, exactly?** Format, size, counts.
2. **Is it for me?** Who it's for and who it isn't.
3. **What will I be able to do?** The result, in plain verbs.
4. **Why believe it?** Real proof, previews, the creator's own work.
5. **What happens when I pay, and what if it's wrong for me?** Delivery, access, licence, the real refund policy (`get-store-policy` with `type: "refund"` and `locale` `en` or `ar`). If the refund answer sends buyers to the store's email, check that the support email in `get-store-settings` looks like a working address first; if it looks mistyped, tell the person to fix it in the dashboard settings before publishing.

Fix gaps with `update-product` before publishing, or say what you need from the person. Also check the file or link, images and SEO fields.

### 7. Launch discount (optional)

Only with a real end date and an audience waiting; for a full launch with announcements, hand off to `plan-a-launch`. Agree the values, the person creates the discount in the dashboard (there is no create tool), then `list-discounts` finds it and `update-discount` adjusts it. Never promise scarcity the store can't enforce.

### 8. Publish and share

Ask: `published` or `unlisted` (by link only). `set-product-status`, then `share-store-link` with `productId` and `channel` if known. Give the link and one next step. After launch, `list-reviews` and `reply-to-review` turn first reviews into proof (see `references/store-steps.md`).

## Ask or decide

Decide: product type, category, a Latin handle before first share, SEO fields, page order, which objections to answer, image order.

Ask: price and any price change, contents, each objection's answer, the creator's own facts for "The creator" section, how long access lasts, licence and refund terms beyond the store policy, publishing, any discount, any claim about results, reviews or buyers.
