# The sales page

On a TCC store the product page is the sales page. Its words live in the product description (`update-product` `description`), its pictures in the product images, and the price and buy button in the buy element the theme already shows. This file sets the order of what a buyer reads. `product-copy.md` covers titles, wording and the FAQ; `objections.md` lists the doubts to answer.

Write every line per `write-like-a-person`.

## Contents
- The order
- Section by section
- Short page or long page
- Download, link, community and course pages
- The five buyer questions
- Before and after: one page fixed

## The order

1. Who it's for
2. The result
3. What's inside
4. Proof the creator really has
5. The creator
6. FAQ that answers real objections
7. Price terms and guarantee, only if real

A buyer reads top to bottom and stops when they've decided. The first two sections decide whether they read on. Most "it isn't selling" pages fail there, not at the price.

## Section by section

### 1. Who it's for

Open on the buyer's situation, in words they would use about themselves. One or two sentences, a scene they recognise.

- "You send an invoice, forget it, and find out three weeks later it was never paid."
- Not: "Are you ready to take control of your finances?"

Name the person plainly somewhere near the top: "For freelancers with 3 to 20 clients who already use Notion."

### 2. The result

What they will have or be able to do after using it, in plain verbs. Three to six lines, each a thing they can check.

- "See every unpaid invoice and how late it is on one page."
- Not: "Gain clarity and confidence."

The result must be something the product actually delivers on its own. Never promise income, clients, followers or weight lost unless the creator gives you real, typical numbers and says you can use them.

### 3. What's inside

Exact contents with counts and formats: pages, files, presets, lessons, minutes, apps and versions. "42 presets (.xmp and .dng), 3 install guides, works on Lightroom desktop and mobile."

Count only what will exist at launch. A lesson still waiting for its video can be counted when the creator plans to record it before launch; keep the product a draft until that to-do list is done. If something may not make it, leave it out of the count.

Pair it with images of the real thing: page spreads, screenshots of the template in use, before and after. A buyer believes what they can see.

### 4. Proof the creator really has

In this order of strength, and only what exists:
1. Reviews from buyers (`list-reviews`), quoted exactly with the name the reviewer used, with the creator's yes.
2. Messages from buyers or clients the creator shares and is allowed to quote.
3. The creator's own work or results, described in their words with their numbers.
4. A free sample: a page of the ebook, a preview lesson, one preset.

With no proof yet, show more of the product (sample pages, a walkthrough image) and leave this section out. Never write a testimonial, rating, buyer count, "as seen in", or a result the creator didn't give you.

### 5. The creator

Two to four sentences: who made it, why they can teach or build this, what they do day to day. Working facts beat titles: "I've run my studio's books in this template since 2021" says more than "finance expert". Only what the creator tells you. Their photo, if they have one, does more than a paragraph.

No creator facts yet: leave this section out and add it to the questions in your report ("Two or three lines about you would help this page: what you do and how long you've done it").

### 6. FAQ that answers real objections

Three to six questions buyers actually ask. Start with the ones the creator hears in DMs; fill from `objections.md`. Each answer opens with yes, no or the fact, then one sentence. Wording and examples are in `product-copy.md`.

The refund answer quotes the store's real policy from `get-store-policy` (`type: "refund"`, `locale` `en` or `ar` to match the store's default language).

### 7. Price terms and guarantee, only if real

The buy element shows the live price; don't type the price into the description. This section is for terms around it:
- A guarantee only if the creator offers one and the store policy allows it. State its conditions exactly. Don't invent "100% satisfaction guaranteed".
- A launch discount sentence only when a real discount with that end date exists: "20% off until Friday 18:00 Riyadh time with LAUNCH20."
- One-time payment: "One payment, yours to keep" is fine if true. Never "per month", "cancel anytime" or payment plans.

If none of these apply, leave the section out. The page ends on the last FAQ answer and the buy button.

## Short page or long page

Length follows the price and how much explaining the product needs, not a template.

| Product | Page |
|---|---|
| Low price, obvious product (a preset pack, a printable) | Sections 1 to 3, images, a short FAQ. A few hundred words. |
| Mid price, needs some trust (a template system, an ebook) | All sections, FAQ of four to six. |
| Higher price or a big promise (a course, a community) | All sections, more inside detail (the outline), more proof. |

Cut any section that says nothing specific. A short page with real details sells better than a long page of filler.

## Download, link, community and course pages

- **Download:** say the format and what opens it, the file size if large, and that the download is available right after paying.
- **Link (`url`):** say plainly the buyer gets a link, to what, and which account they need ("a duplicate link for your own Notion workspace").
- **Community:** who it's for, what members do there each week (only rhythms the host will keep), who runs it, and that joining is a one-time payment or free. Never "membership renews".
- **Course:** the outline is part of "What's inside"; the course outline element on the page reads it from the course, so good lesson titles sell. Name the student project as the result ("you finish by sending a real quote"). For access, use the delivery line in `product-copy.md`; ask the creator how long access lasts before writing anything about it.

## The five buyer questions

After saving, read the page with `get-product` as a stranger who knows nothing about the creator. Every one of these must be answered on the page:

| # | The buyer asks | Answered by | Missing looks like |
|---|---|---|---|
| 1 | What is it, exactly? | What's inside, images | "A complete system" with no counts or format |
| 2 | Is it for me? | Who it's for, who it isn't | Everyone is the audience |
| 3 | What will I be able to do? | The result | Feelings ("confidence") instead of actions |
| 4 | Why should I believe it works? | Proof, samples, the creator | Claims with nothing behind them |
| 5 | What happens when I pay, and what if it's wrong for me? | FAQ, refund policy, delivery line | No word on delivery, access, licence or refunds |

If one is missing, fix it with `update-product` before publishing, or tell the person what you need from them to fix it (usually proof or the refund terms). In a page review, report which of the five fail, in that order, and the one change that would fix each.

## Before and after: one page fixed

Before:

```html
<h3>Unlock your financial freedom</h3>
<p>The ultimate Notion system for freelancers who want to take control of their money and elevate their business. Join hundreds of happy users!</p>
```

Fails questions 1, 2, 3 and 4, and "hundreds of happy users" is invented.

After:

```html
<p>You send an invoice, forget it, and find out three weeks later it was never paid.</p>
<h3>Who it's for</h3>
<p>Freelancers with 3 to 20 clients who already use Notion. If an accountant runs your books, you probably don't need it.</p>
<h3>What you can do with it</h3>
<ul>
<li>See every unpaid invoice and how late it is on one page.</li>
<li>Know how much to set aside for tax from each payment.</li>
</ul>
<h3>What's inside</h3>
<p>A Notion workspace with 6 linked pages: clients, projects, invoices, expenses, tax set-aside and a weekly review.</p>
<h3>Who made it</h3>
<p>I've run my own design studio's money in this workspace for three years. This is the cleaned-up version.</p>
<h3>Questions</h3>
<p><strong>Do I need a paid Notion plan?</strong> No. It works on the free plan.</p>
<p><strong>What if it isn't right for me?</strong> Refunds within 14 days, as the store's refund policy says.</p>
```

Every fact in the "after" (three years, the free plan, 14 days) has to come from the creator or the store policy. If it didn't, ask.
