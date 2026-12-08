# Copy by type, and where to save it

Read the section for the text you are writing, then the save table before you call a tool.

## Contents

1. Product and course pages
2. Titles and headlines
3. Lesson titles
4. Calls to action
5. FAQ answers
6. Review replies
7. Community posts
8. Captions and emails
9. Policies
10. SEO fields
11. Store name and subtitle
12. Common mistakes
13. Where each text is saved

## 1. Product and course pages

Lead with the specific. One idea per paragraph, two or three sentences, with a short sentence now and then. Prose by
default; a list only when the items are parallel. The description is HTML (`h2`, `h3`, short paragraphs), in this
order:

1. The problem in the buyer's words, as a scene they will recognise.
2. What it is: format and size (lessons, total hours, pages, files, the app it runs in).
3. Three to six outcomes, each starting with a verb.
4. Who it is for, and who it is not for.
5. What happens after buying: how access works, from the product type and the store's refund policy.
6. A short FAQ, if the page design does not already carry one.

Proof is real reviews from `list-reviews`, or results the person tells you. Nothing else. With no proof yet, leave
the section out and offer a free preview lesson, a screenshot or a sample page instead.

**When the facts are thin.** If you have facts for fewer than three of the parts above, write only those parts
(usually what it is, its size and what happens after buying), save that short version once the person agrees, and
list the missing facts for them. A short honest description beats a padded one. Never fill the structure with
guesses.

## 2. Titles and headlines

Result plus scope or audience, seven words or fewer where possible: "Sourdough from scratch: a 3-week course", "Edit
reels on your phone in 10 minutes". No "Ultimate", no "Masterclass" unless that is already the creator's brand.

## 3. Lesson titles

Sections are stages ("Start here", "Your first wash"). Lessons are tasks or outcomes: "Mix a sky that doesn't go
muddy", not "Lesson 3: Colour theory".

## 4. Calls to action

A verb plus the object, with the price where it fits: "Enrol for USD 79" (on the page, write the price the way the
store shows it, such as with a dollar sign), "Buy the template", "Join the community". One wording per page, used
the same way everywhere. Never "Submit", "Click here" or "Get started now!".

## 5. FAQ answers

Start with yes, no or the fact, then one sentence of detail: "Do I need experience? No. Lesson 1 starts with how to
hold the brush."

## 6. Review replies

Thank the buyer for something specific they said, answer the point they raised, and stop. For a bad review:
acknowledge, state the fact or fix, offer one next step. No defensiveness, no copy-paste thanks, no "Great review!",
no discount offers you cannot create, no promise of an update the creator hasn't agreed to.

## 7. Community posts

Write as the host talking to members: one topic, a question or task at the end if the post wants replies. No
announcement voice ("We're thrilled to share..."). The news goes in the first line.

## 8. Captions and emails

**Captions.** The first line is the hook: a fact, a number or a scene, never "Ready to...?". Then two to four short
lines and one action ("Link in bio"). Hashtags only if the creator uses them, a few, at the end. Emoji only if the
creator's own posts use them, and never as bullets.

**Emails and messages.** The reason in the first line, one concrete detail, one action or question, a one-line close.
No "I hope this finds you well", no "Feel free to reach out". Automation emails (abandoned checkout, review request,
win-back) are edited in the dashboard: hand the person the finished text to paste.

## 9. Policies

Plain and exact. Say what the store does, not what stores in general do. Use the store's real terms from
`get-store-policy`, never a refund window or promise the creator has not set. This is a draft for the creator to
approve, not legal advice; say so when you hand it over. Checkout, price, refund and policy text stays calm and
literal: no jokes, no exclamation marks near money.

## 10. SEO fields

`seoTitle` up to 70 characters and `seoDescription` up to 170: plain sentences with the main keyword, no puffery,
no keyword lists. The store's own `seo.metaTitle` and `seo.metaDescription` have the same limits, and the tool cuts
longer text, so count before you save. A new product made with `create-product-draft` takes tighter limits:
`seo_title` up to 60 and `seo_description` up to 160.

## 11. Store name and subtitle

The subtitle sits under the store name. Say what is sold in two to six words, in the creator's words: "Lettering
lessons and printable practice sheets", «دروس خط الثلث وكراسات تمرين». No slogan, no "where X meets Y".

If the creator's subtitle already says what is sold, keep it. Change it only to add a missing fact, such as the
format. Don't rename the store unless the person asks.

## 12. Common mistakes

- **Writing about the creator's feelings instead of the work.** "I'm so excited to share" becomes the news itself in
  the first line.
- **Selling the syllabus instead of the change.** "Module 2 covers colour theory" says less than "By week 2 you mix
  a sky that stays clean".
- **One-size tone.** A caption can be loose; checkout, price, refund and policy text cannot.
- **Placeholders left in.** "[Your name]", "Jane Doe", "Lorem ipsum", sample text from `list-product-templates` or a
  preset. Rewrite every line of a template in the creator's voice.
- **Translating.** An Arabic page that keeps English word order, commas and idioms reads as machine text to every
  Arabic reader. Write it fresh (`arabic.md`).
- **Over-polishing a casual creator.** Cut the banned words; keep their voice (`voice.md`).

## 13. Where each text is saved

Show the draft in chat first. Save only after the person agrees, and save only the fields that changed.

| Text | Tool and arguments |
|---|---|
| Product title, description, SEO | `update-product` with `product`, plus `title`, `description` (HTML), `seoTitle`, `seoDescription`. Never pass `price` or `salesPrice` when saving text: leaving them out keeps the current prices, whatever the tool's schema text says |
| New product from scratch | Hand back to `sell-a-product` or `build-a-course`; they call `create-product-draft` with your `title` and `description_html` |
| Lesson title or text lesson body | `update-course-content` with `product`, `content`, `title`, `description` (HTML) |
| Review reply | `reply-to-review` with `review_id` and `response`. It shows publicly on the storefront and replaces any earlier reply |
| Blog article | `create-article` with `title`, `content`, `excerpt`, `seoTitle`, `seoDescription` (it starts as a draft), or `update-article` with `article` |
| Community post | `create-community-post` with `community`, `categoryId`, `body` (HTML), `title`. It publishes straight away unless `status: "hidden"`, so get a clear yes first |
| Community name or description | `update-community` with `community`, plus `title` or `description` (HTML). Never pass `price`, `salesPrice` or `pricing` when saving text |
| Store name, subtitle, SEO | `update-store-settings` with `name`, `subtitle`, `seo{metaTitle, metaDescription}`. The subtitle is up to 255 characters and can't be emptied; `metaTitle` up to 70, `metaDescription` up to 170 |
| Refund, privacy or terms page | `update-store-policy` with `type`, `locale`, `body` (HTML) |
| Text on a designed page | Hand back to `design-a-storefront`; it places text with `update-node`. Those edits stay a draft until the person publishes the theme in the dashboard |
| Automation emails | Read the current wording with `get-store-automation` (`template`: `abandoned_checkout_recovery`, `review_request` or `win_back`). Editing it is done in the dashboard, so hand the person the finished text to paste |
| Captions and other off-store text | Nothing to save; give the person the text to copy |

For a bilingual store (`multiLanguageEnabled` true in `get-store-settings`), languages are saved differently by
field:

- Policies take `locale`: call `update-store-policy` once per language.
- Text props on page elements take `{"en": "...", "ar": "..."}`, or `update-node` with `language` to write one side
  and keep the other. `design-a-storefront` places this text.
- Store name, subtitle and SEO, and product title, description and SEO, hold one language only. Write them in the
  store's `defaultLocale`. Tell the person the other language can't be set through these tools, so visitors in that
  language see the same text.
