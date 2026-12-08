---
name: get-found
description: Helps a creator's store on The Creators Company get found in Google and cited in AI answers (ChatGPT, Claude, Perplexity, Google AI Overviews). Audits the SEO titles, descriptions and URL handles of the store, products, pages and blog, rewrites them to fit the limits, adds answer-first text and FAQs, and plans blog articles that link to products. Use when the user says "SEO", "nobody finds my store", "rank on Google", "show up in ChatGPT", "AI search", "meta description", "blog ideas" or "what should I write about".
---

# Get found

Google and AI assistants reward the same pages: ones that say plainly what they are, answer the question someone asked, and carry facts nobody else has. This skill fixes what the store's own fields control and is honest about the rest.

All tools named here belong to The Creators Company connector. If they are not available, tell the person to connect it on this plugin's page (or under Connectors), then try again.

Every word a visitor or search engine reads, SEO fields included, goes through **write-like-a-person**. Arabic follows its Arabic rules. Apply them; don't restate them.

## Ground rules

- **Never invent.** No testimonials, student counts, ratings, results, "bestseller" labels or scarcity. AI answers quote numbers, so every number comes from the creator or a tool.
- **Count characters before every write.** SEO titles 70, descriptions 170. Store fields over the limit are cut silently; product and article fields are refused ("Rejected: seoTitle (max)"). Aim for 50 to 60 and 120 to 160.
- **The store title is a suffix on every page.** Products, pages and articles show in search as "<their SEO title> - <store SEO title>" (the store name when that is empty). Keep the store SEO title short, never put the store name in a product or article SEO title, and budget those titles as 60 minus the suffix.
- **No price or discount changes here.** Amounts are in cents (1500 is $15.00). If a price looks wrong, or the creator wants a discount, hand off to `sell-a-product`: any price change or discount of 50% or more needs the person's yes first.
- **Show old and new side by side, write after a yes.** Design edits stay drafts until the person publishes the theme in the dashboard.
- **Deletes** need the person's confirmation in a form, or happen in the dashboard.
- **Live URL handles stay put** unless the person agrees. A new `slug` on a published product or article breaks links already shared.

## Workflow

### 1. Store and language

`list-stores` if it's unclear which store. `get-store-settings`: name, `defaultLocale`, whether visitors can switch language, the current SEO title, description and sharing image (`metaImage`).

SEO fields have one value per store, product, page and article, with no per-language versions. Write them in the store's default language. On a bilingual store the second language only matters for product and article body text the creator writes separately.

### 2. Audit

Read first, report, then change. `references/field-limits-and-audit.md` has every field, the checklist and the report format.

- Products: `list-products` (published), then `get-product` for each.
- Pages: `list-templates` with `page_type: "page"`, or `list-link-targets` with `type: "page"`. No tool shows a page's current SEO title or description. Say so, and fetch the live page to read its `<title>` and meta description, which is what Google gets. Two "Home" entries are template records; the homepage in search is set by the store settings, not by a page.
- Blog: `list-articles`, `get-article` for each published one (capped at the latest 20; see the reference for finding product links).
- Legal: `list-store-policies`, only to confirm the pages exist.

Flag empty, too long, duplicated and generic fields, handles like `product-17`, descriptions with no answer near the top, and products no article links to. An empty product or article description is a duplicate: the page shows the store's description instead. Lead with the three fixes worth most.

**Placeholder products come first.** If a product's description is empty or filler ("description here", test text, lesson titles like "test"), flag it as the first fix. Ask the creator what it is, who it is for and what's inside, or hand it to `sell-a-product`. Don't write SEO for a product you can't describe from facts.

### 3. Find the words buyers use

Ask who buys and what problem they had before buying. Then list the searches per product (`references/ai-answers.md`, "What buyers type"):

- People search the problem or the outcome, rarely the product name.
- Arabic and English searches are different searches. Write each list from how that buyer talks.
- One page, one main search, so products don't compete with each other.

These tools show no search volumes. Say so, and point to Google's autocomplete, "People also ask" and Search Console.

### 4. Rewrite the fields

Show a table: field, old, new, character count. After a yes:

- Store, which is also the homepage in search: `update-store-settings` with `seo.metaTitle`, `seo.metaDescription`. Keep the title to the store name plus a 2 to 4 word topic, about 30 characters, since it ends every other title.
- Product: `update-product` with `product`, `seoTitle`, `seoDescription` (and `slug` only with consent).
- Page: `update-page` with `page`, `seo_title`, `seo_description`. Keep to 70 and 170 even though it accepts more. Never set SEO on the home page this way: it does not show, and the store settings win. After a page write, fetch the live page and check its `<title>` before telling the person it changed.
- Article: `update-article` with `article`, `seoTitle`, `seoDescription`, `excerpt`.

### 5. Make pages quotable

AI assistants lift short passages that stand on their own. Rewrite the top of each product description so the first two lines say what it is and who it is for, with specifics. Add a FAQ from real buyer questions. Patterns and before-and-after examples are in `references/ai-answers.md`. Save with `update-product` (`description` is HTML).

### 6. Plan the blog

Propose 5 to 10 article ideas from the creator's products, each with its main search, type and the product it links to (`references/article-recipes.md`). Write only the ones the person picks, as drafts with `create-article` (`title`, `slug`, `content`, `excerpt`, `seoTitle`, `seoDescription`, `subcategoryId`). Always pass a short `slug`: the draft is the only time a handle can be set without breaking shared links. Take product links from `list-products` with `status: "published"` (its `url` is the full address), never from `list-link-targets`, which also lists drafts. Publishing is the person's call.

### 7. Outside the tools' reach

- The store builds its own `sitemap.xml`, `robots.txt`, structured data for products, courses and articles, and language alternates. No tool edits them and nothing needs doing.
- Page speed, image compression and llms.txt can't be set from tools.
- The store's sharing image (`metaImage`), shown when a link is shared on WhatsApp, X or other social apps, is set in the dashboard. When it's empty, shared links show the logo.
- Search Console is the person's to set up: verify their domain at search.google.com/search-console (with a DNS record at their registrar if they use a custom domain), then submit the sitemap.
- Mentions elsewhere count more for AI answers than anything on the store: YouTube videos that answer one question, podcasts, guest posts, honest forum answers. See `references/ai-answers.md`.

## Check before you finish

- [ ] Every new field counted and within its limit, product and article titles with the store suffix added.
- [ ] No two pages share a title or description.
- [ ] No number, quote or claim the creator didn't give.
- [ ] Arabic text checked against the Arabic rules in write-like-a-person.
- [ ] No price, discount or published handle changed without a yes.
- [ ] The person knows which steps are theirs outside the tools.

## Related skills

- `write-like-a-person`: every line, both languages.
- `sell-a-product`: product pages, prices, launch discounts.
- `build-a-course`: course descriptions and lesson titles.
- `design-a-storefront`: page layout, such as a FAQ section in the design.
