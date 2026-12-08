# Product copy and page structure

Contents
1. Title and headline
2. Description structure (product HTML)
3. Price and button wording
4. FAQ set
5. Proof
6. Download page: section order
7. Membership or community page: section order
8. Worked example: a download description
9. Final check

Apply write-like-a-person to everything here. This file covers what goes where on a product. It doesn't repeat the writing rules.

## 1. Title and headline

The title names the product plainly. A result is welcome if it's true.

- Good: "Freelance finance Notion template", "Soft film wedding presets for Lightroom", "Sourdough from scratch: a 3-week plan".
- Weak: "The Ultimate Freelance Money System", "Preset Masterclass Bundle", anything with an emoji.

A headline on a sales page is the result plus the scope or audience, in 7 words or fewer where possible: "Know your tax bill before it arrives." The subhead is one sentence of concrete scope: "A Notion workspace with 6 linked pages, set up in 10 minutes."

Use "Ultimate", "Masterclass" or "Bundle" only if it's already the creator's brand name. Never "bundle" as a selling point: bundles don't exist on TCC.

## 2. Description structure (product HTML)

Write it in this order. Use h3 in `create-product-draft` and h2 or h3 in `update-product`. Keep paragraphs to two or three sentences. Use a list only for parallel items, such as contents or outcomes.

1. **The problem, in the buyer's words.** One or two sentences, a scene they'll recognise. "You send an invoice, forget it, and find out three weeks later it was never paid."
2. **What it is.** Format and size: pages, files, presets, app, version. Counts, not adjectives.
3. **What you'll be able to do.** Three to six outcomes, each starting with a verb. "See every unpaid invoice on one page." Never "gain valuable insights".
4. **Who it's for, and who it isn't for.** Two short lists or two sentences. Saying who shouldn't buy builds trust and cuts refunds.
5. **What happens after you pay.** For a download: "You can download the files right after paying." Add email or account details only when the creator confirms how their store delivers. For a url product: "After paying you get the duplicate link for Notion." Only state access terms the creator confirms.
6. **Short FAQ,** if there's room (see section 4).

Leave out: a recap paragraph, "In this ebook you will discover…", a list of features with bold labels, and anything the creator hasn't confirmed.

## 3. Price and button wording

- Show the price as the buyer sees it: "USD 29". In tool calls it's 2900 cents. Say both to the person.
- Button text is a verb plus the object: "Buy the template", "Get the presets", "Join the community". One wording per page. Leave the price out of the label; the buy element already shows the live price next to it.
- Never "Submit", "Click here", "Get started now!" or "Buy now 🔥".
- No exclamation marks near money. No jokes on checkout, refund or price lines.
- A launch discount sentence names the end: "20% off until Friday 18:00 Riyadh time with LAUNCH20." Only if the discount's `endsAt` matches.

## 4. FAQ set

Three to six real questions. Each answer starts with yes, no or the fact, then one sentence of detail.

Pick from:
- **Format and app.** "Which apps does it work in? Lightroom Classic and Lightroom mobile, version 7 or later."
- **Level.** "Do I need experience? No. The guide starts with importing the first preset."
- **Access.** How and for how long, exactly as the store works. Ask the creator if unsure.
- **Licence** (downloads). "Can I use it for client work? Yes, for your own clients. You can't resell the files."
- **Refunds.** Read the real policy with `get-store-policy` (`type:"refund"` and the `locale`). Quote its terms; never invent a guarantee.
- **Device.** "Does it work on a phone? Yes, the PDF reads on any phone; the template needs the Notion app."

## 5. Proof

Use in this order, and only what's real:
1. Reviews from buyers, from `list-reviews`. Quote exactly, with the name the reviewer used.
2. Results the creator tells you about, in their words.
3. The creator's own before and after work.
4. A preview: sample pages, a screenshot, a free page of the ebook.

With no proof yet, show more of the product instead. Never write a testimonial, rating, buyer count or "as seen in".

## 6. Download page: section order

For a template, ebook, preset pack or printable:

1. **Hero that shows the product.** A real screenshot or page spread, one line on what it is and who it's for, and the buy element (it shows the live price).
2. **What's inside.** Exact contents and counts: "42 presets, 3 install guides, works on desktop and mobile."
3. **Preview gallery.** Three to six real images or pages.
4. **How it works after buying.** One or two sentences.
5. **Proof,** only if real.
6. **FAQ:** format, app and version, licence, refunds.
7. **Final call to action** with the same button text as the hero.

Most of this fits in the description plus the product images. A custom product layout is only worth it when the preview gallery needs more room; that's design-a-storefront's job.

## 7. Membership or community page: section order

A community on TCC is free or paid once to join. There are no recurring payments. Never write "/month", "monthly", "cancel anytime" or "membership renews".

1. **Hero.** Who the room is for and what happens inside, in one line. The join button.
2. **What members do there.** The real categories, the courses in its classroom, any perks that exist today.
3. **Who runs it.** The host's photo and why they host this room.
4. **What a week looks like.** Only rhythms the host will really keep: "A critique thread every Monday."
5. **FAQ:** that joining is paid once with no renewal, how access works, the rules.
6. **Final call to action.**

The community's own text is edited with `update-community`; read it with `get-community`. Everything after creation belongs to run-my-community.

## 8. Worked example: a download description

Input from the creator: a Notion template for freelancers, 6 pages (clients, projects, invoices, expenses, tax set-aside, weekly review), USD 29, personal and client use, no reselling. Store refund policy: refunds within 14 days.

Output `description_html`:

```html
<p>You send an invoice, forget about it, and find out three weeks later that it was never paid. Then tax season arrives and you guess.</p>
<h3>What it is</h3>
<p>A Notion workspace with 6 linked pages: clients, projects, invoices, expenses, tax set-aside and a weekly review. You duplicate it into your own Notion in one click.</p>
<h3>What you can do with it</h3>
<ul>
<li>See every unpaid invoice and how late it is on one page.</li>
<li>Log an expense from your phone in under a minute.</li>
<li>Know how much to set aside for tax from each payment.</li>
<li>Close each week with a 10-minute review of money in and out.</li>
</ul>
<h3>Who it's for</h3>
<p>Freelancers with 3 to 20 clients who already use Notion. If you have an accountant who runs your books, you probably don't need it.</p>
<h3>After you pay</h3>
<p>You get the duplicate link straight away. It's yours to use for your own work and your clients' projects. Reselling the template isn't allowed.</p>
<h3>Refunds</h3>
<p>Refunds within 14 days, as the store's refund policy says.</p>
```

SEO title (60 or fewer for `create-product-draft`): "Freelance finance Notion template: invoices, expenses, tax"
SEO description (160 or fewer): "A Notion workspace for freelancers to track clients, unpaid invoices, expenses and tax set-aside, with a 10-minute weekly review."

Price: `price_cents: 2900`. Button: "Buy the template".

## 9. Final check

Before showing the copy to the person, check:
- Every number came from the creator or the product.
- Nothing implies a subscription, payment plan, bundle, lifetime updates or a guarantee the store doesn't offer.
- No banned words or stock shapes (write-like-a-person's tell-check).
- Sentence case in title, headings and buttons.
- No price typed into the description or button labels; the buy element shows it. The button text is the same everywhere.
- Arabic copy, if any, was written as Arabic, with one form of address and Western digits.
