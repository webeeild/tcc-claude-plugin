# Product copy and page structure

Contents
1. Title and headline
2. Description structure (product HTML)
3. Price and button wording
4. FAQ set
5. Proof, page order and objections
6. Worked example: a download description
7. Final check

Apply write-like-a-person to everything here. This file covers what goes where on a product. It doesn't repeat the writing rules.

## 1. Title and headline

The title names the product plainly. A result is welcome if it's true.

- Good: "Freelance finance Notion template", "Soft film wedding presets for Lightroom", "Sourdough from scratch: a 3-week plan".
- Weak: "The Ultimate Freelance Money System", "Preset Masterclass Bundle", anything with an emoji.

A headline on a sales page is the result plus the scope or audience, in 7 words or fewer where possible: "Know your tax bill before it arrives." The subhead is one sentence of concrete scope: "A Notion workspace with 6 linked pages, set up in 10 minutes."

Use "Ultimate", "Masterclass" or "Bundle" only if it's already the creator's brand name. Never "bundle" as a selling point: bundles don't exist on TCC.

## 2. Description structure (product HTML)

The section order is in `sales-page.md`: who it's for, the result, what's inside, proof, the creator, FAQ, and price terms only if real. In the description itself:

- Use h3 in `create-product-draft` and h2 or h3 in `update-product`. Paragraphs of two or three sentences. A list only for parallel items, such as contents or outcomes.
- Open on a scene the buyer recognises, not a question like "Are you ready to...?".
- Outcomes start with a verb: "See every unpaid invoice on one page." Never "gain valuable insights".
- Say who it isn't for. It builds trust and cuts refunds.
- The delivery line: for a download, "You can download the files right after paying." For a url product, "After paying you get the duplicate link for Notion." For a course, "The course opens right after paying, from your account on this store." For a community, "You join right after paying and open the community from your account on this store." Only access terms the creator confirms.
- How long access lasts: the store doesn't end a buyer's access on a timer, but the creator can remove it by hand. So ask the creator what they promise. Write "lifetime access" or "yours to keep" only if they say so; otherwise say nothing about duration.
- One language: title, description and SEO fields take no locale. On a store with more than one language, write them in the store's default language and tell the person the other language's visitors see the same text.

Leave out: a recap paragraph, "In this ebook you will discover…", a feature list with bold labels, and anything the creator hasn't confirmed.

## 3. Price and button wording

- Show the price as the buyer sees it: "USD 29". In tool calls it's 2900 cents. Say both to the person.
- Button text is a verb plus the object: "Buy the template", "Get the presets", "Join the community". One wording per page. Leave the price out of the label; the buy element already shows the live price next to it.
- Never "Submit", "Click here", "Get started now!" or "Buy now 🔥".
- No exclamation marks near money. No jokes on checkout, refund or price lines.
- A launch discount sentence names the end: "20% off until Friday 18:00 Riyadh time with LAUNCH20." Only if the discount's `endsAt` matches.

## 4. FAQ set

Three to six real questions, picked from what buyers ask the creator and from `objections.md`. Each answer starts with yes, no or the fact, then one sentence of detail.

Pick from:
- **Format and app.** "Which apps does it work in? Lightroom Classic and Lightroom mobile, version 7 or later."
- **Level.** "Do I need experience? No. The guide starts with importing the first preset."
- **Access.** How, using the delivery line in section 2, and for how long only as the creator states it.
- **Licence** (downloads). "Can I use it for client work? Yes, for your own clients. You can't resell the files."
- **Refunds.** Read the real policy with `get-store-policy` (`type:"refund"` and the `locale`). Quote its terms; never invent a guarantee.
- **Device.** "Does it work on a phone? Yes, the PDF reads on any phone; the template needs the Notion app."

## 5. Proof, page order and objections

What counts as proof, the full page order and the per-type notes (download, link, community, course) are in `sales-page.md`. The doubts to answer in the FAQ are in `objections.md`.

## 6. Worked example: a download description

Input from the creator: a Notion template for freelancers, 6 pages (clients, projects, invoices, expenses, tax set-aside, weekly review), USD 29, personal and client use, no reselling. Store refund policy: refunds within 14 days.

Output `description_html`:

```html
<p>You send an invoice, forget about it, and find out three weeks later that it was never paid. Then tax season arrives and you guess.</p>
<h3>Who it's for</h3>
<p>Freelancers with 3 to 20 clients who already use Notion. If you have an accountant who runs your books, you probably don't need it.</p>
<h3>What you can do with it</h3>
<ul>
<li>See every unpaid invoice and how late it is on one page.</li>
<li>Log an expense from your phone in under a minute.</li>
<li>Know how much to set aside for tax from each payment.</li>
<li>Close each week with a 10-minute review of money in and out.</li>
</ul>
<h3>What's inside</h3>
<p>A Notion workspace with 6 linked pages: clients, projects, invoices, expenses, tax set-aside and a weekly review. You duplicate it into your own Notion in one click.</p>
<h3>After you pay</h3>
<p>You get the duplicate link straight away. It's yours to use for your own work and your clients' projects. Reselling the template isn't allowed.</p>
<h3>Refunds</h3>
<p>Refunds within 14 days, as the store's refund policy says.</p>
```

SEO title (60 or fewer for `create-product-draft`): "Freelance finance Notion template: invoices, expenses, tax"
SEO description (160 or fewer): "A Notion workspace for freelancers to track clients, unpaid invoices, expenses and tax set-aside, with a 10-minute weekly review."

Price: `price_cents: 2900`. Button: "Buy the template".

## 7. Final check

Before showing the copy to the person, check:
- Every number came from the creator or the product.
- Nothing implies a subscription, payment plan, bundle, lifetime updates or a guarantee the store doesn't offer.
- No banned words or stock shapes (write-like-a-person's tell-check).
- Sentence case in title, headings and buttons.
- No price typed into the description or button labels; the buy element shows it. The button text is the same everywhere.
- Arabic copy, if any, was written as Arabic, with one form of address and Western digits.
