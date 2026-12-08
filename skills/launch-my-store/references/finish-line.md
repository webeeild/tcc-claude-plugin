# What's still on the creator

Use in step 10 of `launch-my-store`. Include only the items that apply to this store, in this order. Each item is one or two plain sentences with where to do it.

## 1. Publish the theme

Applies when you created or edited a theme. Every design change is a draft. Say:

"Your new design is ready in the draft. Open the theme editor (link above), check it on your phone, and publish it when you're happy. Until then, visitors see the old look."

Never say the store "is live" before this.

## 2. Publish the product

Applies when the creator didn't say yes to publishing during the session. The product stays a draft until it's published, by them in the dashboard or by Claude when they say yes.

## 3. Identity check (KYC) and payouts

Check with `get-setup-guide` (step `complete_your_kyc_verification`) and `get-payout-balance` (KYC status, minimum payout, next automatic payout date). Say what the tools return. Typical wording:

"Before you can be paid out, you need to finish the identity check in the dashboard. It's only done there. Payouts go out automatically on the date shown in your payouts page once you're above the minimum."

Claude can't start the check, request a payout or change payout details.

## 4. How buyers pay

Payment setup is done in the dashboard. Tell the creator to check it before sharing the store link, so the first buyer can check out. Don't describe fees or providers from memory. If they ask about fees or plans, read `get-plan` and answer from what it returns. Claude can't change the plan.

## 5. Custom domain DNS

Applies when a domain was added and is still pending. Repeat that the records from `get-domain-instructions` go in at their domain provider, that checks can take hours, and that they can ask you to run `recheck-domain` later.

## 6. Anything the tools couldn't do

List what was refused or isn't available here, each with where to do it in the dashboard. Common ones:

- Creating a discount (Claude can suggest a code with `generate-discount-code`; the creator creates the discount).
- Uploading a video file to a lesson (YouTube or Vimeo links work from here).
- Turning on email automations or Instagram auto-replies.
- Deleting something when the confirmation form wasn't available.
- Setting the default domain or connecting a subdomain.

## Then

Give one next action, the most useful one for this store. Usually: "Publish the theme, then share the product link in your Instagram bio." Offer `weekly-store-check-in` for after the first sales come in.
