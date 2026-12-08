# Pricing a course

## How money works on a TCC store

- Every amount in the tools is in cents: 4900 is USD 49.00, 12900 is USD 129.00. When you talk to the creator, give both: "4900 cents (USD 49.00)".
- A course is a one-time payment. There are no subscriptions, payment plans or bundles, so never suggest or write them.
- `price` is what the buyer pays. `salesPrice` is the compare-at "was" price, shown crossed out and never charged. It must be higher than `price`. Use it only when the course really sold at that higher price before.
- On a new draft, the price goes in `create-product-draft` as `price_cents`. On an existing course, it goes in `update-product` as `price`, and only after the creator says yes to the exact number.

## Suggesting a price

When the creator has no number in mind, suggest one and say why in two or three sentences. Work it out like this:

1. **Price the result, not the hours.** Ask what the problem costs the buyer if they don't solve it: a lost client, months of trial and error, a fee they'd pay someone else.
2. **Look at the market.** If the creator can name about five similar courses, ignore the cheapest and don't go below the middle.
3. **Fit the size.**
   - Mini course (under 90 minutes, one skill): usually 1900 to 4900 cents (USD 19 to 49).
   - Standard first course: usually 4900 to 19900 cents (USD 49 to 199).
   - Deep or professional course tied to income: often higher. Say so, and let the creator decide.
4. **Round to a clean number** the creator is comfortable saying out loud.

Say plainly that this is a starting point and that most creators raise the price once they have reviews.

Example: "I'd start at 7900 cents (USD 79.00). The course has 18 lessons and leads to a finished portfolio piece, and similar courses you mentioned sit between USD 60 and 150. You can raise it once the first reviews come in."

## Changing the price of an existing course

1. Read the current price with `get-product`.
2. Tell the creator the exact change: "Change the price from 4900 cents (USD 49.00) to 7900 cents (USD 79.00). People who already bought keep their access and pay nothing more. Go ahead?"
3. Wait for a yes. Then call `update-product` with `product` and `price`. Pass `salesPrice` only if they asked for a compare-at price.
4. Confirm what changed in one line.

## Launch discounts

Discount codes are created in the dashboard, not through Claude. `generate-discount-code` can suggest a code. A launch discount should have a real end date. Any discount of 50% or more needs the creator's yes before Claude touches it. The full launch plan, offer and deadline belong to the `plan-a-launch` skill.

## Free courses

A free course (`free: true`) works as a lead-in to a paid one. Keep it short and complete on its own, and end its last lesson with one line pointing to the paid course.
