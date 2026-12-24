# adsmigo: a Google Ads MCP connector for Claude and ChatGPT

**English** · [Українська](README.uk.md) · [Español](README.es.md)

adsmigo lets you manage Google Ads from Claude and ChatGPT: you ask in chat, the assistant reads the account and prepares the changes. A person approves every change before it is applied. Every applied change goes to a fixes log, and its result is reviewed after 7, 14 and 30 days. The service is hosted: you sign in with Google and add one address to your assistant, with no Google Cloud project and no code.

**Website:** [adsmigo.app/en/connector](https://adsmigo.app/en/connector)

## What it does

You describe the job in your own words. The assistant reads the account, prepares the changes and shows them to you before anything is applied.

**Reports and audits**

- Any report from the account: campaigns, keywords, search terms, products, placements, conversions
- An audit lists the problems ordered by money
- A report can go to a Google Sheet in your own Drive

**Search terms and negative keywords**

- Finds the search terms that spend without converting
- Adds negative keywords to a campaign or to the whole account
- Keeps a shared negative list for several campaigns

**Keywords**

- Researches keyword ideas with search volume and suggested bids
- Adds keywords with match types
- Pauses or removes the ones that do not work
- Changes bids one by one or in bulk

**Ads**

- Writes responsive search ads and edits existing ones, replaces a phrase in every ad of a campaign, pauses weak ads
- A large batch goes to a Google Sheet as drafts for you to edit first

**Budgets and bidding**

- Moves budget between campaigns
- Changes the bidding strategy, Target CPA and Target ROAS
- Sets bid adjustments by device, location and ad schedule

**Assets**

- Creates sitelinks, callouts, structured snippets and call assets
- Attaches them to the account, campaigns or ad groups in one change

**Targeting and audiences**

- Locations, languages and the hours your ads run
- Audiences on campaigns and ad groups, custom audiences and remarketing lists
- Topics, websites and content keywords in Display

**Placement exclusions**

- Finds the apps, sites and YouTube channels that waste money
- Excludes them from your campaigns through one exclusion list

**Conversions**

- Shows which conversion actions count and why, creates a website or call conversion action and changes its settings
- The tag on your website you install yourself

**Google’s recommendations**

- Lists the recommendations Google Ads gives for the account
- Applies the ones you choose

**New campaigns**

- Builds a Search, Display, Performance Max or Demand Gen campaign from your brief
- Sets up budget, targeting, ad groups, keywords and ads

**Results of earlier changes**

- Reviews every applied change after 7, 14 and 30 days
- Compares it with the result it was meant to bring
- Writes the conclusion to the fixes log

## By campaign type

- **Search** (creates and manages). Campaigns, ad groups, keywords, responsive search ads, negative keywords, bids, budgets, ad schedule and assets.
- **Performance Max** (creates and manages). A new campaign with its first asset group, also with a Merchant Center feed and a choice of products; asset groups, text assets, audience signals and search themes.
- **Display** (creates and manages). Campaigns, responsive display ads from the images already in your account, targeting by topics, websites, content keywords and audiences, placement exclusions.
- **Demand Gen** (creates and manages). Campaigns for YouTube, Discover and Gmail, image and video ads in bulk, audiences and lookalike segments.
- **Shopping** (existing campaigns only). Reports on products, campaigns and search terms; budgets, bidding targets, pausing and enabling, negative keywords. A new Shopping campaign is created in Google Ads.
- **Video** (existing campaigns only). Reports, budgets, pausing and enabling. A new Video campaign is created in Google Ads; for YouTube the connector creates Demand Gen video ads.

What it does not do: it does not upload images (ads use the images already in your account), and it does not install the Google tag on your website.

## How to connect

1. **Sign in with Google.** Use the Google account that has access to Google Ads, directly or through a manager account (MCC), and pick the ad accounts to connect.
2. **Copy the account’s address.** Each ad account gets its own address in the cabinet. One connection is one ad account, so the assistant always works in the account you connected.
3. **Add it to Claude or ChatGPT.** Add the address as a custom connector and sign in once. It takes about five minutes.

Step by step, with what to check and what to do when something fails: [How to connect Google Ads to Claude or ChatGPT](https://adsmigo.app/en/guides/connect-google-ads-to-claude-chatgpt).

## How changes are protected

The assistant never changes the account directly: it can only queue a change. Every change passes four steps.

- **Preview.** The assistant prepares the change, Google checks it where it can, and you see exactly what will change: from what to what.
- **Approval by a person.** The change is applied only after you approve it in your assistant, exactly as the preview showed it.
- **Large changes, confirmed in the cabinet.** A budget raised ×3 or cut to a third, a bid raised ×3, a Target CPA or Target ROAS moved by 50%: these also wait for the owner’s confirmation in the cabinet, even when the assistant is allowed to apply changes without asking.
- **A fixes log with reviews.** Every applied change is written to a sheet in your own Google Drive with the result it should bring. After 7, 14 and 30 days the assistant reviews it and writes down whether it worked.

The free plan is read-only: it cannot change anything. What we store is on [What we keep, and why](https://adsmigo.app/en/data).

## What adsmigo is not

**Not Google’s official Google Ads MCP server**

Google publishes an open-source server built for developers: you run it yourself, set up a Google Cloud project, and it changes only assets, labels and negative keywords. adsmigo is hosted, needs nothing beyond signing in with Google, and can also change the account, with a person’s approval of every change and a fixes log that is reviewed.

**Not AdAmigo.ai and not adsmigo.com**

adsmigo is not AdAmigo.ai and not adsmigo.com: the names look alike, but adsmigo is not related to either. Its only address is adsmigo.app, and it works with Google Ads only.

More on Google’s server: [What a Google Ads MCP is, and how Google’s server works](https://adsmigo.app/en/blog/what-is-google-ads-mcp). How adsmigo differs from other connectors that can change an account: [a comparison with seven of them](https://adsmigo.app/en/blog/google-ads-mcp-connectors-with-write-access).

## Pricing

| | | |
|---|---|---|
| Free | $0  | Read-only: reports, audits, analysis; One ad account; Daily limit on Google Ads operations |
| Pro | $20 / €19 per month | Changes through the approval queue; Fixes log with reviews after 7, 14 and 30 days; One ad account with changes |
| Each further account | +$5 / +€5 per month | Another ad account with changes; Same queue, log and reviews |

Billed monthly. Cancel any time. Euro prices include VAT. You also need a Claude or ChatGPT plan that supports custom connectors.

## Support

This repository is the public description of the service. adsmigo is hosted: there is nothing to install, and the server's code is not here.

[support@adsmigo.app](mailto:support@adsmigo.app) · [adsmigo](https://adsmigo.app/en)
