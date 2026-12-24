# Microsoft Ads by Ryze AI

See where your Microsoft Ads (Bing Ads) money goes and what to fix first. Your AI assistant checks your conversion tracking first, then shows which campaigns and searches waste money, where the month will end against your budget, which bid strategies cannot work as set, and what changed when campaigns were imported from Google Ads. It works from your live account or from files you upload. Each answer is a short verdict, one or two tables and up to three next steps.

Ryze AI is independent of Microsoft and Google. They do not make, sponsor or endorse this plugin.

## What you can ask

- "Audit my Microsoft Ads account for the last 30 days. My target is 40 per lead."
- "Which Bing searches waste money? Prepare negative keywords."
- "Are we on budget this month? The limit is 5,000."
- "Is Target CPA the right strategy for my Bing campaigns?"
- "I imported my campaigns from Google Ads. Is it safe to turn them on?"

## Skills

| Skill | What to ask | What you get |
|---|---|---|
| `microsoft-ads-audit` | "Audit my Microsoft Ads" | Problems ranked by the money they touch, and what to fix first |
| `microsoft-ads-search-terms` | "Clean up my Bing search terms" | Searches to block, searches to add, and negatives that block good searches |
| `microsoft-ads-budget-pacing` | "Will we overspend this month?" | Month-end forecast, stopped campaigns, and budget moves |
| `microsoft-ads-bidding-check` | "Check my Bing bidding" | A verdict per campaign, and keyword bids to change |
| `microsoft-ads-google-import-check` | "Check my Google Ads import" | Differences from Google Ads, and a verdict: hold, keep paused or switch on |

With your approval, the assistant can add keywords, add or remove negative keywords, turn campaigns, ad groups, ads and keywords on or off, and change daily budgets and keyword bids. It cannot change bid strategies, targeting or conversion goals, so you get the steps for those.

## What you need

- **For live data:** a Ryze AI account with an active plan or trial, and your Microsoft Ads account connected to it. For the import check, connect Google Ads too.
- **For files:** a campaign, search term or keyword report from Microsoft Ads as CSV or Excel, or screenshots. Each skill tells you which columns it needs.

## How it connects

The plugin includes one remote server, `https://tools.get-ryze.ai/mcp`, run by Ryze AI. When you first use live data, your AI assistant asks you to sign in to Ryze AI and choose a workspace. You never paste a password or API key into the chat. The assistant then sends requests to the server, and the server reads from the accounts you connected in Ryze AI.

## What the server can do

All Ryze AI plugins share one server, so it has more tools than this plugin needs. Your assistant can see them once you sign in. They work only on platforms you connected.

- **Read:** campaigns, spend and results from Google Ads, Meta Ads, Microsoft Ads, TikTok Ads and LinkedIn Ads; ads in the public Meta Ad Library; Google Analytics 4 and Search Console reports; Google Drive files and sheets; Shopify products, content and order totals; WordPress posts and pages.
- **Change ads:** turn campaigns, ad groups or ad sets, ads and keywords on or off, change budgets and keyword bids, add keywords, create and edit Google search ads, upload images to Google Ads, and apply or dismiss Google Ads recommendations.
- **Spend money:** turning on a campaign or raising a budget spends money on your ad account. The server can also launch, change, pause and resume campaigns that Ryze AI manages for you, which spend your ad budget and carry a Ryze AI fee.
- **Publish and edit content:** publish WordPress drafts and edit live WordPress posts and pages, edit Shopify product descriptions and article texts, edit the search title and description of Shopify products, collections, pages and articles, and submit a sitemap to Search Console.
- **Edit Google Drive files:** create Google Sheets and Docs, and add or replace content in them.
- **Delete:** delete or archive campaigns, ad groups or ad sets, and ads on Meta, TikTok and LinkedIn, remove Google Ads and Microsoft Ads keywords, remove images and texts from Google Ads asset groups, move WordPress posts and pages to the trash, and delete sitemaps and scheduled reports. Some of these cannot be undone.
- **Send and schedule:** create scheduled tasks that Ryze AI runs on its own and emails the result, and send feedback to the Ryze AI team.
- **Change access:** create a one-time link that connects another platform to your workspace.

It has no tools that control a web browser.

## Stay in control

The skills tell the assistant to read first, show you every change with its old and new value, and wait for your yes. That is an instruction, not a technical lock. You can also:

- open the connector settings in your AI app and, where the app allows it, block the tools you do not want or require a confirmation before they run;
- connect only the platforms you need;
- work from files and not sign in at all.

## Privacy and support

The plugin itself has no scripts, no hooks and no tracking, and it stores nothing. With live data, Ryze AI handles your data under its [privacy policy](https://www.get-ryze.ai/privacy) and [terms](https://www.get-ryze.ai/terms-of-use). For help, go to https://help.get-ryze.ai/.

## License

MIT. See the LICENSE file.
