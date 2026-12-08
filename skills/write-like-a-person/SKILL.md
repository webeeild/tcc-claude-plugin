---
name: write-like-a-person
description: Writes and edits customer-facing text for a The Creators Company store in English and Arabic so it reads like the creator wrote it, with banned words and sentence shapes, structure rules, before-and-after pairs and a final self-check. Use for any copy a buyer, member or visitor will read, such as a product title or description, course sales page, lesson or curriculum titles, FAQ, call-to-action button, SEO title, store tagline, about page, blog article, community post, review reply, email wording or refund and privacy policy. Also use when the user says the copy sounds like AI, generic, robotic or salesy, or asks to rewrite, tighten, translate or humanize store text. Other TCC skills defer to it for wording.
---

# Write like a person

This skill decides how store text sounds. Other skills decide what to build and where it goes:
`launch-my-store`, `sell-a-product`, `build-a-course`, `design-a-storefront`, `run-my-community` and
`weekly-store-check-in` each hand their wording here. When one of them needs a headline, a description, a
lesson title or a reply, write it with the rules below, then return to that skill's steps.

The tools named here belong to The Creators Company connector. If they are not available, tell the person
to connect The Creators Company connector on the plugin's page (or under Connectors), and offer to draft
the text in chat in the meantime.

## What good looks like

Good store copy names the thing, the buyer, the size and the price, and then stops. A reader can tell
what they get, who it is for and what happens after they pay, without reading a word twice.

- Before: "Unlock your creative potential with our comprehensive watercolour masterclass."
- After: "Paint loose, bright landscapes in 6 weeks. 18 short lessons, from your first wash to a finished A4 painting."

The second version is shorter, has two numbers the creator can stand behind, and has no word a person
would not say out loud.

## The three habits that fix most AI-sounding text

1. **State the fact and stop.** Cut any half-sentence that explains why the first half matters
   ("..., making it perfect for busy creators"). If the fact is too thin to stand alone, find a better fact.
2. **Use plain verbs.** "Is", not "serves as". "Has", not "boasts" or "features". "Use", not "leverage".
3. **Break the stock shapes.** When you spot one, rebuild the sentence instead of swapping a synonym:
   - three padded adjectives in a row ("clear, actionable and transformative");
   - "Not just X, it's Y", "This isn't X. It's Y.", "No X. No Y. Just Z.";
   - a participle tail ("..., ensuring a smooth experience");
   - an upbeat closer or a recap paragraph.

The full list of banned words, phrases and shapes is in `references/banned-patterns.md`. Read it before
the first draft of any long piece (a sales page, an article, a policy) and before the self-check.

## Workflow

### 1. Find the store and its voice

1. If it is unclear which store the person means, call `list-stores` and ask. Pass the store's name or
   address as `store` in every later call. Never pick a store because a name in the data suggests it.
2. Call `get-store-settings` (The Creators Company connector) for `defaultLocale`, whether the store is
   bilingual, the store name and subtitle. A bilingual store needs both languages, each written on its own.
3. Read the creator's existing words before writing new ones. Pick the call that fits the job:
   - a product: `get-product` with `product` (its id from `list-products`);
   - a course: `get-course-outline` with `product`;
   - reviews: `list-reviews`, filtered by `product_id` (a list of product ids) or `reply: "awaiting"`;
   - a policy: `get-store-policy` with `type` (privacy, terms, refund) and `locale`;
   - a community: `get-community` and `list-community-posts`.
4. Note the voice: first person or "we", formal or casual, short or long sentences, and in Arabic the
   form of address (singular or plural). Match it. The creator's voice wins over this skill's taste,
   except for banned words and invented facts.

### 2. Collect the facts before writing

Copy is only as good as its facts. Get these from the tools or the person:

- **What it is:** format and size (lessons, total hours, pages, files, the app it runs in).
- **Who it is for, and who it is not for.**
- **What the buyer can do after:** concrete outcomes, each one a verb.
- **Price:** from `get-product`. Prices are in cents. 4900 is USD 49.00. Show buyers the formatted amount.
- **Proof:** real reviews from `list-reviews`, or results the person tells you. Nothing else.
- **After purchase:** how access works, from the product type and the store's refund policy.

**Ask or decide?** Decide on wording, order, length and tone. Ask when a fact is missing: a student count,
a result, a credential, a refund promise, a date. One short question with your best guess attached
works well: "How many students have taken it? If you'd rather not say, I'll leave numbers out."
Never fill a gap with a plausible number.

### 3. Draft

Lead with the specific. Use one idea per paragraph, two or three sentences, and vary the rhythm with a
short sentence now and then. Prose by default; a list only when the items are parallel.

**Product and course copy.** Follow this order in the description HTML (`h2`, `h3`, short paragraphs):

1. The problem in the buyer's words, as a scene they will recognise.
2. What it is: format and size.
3. Three to six outcomes, each starting with a verb.
4. Who it is for, and who it is not for.
5. What happens after buying.
6. A short FAQ, if the page design does not already carry one.

**Titles and headlines.** Result plus scope or audience, seven words or fewer where possible:
"Sourdough from scratch: a 3-week course", "Edit reels on your phone in 10 minutes". No "Ultimate",
no "Masterclass" unless that is already the creator's brand.

**Lesson titles.** Sections are stages ("Start here", "Your first wash"). Lessons are tasks or outcomes:
"Mix a sky that doesn't go muddy", not "Lesson 3: Colour theory".

**Calls to action.** A verb plus the object, with the price where it fits: "Enrol for USD 79" (on the page,
write the price the way the store shows it, such as with a dollar sign), "Buy the template",
"Join the community". One wording per page. Never "Submit", "Click here" or "Get started now!".

**FAQ answers.** Start with yes, no or the fact, then one sentence of detail:
"Do I need experience? No. Lesson 1 starts with how to hold the brush."

**Review replies.** Thank the buyer for something specific they said, answer the point they raised,
and stop. For a bad review: acknowledge, state the fact or fix, offer one next step. No defensiveness,
no copy-paste thanks, no discount offers you cannot create.

**Community posts.** Write as the host talking to members: one topic, a question or task at the end
if the post wants replies. No announcement voice ("We're thrilled to share...").

**Policies.** Plain, warm, exact. Say what the store does, not what stores in general do. This is a draft
for the creator to approve, not legal advice; say so when you hand it over.

**SEO fields.** `seoTitle` up to 70 characters and `seoDescription` up to 170: plain sentences with
the main keyword, no puffery, no keyword lists.

**Arabic.** Write it in Arabic from the meaning, never line by line from English. Read
`references/arabic.md` before writing any Arabic, including a single button.

### 4. Inspire, then instruct

When the text explains something (an about page, a "how it works" block, a community welcome post), show
what it makes possible before listing steps. Use two to four concrete cases, each with a kind of buyer,
the exact setup and what they get:

- Strong: "If you shoot product photos for your own shop, lesson 4 walks you through one window, one
  sheet of white card and a phone. You'll have a usable listing photo by the end of it."
- Weak: "Grow your business with powerful features. Sales go up 40%." (no buyer, no setup, hype words,
  an invented number)

A case is a situation, not a testimonial. Never give it a name, a quote or a result that reads as a real
customer unless the creator gave you that customer's words. Real buyer stories go in only with the
creator's say-so.

### 5. Self-check, then fix

Run the checklist at the end of this file against the draft. Fix each hit by rewriting the sentence,
since swapping a synonym keeps the shape and the shape is the tell. Then run it once more.

### 6. Show it, get a yes, then save

Show the draft in chat first. Save only after the person agrees, and save only the fields that changed.

| Text | Tool and arguments |
|---|---|
| Product title, description, SEO | `update-product` with `product`, plus `title`, `description` (HTML), `seoTitle`, `seoDescription` |
| New product from scratch | Hand back to `sell-a-product` or `build-a-course`; they call `create-product-draft` with your `title` and `description_html` |
| Lesson title or text lesson body | `update-course-content` with `product`, `content`, `title`, `description` (HTML) |
| Review reply | `reply-to-review` with `review_id` and `response`. It shows publicly on the storefront and replaces any earlier reply |
| Blog article | `create-article` with `title`, `content`, `excerpt`, `seoTitle`, `seoDescription` (it starts as a draft), or `update-article` with `article` |
| Community post | `create-community-post` with `community`, `categoryId`, `body` (HTML), `title`. It publishes straight away unless `status: "hidden"`, so get a clear yes first |
| Community description | `update-community` with `community` |
| Store name, subtitle, SEO | `update-store-settings` with `name`, `subtitle`, `seo{metaTitle, metaDescription}` |
| Refund, privacy or terms page | `update-store-policy` with `type`, `locale`, `body` (HTML) |
| Text on a designed page | Hand back to `design-a-storefront`; it places text with `update-node`. Those edits stay a draft until the person publishes the theme in the dashboard |
| Automation emails | Read the current wording with `get-store-automation` (`template`: `abandoned_checkout_recovery`, `review_request` or `win_back`). Editing it is done in the dashboard, so hand the person the finished text to paste |

For a bilingual store, save each language on its own: policies take `locale`, and text props on page
elements take `{"en": "...", "ar": "..."}`.

## Limits that shape the words

- **Everything on a TCC store is a one-time payment.** There are no subscriptions, payment plans, bundles
  or upsells. Never write "per month", "/month", "cancel anytime", "3 payments of" or "bundle and save".
  A community is pay once to join, or free.
- **Prices and discounts.** Writing copy never changes a price. If the copy calls for a new price, a
  compare-at ("was") price or a discount of 50% or more, say exactly what will change, in cents and as
  the formatted amount ("4900 cents, USD 49.00"), and wait for a yes. A compare-at price is only honest
  if the product really sold at that price. Discounts themselves are created in the dashboard;
  `generate-discount-code` only suggests a code.
- **No invented proof.** Never write a testimonial, rating, student count, logo or "as seen in". With no
  proof yet, say less and show more: a free preview lesson, a screenshot, a sample page.
- **No false urgency.** No countdowns, "only 3 spots left" or "price goes up tonight" unless it is true and
  the person confirms it.
- **Claude cannot move money.** Copy must not promise a refund, payout or credit on the creator's behalf
  beyond what the store's own refund policy says.
- **Deletes are not writing.** If tidying text would mean deleting a product, article or lesson, stop and
  hand back to the owning skill. Deletes need the person's confirmation in a form, or happen in the dashboard.

## Common mistakes

- **Writing about the creator's feelings instead of the work.** "I'm so excited to share" becomes the
  news itself in the first line.
- **Selling the syllabus instead of the change.** "Module 2 covers colour theory" says less than
  "By week 2 you mix a sky that stays clean".
- **One-size tone.** Checkout, price, refund and policy text stays calm and literal, with no jokes and no
  exclamation marks near money.
- **Placeholders left in.** "[Your name]", "Jane Doe", "Lorem ipsum", sample text from
  `list-product-templates` or a preset. Rewrite every line of a template in the creator's voice.
- **Translating.** An Arabic page that keeps English word order, commas and idioms reads as machine text
  to every Arabic reader. Write it fresh.
- **Over-polishing a casual creator.** If the creator writes short and loose, keep it short and loose.
  Cut the banned words; keep their voice.

## Formatting rules

- Sentence case for headings, buttons and tabs.
- Bold rarely. Never the "**Bold label:** explanation" bullet pattern in store copy.
- At most one em dash per section, for a real break in thought. Never as punch, never chained.
- No emoji in headings, bullets, buttons or UI text.
- Ranges with an en dash or "to": "10–20 minutes", "3 to 12 minutes". Curly quotes and "…" in page copy.
- Western digits in both languages. Numbers in headlines and prices are digits.

## Final self-check

Run this on every draft before you show it. Each line is a yes or no.

1. Does the first sentence say what it is, for whom, or what it costs, with no wind-up?
2. Is every number, result, review and credential real and sourced from a tool or the person?
3. Is the price shown as the buyer will see it, matching the product? Did any price or discount change get a yes?
4. Zero words from the banned list in `references/banned-patterns.md`?
5. None of the stock shapes: rule of three, "not just X", participle tails, upbeat closer, recap?
6. No subscription, instalment, bundle or upsell wording?
7. No placeholders or template sample text left?
8. Sentence case everywhere, bold used rarely, at most one em dash per section, no emoji?
9. One call-to-action wording, used the same way everywhere on the page?
10. Lists only where items are parallel; paragraphs of two or three sentences?
11. Matches the creator's existing voice and point of view?
12. For Arabic: did it pass the self-check at the end of `references/arabic.md`?

If any answer is no, fix it and run the list again. Then show the draft, and say plainly what still
needs a fact from the person.
