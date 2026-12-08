# The Creators Company plugin for Claude

The Creators Company is where creators sell courses, digital downloads, paid communities and coaching from their own store. This plugin lets Claude work in your store with you. It pairs The Creators Company connector, which gives Claude the tools, with a set of skills that teach Claude how to use them well: how to plan a course people finish, write a product page that sounds like you, and design a storefront that doesn't look like every other AI-made site.

You stay in charge. Claude works with your account and your role, the same as you do in the dashboard. Design changes wait in a draft until you publish them. Claude asks before it changes a price, and it can't move money.

## What's inside

Nine skills. Claude picks the right one from what you ask, so you don't need to name them.

| Skill | What it helps with |
|---|---|
| `write-like-a-person` | Product descriptions, sales pages, emails, posts and replies that read like you wrote them. It strips out the stock phrases and filler that make text sound machine-made. |
| `design-a-storefront` | Your store's look: home page, product pages, colours, fonts, header and footer, and how it all reads on a phone. Built from ready-made sections and checked before Claude reports back. |
| `launch-my-store` | Getting a new store from empty to its first sale: setup steps, first product, branding, policies and a link to share. |
| `build-a-course` | Turning what you know into a course built around what your students can do at the end: an outline with lesson descriptions, sections and lessons in your store, filming scripts and a final student project. |
| `sell-a-product` | Creating an ebook, template pack, download, paid link or coaching offer, with a page that answers what buyers ask before paying, a fair price and images. |
| `get-found` | Getting your store found in Google and quoted in AI answers like ChatGPT: SEO titles and descriptions that fit, clear page addresses, FAQs, and blog articles that point to your products. |
| `plan-a-launch` | Launching or relaunching one product: a dated plan for before, during and after, an honest offer with a real deadline, the announcements for Instagram, WhatsApp, email and your community, and a look at how it went. |
| `weekly-store-check-in` | A short read on how the week went: sales, orders, best sellers, abandoned checkouts and reviews waiting for a reply, plus one thing worth doing next. |
| `run-my-community` | Setting up a paid or free community, writing posts, keeping categories tidy, and moderating comments and members. |

## How to use it

Ask in plain words. Some examples:

- "Plan a 5-week course on bread baking for beginners and add it to my store as a draft."
- "Rewrite my ebook's description. It sounds too salesy."
- "Make my home page feel calmer and fix how it looks on phones."
- "How did my store do this week?"
- "Set up a paid community for my students."
- "Nobody finds my store on Google. What should I fix first?"
- "Plan a launch for my new course next month."

If you have more than one store, Claude asks which one you mean, or you can name it.

## Install

You need an account on The Creators Company.

### In claude.ai and the Claude desktop app

1. Add the plugin from the Claude Directory. To test a copy of this repo, zip the folder, then go to Customize, Plugins, Add, Upload plugin.
2. Open the plugin's page and find The Creators Company under Connectors. Select Connect and sign in with your account on The Creators Company. On Team and Enterprise plans, an Owner adds the connector for the organization first.
3. Start a new chat and ask about your store.

If Claude says the tools aren't available, the connector isn't connected yet. Go back to the plugin's page and connect it.

### In Claude Code

Install it from this repository:

```
/plugin install the-creators-company --marketplace webeeild/tcc-claude-plugin
```

Or load a local copy for one session:

```
claude --plugin-dir ./tcc-claude-plugin
```

The first time Claude calls a tool, it opens a browser window so you can sign in. Run `/mcp` to see the connection. Skills appear as `/the-creators-company:<skill-name>`.

The full setup guide, with screenshots, is at https://thecreators.company/help/getting-started/connect-chatgpt-or-claude/

## What it connects to and what data it sends

The plugin adds one remote connector, The Creators Company MCP server at `https://mcp.thecreators.company/mcp`. Nothing else.

- **Sign-in.** You sign in with OAuth on The Creators Company's own page. The plugin never sees or stores your password, and the repo holds no keys or tokens.
- **What gets sent.** Only what you ask Claude to do. When you ask for something in your store, Claude calls a tool on that server, and the request carries what the tool needs, such as a product title or the text of a lesson. The answer comes back from your store. If you give Claude a public link to an image or file to add to your store, The Creators Company's server downloads it from that link.
- **Permissions.** The connector can do what your role in that store allows in the dashboard, and no more. A staff member with read-only access stays read-only. Deleting things and connecting a domain need your confirmation in a form; in apps that can't show one, you do them in the dashboard.
- **What stays in the dashboard.** Publishing a theme, creating discounts, turning automations on or off, refunds, payouts and plan changes. Claude can prepare the work and tell you where to finish it, but it can't move money.
- **Nothing sent elsewhere.** The skills are plain Markdown instructions. They run no scripts, fetch nothing from other sites, and send no data to anyone other than The Creators Company. The plugin itself stores nothing.

What The Creators Company does with your data is covered by its privacy policy: https://thecreators.company/legal/privacy/

## Support

Questions, bugs or ideas: open an issue in this repo, or use the help centre at https://thecreators.company/help/

## Credits

Some of the marketing ideas in these skills were adapted from [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) (MIT).

## License

MIT. See [LICENSE](LICENSE).
