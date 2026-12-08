# Field limits and the audit

## Contents

1. Every SEO field the tools can read and write
2. How to count
3. The audit checklist
4. The audit report
5. Title and description patterns

## 1. Every SEO field the tools can read and write

| What | Read with | Write with | Title | Description | Handle |
|---|---|---|---|---|---|
| Store (the homepage in search, and the suffix on every other title) | `get-store-settings` | `update-store-settings` → `seo.metaTitle`, `seo.metaDescription` | 70, longer is cut; write about 30 | 170, longer is cut | none |
| Product or course | `get-product` | `update-product` → `seoTitle`, `seoDescription`, `slug` | 70, longer is refused; the product title is used when empty | 170, longer is refused; the store description when empty | after `/products/`, letters, numbers, `-` and `_`, 3 or more |
| Blog article | `get-article` | `update-article` / `create-article` → `seoTitle`, `seoDescription`, `excerpt`, `slug`, `subcategoryId` | 70, longer is refused; the article title when empty | 170, longer is refused; the excerpt when empty, then the store description | after `/blog/`, letters, numbers, `-` and `_`, 3 or more |
| Store page (not the homepage) | no tool returns its SEO fields; fetch the live page | `update-page` → `seo_title`, `seo_description`, `slug`, `title` | tool takes 255, write 70 or fewer | tool takes 500, write 170 or fewer | the page address |

Notes:

- **Every title but the homepage's is shown as "<its SEO title> - <store SEO title>"**, or "- <store name>" when the store title is empty. A 43-character product title under a 37-character store title becomes 83 characters in search, and Google cuts it. So: keep the store SEO title to the name plus a 2 to 4 word topic (about 30 characters), never repeat the store name in a product, page or article SEO title, and budget those titles as 60 minus the suffix length (about 27 with a 30-character store title plus " - ").
- **The homepage uses the store SEO title and description.** `update-page` on the home page answers only "Home is at /..." and the SEO it was sent does not show. Don't use it for the homepage.
- **Empty descriptions are duplicates.** A product, page or article with no description of its own shows the store's description (an article tries its excerpt first). Ten products without one share the same text in Google.
- **Sharing image.** `get-store-settings` returns `metaImage`, the picture shown when a store link is shared on WhatsApp, X and social apps. When it's empty, the logo is used. The person sets it in the dashboard.
- **Article categories are the platform's shared list**, the same for every store (for example Writing & Publishing > Resources), not ones the store made. Pick the closest child from `list-article-categories` for every article. It labels the article and filters the blog.
- **Product durations.** `get-product` reports lesson and course lengths (`duration`, `totalDuration`) without a reliable unit; a value of 8 may be seconds, not minutes. Don't quote a length in SEO or a description unless the creator confirms it.
- A new product or article title never changes its handle. Change `slug` on purpose or not at all.
- A handle already used by another product or article in the store is refused. Pick another.
- An empty article `seoDescription` falls back to the `excerpt`, so a good excerpt covers both. Still write the SEO description when the excerpt is longer than 170 characters.
- Draft products and articles are not in search. Unlisted products are for sale by link only; don't spend effort on their SEO.

## 2. How to count

Count every character, spaces included. Arabic letters count one each; diacritics (tashkeel) add characters, so leave them out of SEO fields. Write the count next to each proposed field in the table you show the person. If a store title or description is over the limit, the store cuts it silently mid-word, so trim it yourself. Product and article fields over the limit are refused with only "Not done. Rejected: seoTitle (max)." (or `seoDescription`), which doesn't say the limit or the length sent: recount and shorten. For titles, count the store suffix too (section 1).

Search results show about 50 to 60 characters of a title and 120 to 160 of a description, less on phones. Put the words that matter in the first 50.

## 3. The audit checklist

For each item, note one of: empty, too long, too short (under 30 for a title, under 70 for a description), duplicate, generic, fine.

**Store**
- SEO title is the store name plus a short topic, about 30 characters, because it ends every other title in the store.
- SEO description names the main topic, the kind of products and one concrete fact.
- Default language matches the buyers. SEO fields have one value each, with no per-language versions, so write them in the default language, even on a bilingual store.
- Sharing image (`metaImage`) set, and not just the logo. Set in the dashboard.

**Each published product**
- Description is real, not empty or placeholder text. If it is, that's the first fix, before any SEO (ask the creator or hand to `sell-a-product`).
- `seoTitle` is not empty, not a copy of the product title when the title is a brand-style name ("The Golden Hour Kit" says nothing to a searcher), and has no store name in it.
- `seoDescription` is not empty (empty means it shares the store's description) and is not the first 170 characters of the description cut mid-sentence.
- Handle is readable words, not `product-1234` or a random string. Arabic stores: a short Latin transliteration or English words read better in links shared on social than percent-encoded Arabic.
- Description's first two lines answer what it is and who it is for.
- Description has the facts AI answers quote: what's inside with counts, length, format, level, what the buyer can do after.
- A FAQ section exists if buyers ask the same things.
- At least one article links to it. `list-articles` returns no content, so this takes one `get-article` per published article; cap it at the latest 20 and say so if there are more. Search each article's content for `/products/<slug>` in both raw and percent-encoded form, because Arabic slugs come back encoded in hrefs.

**Each published article**
- SEO title and description set and specific.
- First paragraph answers the question in the title.
- Links to at least one product, and to related articles.
- Has a category (`subcategoryId`) from the platform's shared list.

**Across the store**
- No two pages share a title or a description. Count every product, page and article with an empty description as sharing the store's.
- No two products or articles target the same main search.
- Legal pages exist (`list-store-policies`). They don't need SEO work.

## 4. The audit report

Keep it short. One line per finding, grouped, with the top three fixes first.

```
<Store> search check

Fix first:
1. The store's search title is empty, so Google shows only "<Store name>". Proposed: "<Store name>: watercolour courses" (about 30), short because it ends every product and article title.
2. 4 of 6 products have no search description, so all four show the store's description and share the same text in Google.
3. No blog articles link to the two best sellers.

Products
- Loose landscapes course: search title is the product title (fine); description cut mid-sentence; handle "course-3".
- ...

Articles
- 2 published, both with empty search descriptions and excerpts.

Not something the tools can change: sitemap, robots.txt and structured data are built by the store. Search Console is yours to set up (I'll walk you through it).
```

## 5. Title and description patterns

**Product SEO title:** what it is + who or what for + the distinguishing fact. Never the store name: the store adds " - <store SEO title>" itself. With a 30-character store title, the full title stays near 60 when this one is about 27 to 35. Put the main words first so a cut still reads.

- "Watercolour landscapes for beginners" (36)
- "Lightroom presets for indoor photos" (35)
- «خط الرقعة للمبتدئين في 6 أسابيع» (31)

**Product SEO description:** the answer to "what do I get", one specific, then the format or level. No call-to-action fluff like "Buy now!" unless the creator writes that way.

- "Learn to paint loose, bright landscapes from your first wash to a finished A4 painting. 18 short video lessons, materials list included." (136)

**Article SEO title:** the question or task as people type it, answered by the article.

- "How much should a beginner charge for wedding photos?" (53)
- «كيف تسعر جلسة التصوير الأولى؟» (29)

These also get the store suffix, so a 53-character article title runs long in search. Keep the question and drop the rest when the store title is long.

**Store SEO title:** name + a 2 to 4 word topic, about 30 characters. It is the homepage title and the suffix on every other title in the store.

- "<Store name>: calligraphy courses"

Bad, for comparison:

- "Home" / "Welcome to my store" / the store name alone.
- "Best Ultimate Complete Masterclass Course 2026 Learn Fast" (keyword pile).
- An English title on an Arabic-only store.
