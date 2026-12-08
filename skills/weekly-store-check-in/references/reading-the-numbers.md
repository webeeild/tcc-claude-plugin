# Reading the numbers

How to turn tool results into sentences a creator can act on.

## Contents

1. Money and periods
2. Sales, orders and average order
3. Best sellers
4. Abandoned checkouts
5. Reviews
6. Discounts
7. Store automations
8. Communities
9. When the numbers are too small

## 1. Money and periods

- Every amount from the tools is in cents. Divide by 100 and show the currency: 4900 becomes USD 49.00.
- `get-home-stats` and `list-best-selling-products` count paid orders by paid date. `get-order-metrics` and `order-stats` count orders by the day they were placed (refunds by refund date). Don't mix the two kinds in one sentence, or the totals will not match. Lead with `get-home-stats`.
- Ranges use the platform's time zone. A `week` range starts on the first day of the week in the person's language (Monday in English, Saturday in Arabic), so it can be shorter than 7 days. Prefer `7d` for week-on-week comparisons.
- `get-home-stats` returns the previous period of the same length. Use it for every comparison rather than calling again.

## 2. Sales, orders and average order

- Lead with sales and order count, then the comparison.
- Average order value moves when one product dominates or a discount runs. If it dropped, check `list-discounts` before calling it a problem.
- New customers matter more than repeat orders for a young store. Say how many orders came from first-time buyers.
- Refunds from `get-order-metrics`: mention them only when there were any. Claude cannot issue or reverse refunds.
- A spike is usually one cause: a post, a launch, a discount. Ask the person what they did that day rather than guessing. `get-order` on one order shows its source and UTM when that helps.

## 3. Best sellers

- Name the top one or two with units and revenue. Revenue is before order discounts.
- A product that sold last week and nothing this week is worth one line.
- A null product is an item of a deleted product. Say "a product that was deleted" and move on.

## 4. Abandoned checkouts

- A checkout counts as abandoned after an hour with no activity.
- Report the count and the value waiting to be recovered. Leave names, emails and phones out of the report.
- If `abandoned_checkout_recovery` is on, the timeline from `get-abandoned-checkout` shows whether a reminder went out. Don't suggest a manual link for a checkout the automation is still working on.
- A recovery link (`get-checkout-recovery-link`) is worth it for a large order, a returning buyer, or a buyer who asked a question. It is a write and only works on unpaid checkouts.
- Buyer details are kept 90 days. Older checkouts can't be followed up.
- Many checkouts left on one product can point to a pricing or page problem. One week is not enough to say so; mention it as something to watch.

## 5. Reviews

- Report the count waiting for a reply, the average rating and the review count.
- Answer in this order: 1–2 stars, questions, then the rest. A short thank-you reply on a 5-star review is optional.
- A review about access, video playback or a missing file is a support issue. The reply should say what the buyer can do now, and the person may need to fix something.
- Hide a review only for spam, abuse or a review about the wrong product. Hidden reviews leave the average.

## 6. Discounts

- Types: `amount_off_products`, `amount_off_order`, `buy_x_get_y`. Percent values run 0.01–100; amounts are in cents.
- Flag: an active code with no end date that was meant for a launch; a code with many uses and falling average order; a scheduled discount that starts this week.
- Don't flag a discount just because it exists. Many stores keep a standing code for their newsletter.
- Any raise to 50% or more needs a yes first. A new discount is created in the dashboard.

## 7. Store automations

The ready-made ones are `abandoned_checkout_recovery`, `review_request` and `win_back`. `list-store-automations` shows whether each is on, its version, and 30-day results: buyers emailed, sales that came back and their value.

- Off and relevant: recommend switching it on, in the dashboard. Tie it to this week's numbers ("4 checkouts were left; reminders would have reached all 4").
- On: report what came back ("2 sales, USD 98.00, from reminder emails in 30 days"). Credited sales are not all caused by the email; say "came back after the email", not "the email earned".
- Custom flows and AutoDM automations are read-only over the connector. Report them only if the person uses them.

## 8. Communities

- `list-communities` shows pending join requests and open reports per community. Mention only communities with something waiting.
- Open reports deserve action within days. Hand the details to `run-my-community`.
- Don't report member counts every week unless they changed in a way the person cares about.

## 9. When the numbers are too small

- Under 10 in either period: use plain differences ("3 orders, 1 more than last week"), not percentages.
- Zero in the previous period: never write a percentage. Say "first sales in two weeks" or similar.
- One order can swing average order value a lot. Mention it only when it explains something.
- No data at all for an area: one line ("No reviews yet") or skip the area.
