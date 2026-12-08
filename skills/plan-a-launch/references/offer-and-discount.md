# Offer and discount

The offer is what a buyer gets, what they pay, and why buying this week makes sense. Keep it simple enough to say in one sentence.

> "The watercolour course is USD 49.00. Until Sunday 14 December at 23:59 Riyadh time it's USD 39.00."

Use the store's time zone and currency, not the ones in these examples. Ask the person; suggest the offset in the store's own timestamps (`createdAt` from `get-product`).

## Pick one offer

Recommend one of these, with one sentence of reasoning. Don't hand the person a menu.

| Situation | Offer |
|---|---|
| First launch, some audience waiting | Full price with a launch discount that ends on a date |
| First launch, no proof yet | A lower first-buyer discount, framed honestly: "early price while I collect feedback" |
| Relaunch of a product that already sells | Full price plus a bonus that ends on a date (a live Q&A, a workbook), or no discount at all |
| Product with real limited capacity (coaching, live calls) | Full price, the real number of places, and stop selling when they're gone |
| Audience smaller than about 50 people | Skip the discount. Talk to people one by one instead |

Why bother with a deadline at all: people who like a product still put off buying it. A real date gives them a reason to decide now. It only works if the date holds, and it only works once per launch.

## The discount itself

- **Size.** 15% to 30% is plenty for a launch. Above that, the full price starts to look made up. 50% or more needs the person's explicit yes on the exact number.
- **Length.** 3 to 7 days. Longer and nobody feels the end; shorter and people who check Instagram twice a week miss it.
- **End time.** A date, a time and a time zone, all three. "Ends Sunday" is not enough when buyers live in different places.
- **Code or automatic.** A `code` discount lets you see which channel sold (one code per channel if the person wants that detail). An `automatic` discount applies in the cart with no code, which loses fewer buyers. For most small launches, automatic is the better default; use a code when the person wants to track a channel or reward a list.
- **The code itself.** Short and readable, so people can type it from a story: LAUNCH25, PAINT20. Check it's free with `list-discounts` `search` set to the code. `generate-discount-code` gives random letters (DNOSTHOC) that nobody remembers from a caption; use it only for a private code sent to one list. With `automatic` there is no code and the posts don't mention one.
- **Compare-at price first.** If `get-product` shows a `salesPrice` (the crossed-out "was" price), sort it out before the discount. A crossed-out price plus a launch discount puts three prices in front of the buyer. Remove it if the product never sold at it (a price change: ask first).
- **Scope.** `amount_off_products` with `appliesToAllProducts:false` and the launch product's id in `includedProductIds`. Don't discount the whole store by accident.
- **Caps.** `maxUsesPerCustomer: 1` is sensible. Use `maxUses` only for a real limit you'll state publicly ("first 20 buyers"), and then the posts must say it and stop saying it once it's used up.

## Values to give the person for the dashboard

Discounts are created in the dashboard, not over the connector: there is no create-discount tool, even where other tools' texts mention one. Send the person to `/dashboard/<team>/discounts/new` (take `<team>` from the dashboard URL in `get-product`) with a block like this:

```
Title: Launch week, Watercolour basics
Method: code  (code: LAUNCH25, or one from generate-discount-code)
Type: amount off products
Value: 20%
Applies to: Watercolour basics only
Starts: 2026-12-08 09:00 (the store's time zone, here +03:00)
Ends: 2026-12-14 23:59 (same time zone)
Uses per customer: 1
```

Then, once it exists:

1. `list-discounts` with `search` set to the code or title, to get its id.
2. `get-discount` to check the products and dates match what the posts will say.
3. `update-discount` for any fix. `startsAt` and `endsAt` are ISO 8601 with offset, for example `2026-12-14T23:59:00+03:00`. A product list replaces the saved list, so pass every product id.
4. If the person wants to end it by hand, `set-discounts-active` with `discounts:[<id>]` and `active:false`, after a yes.

## Things that look like offers but aren't honest

| Don't | Do instead |
|---|---|
| A crossed-out "was" price (`salesPrice`) the product never sold at | A discount with a date |
| "Only 3 spots left" on a download | Say when the price goes back up |
| A countdown that restarts for each visitor | One fixed end date everywhere |
| Extending the deadline "by popular demand" | Let it end. Next time, launch longer |
| "Worth USD 500" next to a list of bonuses | Say what each bonus is, without a made-up value |
| "Students got results in a week" with no student | Leave proof out until someone gives you some |

If a launch only works with a fake push, the product page or the audience is the problem. Go back to sell-a-product or grow the audience first.

## Relaunch notes

- Don't drop the price below what earlier buyers paid without a reason they'd accept. A bonus or a new version is usually fairer than a deeper discount.
- Tell past buyers what's new before the public hears. Their reaction is the best proof you'll get, and you can only quote it with their permission.
