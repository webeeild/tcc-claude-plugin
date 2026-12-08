---
name: plan-a-launch
description: Plans a launch or relaunch of one product on a store on The Creators Company. Builds a dated plan for the days before, launch day and the week after, picks an honest offer with a real deadline, writes the Instagram, story, WhatsApp, email and community announcements, sets up the discount and share link, suggests AutoDM and checkout reminders, then reads the results. Use when the user says "launch my course", "relaunch this", "plan a launch", "launch week", "launch week offer", "announce my product" or "how did my launch go".
---

# Plan a launch

A launch is a short, dated push for one product: people hear about it before, get a clear reason to buy during, and get followed up after. This skill plans it, writes the words, sets up what the tools can, and reads the results.

All tools named here belong to The Creators Company connector. If they are not available, tell the person to connect it on the plugin's page (Connectors), then try again.

Hand off instead of repeating other skills:

- **write-like-a-person**: every caption, message, email and post. Run its self-check before showing any of them. For Arabic, read `skills/write-like-a-person/references/arabic.md` first.
- **sell-a-product** or **build-a-course**: when the product page, files or lessons aren't ready. Fix the page before sending people to it.
- **run-my-community**: when the product is a community.
- A single discount with no launch around it belongs to sell-a-product.

## Ground rules

- **Money is in cents.** 3900 is USD 39.00. Say both. This includes `order-stats`, whose "Sales (cents)" column shows two decimals: 100 there is USD 1.00, not USD 100.
- **Ask before any price change** (old and new amount) and **before any discount of 50% or more** (exact number, products, dates).
- **The deadline is real.** The posts name the date the discount's `endsAt` says. No resetting countdowns, no "only 3 left" on a download, no "last chance" twice. A seat limit is fine only when it exists (live calls, coaching slots).
- **Invent nothing.** No testimonials, buyer counts, results or ratings the person didn't give you.
- **Payments are one-time.** No subscriptions, payment plans, bundles or upsells.
- **Design edits stay drafts** until the person publishes the theme. **Deletes** go through the confirmation form or the dashboard.
- **Done in the dashboard, not by Claude:** creating a discount, creating an AutoDM automation, switching store email automations on or off or changing their settings. Claude gives the exact values and the page link (see "Dashboard links").
- **There is no email broadcast tool on TCC.** Write the email for the person to send from their own email tool, and say so.

## Step 1: The store and the product

`list-stores` if there's more than one. `list-products` (search by title), then `get-product`. The page is ready when all of these hold:

- `description` says what the product is and what's inside. Placeholder text («وصف الكورس هنا», "Course description here") or one line doesn't count.
- At least one image.
- A course has `lessonsCount` above 0. A download has at least one entry in `files`. A course with empty `files` is fine.
- `price` is set.
- `salesPrice` is checked. It is the crossed-out "was" price shown next to the real one. If it's set, ask whether the product ever sold at that price. If not, suggest removing it before any launch discount (a price change, so ask first). With both a compare-at price and a launch discount, the buyer sees three prices and the posts won't match the page. The posts always name the price the buyer actually pays.

If any of these fail, stop and hand off to sell-a-product or build-a-course. The announcements need the product's topic and what's inside; if the page doesn't say, ask the person for them rather than writing copy full of [placeholders].

For a relaunch, read past sales: `list-best-selling-products` with `range:"90d"`, and `order-stats` with `measures:["paid_orders","sales"]`, `grain:"week"`, `since:"-12w"`.

## Step 2: Ask what only the person knows

One short message:

1. Launch date and time zone. Suggest the offset in the store's own timestamps (`createdAt` in `get-product`, for example `+03:00`) and let them correct it. Read the currency from `list-discounts` or `get-order-metrics`; don't assume USD.
2. Where their audience is: Instagram, WhatsApp, an email list (how big), a community.
3. Whether they want a launch discount. A discount nobody hears about changes nothing.
4. Any real proof: buyer messages, results, beta students.
5. How much time they have each day of launch week.

## Step 3: The offer

Read `references/offer-and-discount.md`. Recommend one offer, not a menu. Check `list-discounts` with `status:"active"` so two offers don't stack by accident.

## Step 4: The dated plan

Use real dates. A default for a small audience:

| When | What |
|---|---|
| 7 to 5 days before | A post about the problem, a story question, a WhatsApp heads-up to close contacts |
| 2 days before | A lesson preview or behind-the-scenes post |
| Launch day | Main post, 3 to 5 story frames, WhatsApp message, email, community post. Right after the main post goes up: set up the AutoDM on it (Step 7) |
| Days 2 to 3 | Answer questions in public; share a real reaction if one comes in |
| Last day of the offer | One reminder post and one email saying when it ends |
| 7 days after | Read the results |

Cut it to the time the person has. A relaunch needs fewer teasers.

## Step 5: The announcements

Write each piece with write-like-a-person, following `references/announcement-recipes.md` (it has English and Arabic examples). Show them together, with their dates. Each names the product, what's inside, the price, the deadline and the link. For an Arabic audience, write the Arabic as its own text, not a translation.

## Step 6: Discount and link

1. The code. With method `automatic` there is no code, and the posts just say the price. For a `code` discount, suggest a short readable one the person can type from a story (LAUNCH25) and check it's free with `list-discounts` `search:"LAUNCH25"`. Use `generate-discount-code` only for a private code nobody types from a post: it returns random letters and saves nothing.
2. Give the exact values for the dashboard (see the reference) and the link to its new-discount page. There is no create-discount tool, even though some tool texts mention one.
3. Once it exists: `list-discounts`, `get-discount` to check, `update-discount` to fix a field.
4. `share-store-link` once with `productId`. If its answer has no URL (it currently can return only "Done."), use the `url` field from `get-product`. Use that link in the copy.

## Step 7: Automations that fit

Read first, then suggest at most two. Details and values are in `references/automations.md`.

- **Instagram comment-to-DM (AutoDM).** Someone comments a keyword on the launch post and gets a DM with the product link. The launch post usually doesn't exist when you plan, so give the DM text, keyword and button now, and put the setup on launch day: after the post goes up, `list-recent-posts` with `refresh:true` for its id, then the overlap checks, then the person creates it in the dashboard.
- **Checkout reminder emails.** `get-store-automation` with `template:"abandoned_checkout_recovery"`. If it's off, the person switches it on. If it's already on, suggest the second reminder (about 24 hours) for launch week.
- **Relaunch to past buyers.** `list-store-automations` shows `win_back`, which only reaches buyers who agreed to offers. It's the honest way to tell them.

For a high-value unpaid checkout during launch: `list-abandoned-checkouts` with `status:"not_recovered"`, then, after a yes, `get-checkout-recovery-link` with its `uuid` (and `discount_code` set to the launch code while it is active). The person sends the link; Claude doesn't contact buyers.

For a community launch post, `create-community-post` after the person approves the text.

## Step 8: After

Follow `references/after-launch.md`: read the numbers a week later, report briefly, suggest one or two next steps.

## Dashboard links

`get-product` returns the product's dashboard URL, `https://thecreators.company/dashboard/<team>/products/<id>`. Swap the end to send the person to the right page:

- New discount: `/dashboard/<team>/discounts/new`
- New AutoDM: `/dashboard/<team>/autodm/automations/new`
- Checkout reminders: `/dashboard/<team>/marketing/automations/abandoned_checkout_recovery`

## Common mistakes

- Launching to an unfinished page, or with a crossed-out price nobody ever paid.
- A discount with no `endsAt`, still running a month later.
- "Limited time" with no date.
- Promising Claude will send the email, create the discount or switch on an automation.
- Trusting `check-automation-overlap` alone. Compare post ids yourself (see the automations reference).
