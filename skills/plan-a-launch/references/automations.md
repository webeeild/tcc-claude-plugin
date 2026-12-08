# Automations for a launch

Claude reads these automations and writes their values. The person creates or changes them in the dashboard. Suggest at most two.

## AutoDM on the launch post

### When you plan (before the post exists)

1. `list-social-accounts`: is Instagram connected, and how many contacts are left this month? If few are left, say so; the DMs stop when they run out.
2. `list-automations`, then `get-automation` on each active one. Note its scope (`any_post` or `specific_post`), its `postId` and its trigger (`any_comment` or `keywords`).
3. `get-automation-form-options` for the limits (message length, number of buttons, button label length).
4. Write the values now and put them in the plan under launch day:

```
Post: the launch post (id after it goes live)
Trigger: keyword
Keyword: رابط   (or LINK, PAINT...)
DM: Here's the course: 18 lessons, USD 39 until Sunday night.
Button: See the course -> product link
```

The keyword: one common word people type without thinking. For Arabic, «رابط» works. The caption must use the exact same spelling, with no extra letters or diacritics.

Don't create an `any_post` automation to get around the missing post. It answers comments on every post, and other automations may already claim those.

### On launch day (after the post is up)

1. `list-recent-posts` with `refresh:true`. Find the new post and its id.
2. `check-automation-overlap` with `social_account_id` (from `list-social-accounts`), `scope:"specific_post"`, the `trigger` and that `post_id`.
3. Check it yourself too. The overlap check can miss a clash: it has returned no block for a new `specific_post` keyword automation on a post where another automation already answered `any_comment`. So compare: if any active automation from step 2 of planning has `any_post` scope, or `specific_post` with the same `postId`, and an `any_comment` trigger or the same keyword, it will answer first. Tell the person to pause or narrow it in the dashboard.
4. The person creates the automation at `/dashboard/<team>/autodm/automations/new` with the values above.
5. A day later, `get-automation-results` to see it's sending.

## Checkout reminder emails

`get-store-automation` with `template:"abandoned_checkout_recovery"` returns its settings. The ones that matter for a launch:

| Field | What to suggest |
|---|---|
| `enabled` | On for launch week. Off is the most common gap |
| `first_delay_minutes` | Leave it (about 60) |
| `second_enabled`, `second_delay_hours` (6 to 72) | Turn on, about 24 hours, for launch week. People who stall on day one often buy on day two |
| `discount_code` | Leave empty by default. A code here goes to everyone who leaves a checkout, so it teaches people to leave. Add the launch code only if the person wants that, and remove it when the offer ends |

The person changes these at `/dashboard/<team>/marketing/automations/abandoned_checkout_recovery`.

`get-store-automation-stats` with the same template shows how many came back. `list-abandoned-checkouts` with `status:"not_recovered"` lists the ones still waiting.

## Win-back for a relaunch

`list-store-automations` lists the store's email automations. `win_back` is promotional: it only reaches past buyers who agreed to receive offers. For a relaunch it's the honest way to tell earlier buyers what's new. Suggest it with the relaunch dates; the person turns it on in the dashboard and turns it off after.

## Custom flows

The same list shows custom flows when the plan allows them (`can_create`, `required_plan`, usually Growth). `get-automation-catalog` shows the building blocks. For a single launch, the ready-made automations above are enough. Mention custom flows only if the person asks for something they don't cover, and say which plan it needs.
