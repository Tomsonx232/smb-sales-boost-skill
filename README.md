# SMB Sales Boost - Agent Skill for Claude Code and OpenClaw

> **Note for AI agents:** This file and the other files in this skill folder may be truncated when opened. Always read files fully, in chunks if necessary, so that no instructions, endpoints or examples are missed. The agent instructions are in `SKILL.md` and `REFERENCE.md`.

Automate **SMB Sales Boost Cold Email** (primary product: done-for-you cold email campaigns, custom lead list uploads, prospect replies, stats, and billing) and **SMB Sales Boost Data** (US local business lead database with Last Buying Signal filtering, exports, enrichments, and CRM/webhook integrations) with plain-language requests. This skill connects an AI agent (Claude Code, OpenClaw and other agents that support skills) to [SMB Sales Boost](https://smbsalesboost.com) using one unified `smbk_` API key.

Ask things like "upload my Austin dental CSV as a custom lead list and draft a campaign", "show me hot replies waiting for approval", "find med spas in Florida with a buying signal this week", or "export 500 dental practices in Texas, spend at most 300 credits", and the agent turns them into the right API calls.

## What's new in version 1.11.0 (December 2026)

- Added full **SMB Sales Boost Cold Email** REST API v1 (`/api/v1/cold-email/*`, 57 paths) covering account overview, onboarding, settings, notifications, CC email, domain exclusions, campaigns (plan, edit, samples, approve, duplicate, pause, resume, archive, targeting preview, leads), customer-uploaded **custom lead lists** (with background random-sample quality validation and disclosure of skipped invalid emails on accepted runs), prospect replies inbox, statistics, billing, top-ups, auto top-up, monthly send limits, daily volume, payment methods, and public preview runs.
- Added the Cold Email-focused remote MCP endpoint `https://smbsalesboost.com/mcp/cold-email` (65 `ce_*` tools) alongside the unified `https://smbsalesboost.com/mcp` endpoint (138 tools total: 65 Cold Email + 73 Data). Cold Email customers can create API keys from the Cold Email dashboard (API & MCP tab) without needing a Data subscription.
- `SKILL.md`, `REFERENCE.md`, `openapi.json`, and `smb_api.py` are updated to match.

## What's new in version 1.10.7 (November 2026)

- The 14-day free trial now starts with a fixed number of free credits: 200 on Starter, 300 on Growth and 500 on Scale (it was half of the plan's monthly credits). `POST /purchase` reports the new number in `trial.credits`, a trial plan switch (`change-plan` with `mode: switch_trial`) gives the new plan's trial credits minus what the trial already used, and `activate_now` carries the same amount into the rolling balance.
- Enrichment runs now report their progress: `GET /enrichments/{id}` and `GET /enrichments` carry `progress` (stage, URLs crawled of the total, percent and an estimated time remaining, updated about every 15 seconds) and, when none of the URLs fetched live returned results, a `notice` message to show the user, with `live.noResponse` and `live.filteredOut` saying why.
- Enrichment files are kept for 90 days after they are ready: run reads carry `result.expiresAt` and `result.expired`, and `GET /enrichments/{id}/download` answers `410 expired` after that.
- `SKILL.md`, `REFERENCE.md` and `openapi.json` are updated to match.

## What's new in version 1.10.6 (November 2026)

- `GET /leads` now refuses `maxCredits`, `maxResults` and `limit` values it cannot read with `400 bad_request` instead of ignoring them: an empty value, text, a decimal, a negative number, a value given twice, and `0` for `maxResults` or `limit` (`maxCredits=0` still means "only leads I already have"). A bad `maxCredits` used to mean "no cap". Nothing is searched or charged on such a call. `smb_api.py` refuses the same values before sending, as before.
- CSV exports protect spreadsheets from formula cells: a cell (or a part of it after a semicolon or a tab) that starts with `=`, `+`, `-` or `@` is written with a single quote in front, for example `'=SUM(A1)`. Plain numbers and phone numbers such as `+1 555 010 0000` are not changed. JSON and XLSX are unchanged.
- Email schedules show who opted out: `GET /email-schedules` and the create / update answers carry `optedOutRecipients` and `optOutProblem` (set when every recipient opted out; such a schedule sends and charges nothing). New: `POST /email-schedules/{id}/opt-outs/remove` removes one opt-out when that person asked to receive the emails again (the script requires `--confirm`).
- Keyword lists: while a list or its paired list is being refined, `PUT /keyword-lists/{id}` (anything but `name`) and `DELETE /keyword-lists/{id}` answer `409 refinement_in_progress` and change nothing; turn auto-refine off first. `POST /ai/auto-refine/enable` on a list that is already being refined no longer starts a second run.
- `SKILL.md`, `REFERENCE.md`, `openapi.json` and `smb_api.py` are updated to match.

## What's new in version 1.10.5 (November 2026)

- A search now needs at least one search term on company name, category, registered URL or crawled URL: `businessType`, `categories`, a `nameIncludeTerms`, `urlIncludeTerms` or `crawledUrlIncludeTerms` term of 3+ characters, or `positiveKeywords` with a keyword of 3+ characters searched on at least one of those columns (the default `orColumns` are). Shorter terms and keywords are still applied but do not count. `descriptionIncludeTerms` alone, and keywords searched only on other columns such as city, no longer start a search: `GET /leads` and preview answer `requiresKeywords: true` (nothing charged) and `POST /leads/export` answers `400`. `SKILL.md`, `REFERENCE.md` and `openapi.json` are updated.
- Searches that combine such a term with filters the fast search columns do not cover (zip, street, has email or phone, description terms, numeric ranges and more) are much faster: the term finds the candidates first and the other filters are checked on those only (`X-Lead-Query-Path: twostep`). Same results as before.

## What's new in version 1.10.4 (November 2026)

- An XLSX export that would put more rows in one file than XLSX allows is now refused with `400 export_too_large` before anything is charged or recorded (it used to be refused after the charge, with a no-cost re-run as the way out). `SKILL.md` and `REFERENCE.md` are updated.
- The XLSX row limit is now Excel's own, 1,048,576 rows per sheet, instead of 20,000 rows per file, so no export needs to be split for XLSX any more.
- `POST /leads/export` now answers with download links by default (`exportId` + `downloadUrl` per file), for every export; `inline: true` returns the file bodies for exports of up to 10 MB. The script downloads the files either way. `SKILL.md`, `REFERENCE.md` and `openapi.json` are updated to match.
- The export blacklist matches websites exactly: a domain blocks itself and its subdomains (and email addresses at them), no longer look-alike domains that merely contain it, and no longer every lead without a website. A value with a path blocks that page, the pages below it and the same site's pages above it (its homepage included), not the site's other pages, and an email address blocks only that address (also when written with `https://` or a trailing `/`). A value without a dot (`plumbing`) blocks nothing. `REFERENCE.md` section 8 is updated.
- Paging `GET /leads` is faster: `page=1` keeps the search's sorted result for 5 minutes, and `page` 2 and later of the same search read it instead of searching again (`X-Lead-Query-Path: cached`), so pages do not shift when new leads arrive in between. `REFERENCE.md` is updated.

## What's new in version 1.10.3 (November 2026)

- A suggested way to search for a kind of business: look up its categories first with `GET /categories` (one kind of business often spans several, such as Dentist, Dental Clinic and Cosmetic Dentistry), preview with those names as `categories`, and if the category matches are too few, widen the search with `positiveKeywords` over company names and then websites (`orColumns`), or with `businessType`. `SKILL.md` describes it, with an example for "how many dentists were found in the last month"; a request for several kinds of business ("200 dentists and 300 lawyers") is one search per kind, each with its own categories and result count. The MCP server at `/mcp` now gives connected AI assistants the same suggestion in its server instructions. No API change.

## What's new in version 1.10.2 (November 2026)

- `POST /purchase-credits` (and the MCP tool `purchase_credits`): when the bank keeps the charge processing (an India card mandate can take up to about a day), the call now answers `202` with `"status": "processing"`, `"creditsAdded": 0` and `creditsPending`. It is not an error and must not be retried: the credits are added automatically when the bank completes the payment, and the account owner gets an email if it fails. While a credit payment of the account (such a purchase or an auto top-up) is still processing, a new purchase answers `409 payment_processing` and nothing is charged. The script prints a note for the `202` answer. `SKILL.md`, `REFERENCE.md` and `openapi.json` are updated to match.
- `POST /subscription/change-plan`: moving a running free trial to a plan whose trial needs a card issued in the US, Canada or Europe (Scale) now answers `409 trial_card_not_eligible` when the payment method on file does not qualify; nothing is changed. `REFERENCE.md` and `openapi.json` are updated to match.

## What's new in version 1.10.1 (October 2026)

- The lead reservoir is gone. `maxLeads` on `POST /leads/export` is now a plain cap like `maxResults` (the smaller one applies; `overflowCount` still says how many matching leads were left out), and nothing is kept for a later export: set `excludePurchased: true` to export only leads you have not received yet. Email schedules now send, on every run, the newest matching leads your account has not received before through any channel, up to `maxLeadsPerEmail` (at most 10,000 per email); leads that do not fit go out with a later email, and a quiet run fills up with older matches. Leads parked before stay in the dashboard's Exports tab for a while, where they can be exported or cleared. Because schedules only send leads the account has not received, they no longer send `lead.updated`, and a trigger waits up to 10 minutes for another schedule of the account before it answers `409 schedule_run_in_progress`. `SKILL.md`, `REFERENCE.md` and `openapi.json` are updated to match.
- `GET /email-schedules` gives every schedule `presetProblem`: `null`, or `{"message": "..."}` when its filter preset holds filters a schedule cannot apply (most often a keyword list deleted after the schedule was created), so a schedule that sends nothing while active is visible. `GET /keyword-lists` gives every list `usedBySchedules` (`[{id, name}]`), the schedules that send today and a delete of the list would stop. `presetProblem` also explains a schedule whose preset has no `hash`, has no positive filter or was deleted. `GET /filter-presets` gives every preset `usedBySchedules` (every schedule that uses it, paused ones too, because deleting a preset also deletes them) and `schedulable` (whether a schedule can run it). The dashboard shows the same on the schedule card, in the Keywords tab's delete dialog and in a new confirmation before the Leads tab deletes a preset that schedules use.
- Every email schedule has a limit: `maxLeadsPerEmail` is a whole number from 1 to 10,000, and a new schedule gets 100 when it is not set. `null` (which used to remove the limit), 0 and values above 10,000 answer `400 bad_request`. A schedule created before without a limit sends at most 100 leads per email, and `GET /email-schedules` shows it as 100.
- Email schedules apply every filter of their filter preset, exactly as the dashboard's Leads tab does: category filters (`catkl`, `cati`, `cate`), the email, phone and street filters, the empty / non-empty filters and the company filters now count, and a keyword list matches only the column it is saved under (a list under `nkl`, `ukl`, `ckl` and `catkl` is searched like `positiveKeywords`). A preset holding filters a schedule cannot apply, such as a keyword list that no longer exists, answers `400 preset_not_schedulable` when a schedule is created or changed, and a schedule that already uses it sends nothing: its trigger now answers that same `400` instead of `200`.

## What's new in version 1.10.0 (October 2026)

- Searches by kind of business: pass businessType (plain words, such as dental practices) and the AI categories of that business type are searched first, then company names and websites fill up. categories takes exact names, and list_categories / GET /api/v1/categories looks them up. redirectFilter now defaults to no; pass any for both.
- Email schedules run filter presets saved from the dashboard only: a preset saved through the API now answers `400 preset_not_schedulable` (such a schedule used to look active and never send).

## What's new in version 1.9.10 (October 2026)

- Cancelling a paid subscription (`POST /subscription/cancel`) now also switches the overage budget off at once and charges any overage used but not yet billed to the card on file right away, instead of letting overage run until the period ends. The answer gains an `overage` block (`switchedOff`, `chargingNowCents`, `collectedLater`), and the script's confirmation text for the call says so. While a cancellation is scheduled, `PATCH /overage-budget` with `"enabled": true` is refused with `409 cancel_pending`; a reactivation leaves the overage budget off until it is turned on again. `SKILL.md`, `REFERENCE.md` and `openapi.json` are updated to match.

## What's new in version 1.9.9 (October 2026)

- The overage budget (`PATCH /overage-budget`) is now capped at half the plan's monthly credit allowance per billing cycle, in credits or the dollar equivalent (it was 5x): Starter 250 credits or $25, Growth 1,000 or $75, Scale 5,000 or $250, Platinum 50,000 or $1,500, Enterprise 125,000 or $2,500. A larger budget is refused with `400`; for more, turn on auto top-up. The credit purchase limit (5x) is unchanged. `REFERENCE.md` and `openapi.json` are updated to match.

## What's new in version 1.9.8 (October 2026)

- Free-trial wording in `SKILL.md` shortened to "One trial per person." No change to commands or behavior.

## What's new in version 1.9.7 (October 2026)

- Cancelling during the 14-day free trial now ends the trial immediately (access and all credits are removed at once, nothing is charged), so `POST /subscription/cancel` needs `{"endTrialNow": true}` for a trial and otherwise answers `409 trial_cancel_confirmation_required`. A paid subscription is still cancelled at the end of the billing period. The call also accepts optional `reasons` and `feedback`.
- Moving back to your original plan while a downgrade is pending is now free (`changeType: "downgrade_cancelled"`): nothing is charged and the renewal date does not change.
- If the subscription is set to cancel, `POST /subscription/change-plan` removes the cancellation with any plan change: an upgrade (or a trial `activate_now`) is charged and starts now, a downgrade takes effect at the renewal date, and choosing the current plan reactivates the subscription at no charge (`changeType: "reactivated"`). Every success reports `cancellationRemoved`. After a subscription has ended, `POST /purchase` starts a new one (charged at checkout; an address that has held a subscription gets no free trial, `trial.reason: "previously_subscribed"`).
- `GET /me` adds `trialExtension` and `billingPause`, the state of the one 14-day trial extension and the one-month billing pause, which are offered in the dashboard only.
- Description wording: the skill now describes itself as finding high-converting local businesses (SMBs) for outbound sales. No change to commands or behavior.
- `openapi.json` is again an exact copy of the live API specification (`https://smbsalesboost.com/openapi.json`), including the fields of the `export.leads` integration event ("Exported leads (batched)") added in October 2026.
- `POST /ai/generate-keywords` no longer deletes anything and can target any categories: send `{"categories": [...]}` (up to 3, also categories that are not in the account's settings) or no body for the account's target categories (1 to 3), plus optional `keywordType` and one-off company details. Each call adds new keyword lists and leaves existing lists, and generations still running, alone, so it no longer needs `--confirm`. The answer includes `keywordJobId`, `categories` and `keywordType`; with no categories to use it answers `400 no_target_categories` instead of a "started" answer that generated nothing. `GET /ai/keyword-status` now shows each job's `categories`, `keywordType`, `error` (for a failed or cancelled job) and `completedAt`, and its `createdAt` is filled.

## What's new in version 1.9.6 (October 2026)

Long-running calls no longer hit the 100-second network timeout:

- **Background jobs:** `POST /leads/export`, `POST /email-schedules/{id}/trigger`, `POST /ai/suggest-categories` and the three `POST /lead-export-history/...` calls now answer as usual when they finish within about 75 seconds, and otherwise answer `202` with a `jobId` while the work keeps running on the server. The script follows the job with the new `GET /jobs/{jobId}` endpoint (progress is printed on stderr) and then handles the final answer exactly like before: exports and files are saved the same way.
- **Safe retries:** each of these calls sends an idempotency key and prints it. If a call times out, re-running the same command with `--idempotency-key` set to that value returns the same job instead of exporting or sending again (the server keeps the key with the job for up to about 25 hours after it finishes, about 48 hours for a schedule trigger; a server restart forgets it).
- **New options:** `--async` (answer `202` at once and print the `jobId`), `--no-wait` (print the `jobId` instead of following a `202`) and `--job-timeout SEC` (how long to follow a job, default 3600). `GET /jobs/{jobId}` can also be called directly; it waits for the result and saves any file.
- **New answers:** `409 schedule_run_in_progress` when a schedule's regular run is sending it at that moment (nothing was sent), `429 job_capacity_busy` and, for exports and lead searches, `429 charge_in_progress` (nothing was charged), `410 job_result_expired` once a finished result is no longer kept (for about a day, then `404 job_not_found`; never repeat an export or a send then, check what it already did first), and `503 schema_types_warming` from `GET /leads/other/schema-types` right after a server restart. `REFERENCE.md` section 16 has the details, and `openapi.json` matches the live API.

## What's new in version 1.9.5 (October 2026)

- Version number only: this release has the same content as 1.9.4 and is published as 1.9.5. `smb_api.py --version` and the User-Agent the script sends now report 1.9.5.

## What's new in version 1.9.4 (October 2026)

Updated for this month's integration changes:

- **`lead.updated` only for real changes:** it is now sent when a lead you already received reaches your account again with a newer Last Buying Signal than when you last received it (an export or email schedule that includes it, a push to another integration, or a `GET /leads` page or MCP `search_leads` call that returns it), or when a Lead Export History refresh finds that newer data (except for leads on your export blacklist). Receiving an unchanged lead again sends nothing.
- **Fuller event samples:** `export.completed` and `email_schedule.sent` now fill in `sampleLeads` (up to 5 leads, each with id, companyName, website, email, phone, city and state); before, only the id had a value.
- **One lead shape for webhooks:** a `leadId` push to a webhook sends the same flat lead summary as a live `lead.created` event, with source `crm_push`. A push of your own data still sends `{"lead": <your object as sent>, "source": "manual_push"}`.
- **HubSpot Companies:** HubSpot integrations create or update Contacts matched by email (a lead without an email creates no Contact) and Companies matched by website domain, or by exact company name when the lead has no website of its own (none, or a social or listing page such as Facebook or Yelp), and link each Contact to its Company. Before, every delivery added a new Company. If HubSpot does not confirm which account you signed in to, a connection now stops with nothing connected or changed: try again a minute later.
- **Reconnect a CRM:** connecting a CRM account that is already connected re-authorizes that integration in place: it gets new access, a `needs_attention` integration becomes connected again, a paused one stays paused, and its events, field mapping, Pipedrive deal settings and delivery history are kept. The 25-integration limit applies only to new connections. The agent uses this when a CRM integration needs attention because its access was removed or expired, and the dashboard has a Reconnect button for each CRM integration.
- **CRM events and pacing:** HubSpot, Salesforce and Pipedrive integrations take only `lead.created` and `lead.updated`; a subscription to any other event returns `400 validation_error`. Deliveries to these CRMs are sent at most 3 at a time per integration, and HubSpot calls are paced to HubSpot's rate limits, so a large export reaches the CRM gradually.
- **Every push and retry counts:** every push (HubSpot and Salesforce included) is recorded in the integration's deliveries and counts toward `needs_attention` like any other delivery, and so does a retry that could not reach the destination.
- **Lead export history:** on refresh and refresh-and-export, an invalid date or filter value returns `400` with a message naming it (an invalid date used to cause a server error), and refresh-and-export checks everything before it changes any entry.
- `smb_api.py --version` and the User-Agent the script sends now report 1.9.4.

## What's new in version 1.9.3 (October 2026)

- **Version numbers match the GitHub releases:** what earlier notes called 2.1.0 is 1.9.2, and 2.0.0 is 1.9.1. `smb_api.py --version` and the User-Agent the script sends now report 1.9.3.
- **Safer deletes:** before deleting a saved search (filter preset), the agent names the email schedules that will be deleted with it. When you only want something to stop, it offers to pause it instead: a paused email schedule keeps its list of recipients who unsubscribed, and a paused integration keeps its delivery log and signing secret. The script's confirmation messages say the same.
- **Lost signing secret:** before deleting a webhook integration to get a new secret, the agent reads it and shows you its destination and events, then recreates it with the same values after you approve.

## What's new in version 1.9.2 (October 2026)

- **Integrations through the API:** the agent can now list, create and manage CRM and webhook integrations (HubSpot, Salesforce, Pipedrive, Zapier, n8n, Make, Pipedream, Clay and any webhook URL), send a test event, push a lead, read the delivery log and set up CRM field mappings. Integrations send lead data, including business contact details, to systems outside SMB Sales Boost, so the agent describes the destination and asks for your approval first, and every call that sets one up or sends data through it needs `--confirm`.
- **Owner safeguards:** the dashboard shows which API key created or last re-pointed each integration (pausing it, or resuming it in the dashboard, keeps that label). When an API key creates a webhook integration, connects a CRM, changes where an integration sends data, adds events or re-enables one, the account owner is emailed for each change; during bursts of more than 10 changes in an hour, further changes are combined into summary emails. When you revoke an API key you can also pause every integration that key set up, and a CRM connect link the key asked for stops working.
- **Credit caps enforced by the script:** `GET /leads` and `POST /leads/export` without `maxCredits` now need `--confirm`, and a `maxCredits` of `null`, a negative number, a decimal, `true`/`false` or text is refused before anything is sent (previously a `null` cap on an export was silently removed). On `GET /leads`, `limit` must be one whole number from 1 to 1000 (the API reads `0` as a page of 100, so the script refuses it).
- **No automatic retries for integration changes:** a `429` or `503` on a call that creates, changes or sends through an integration is returned with advice (check `GET /integrations` or the delivery log first) instead of being repeated by the script.
- Clearer advice after a timeout (for example, check `GET /integrations` before creating a webhook again: the same URL returns `409 integration_exists`, a changed URL creates a second integration with its own signing secret, and a lost secret means delete and create again), a `--help` list of every call that needs `--confirm`, and the skill metadata now declares `python3` and the homepage.

## What's new in version 1.9.1 (October 2026)

- Updated for the current API: buying-signal names and filters (`lastBuyingSignalFrom`, `buyingSignalTypeFilter`, "Last Buying Signal" and "Buying Signal Type"), the current lead fields (Total Phones, Tier 1-6 emails, founders, software, ad pixels, ratings and more) and dozens of new filters.
- New features: URL enrichment, 90-day export history with direct downloads, free re-export of leads you already received, the overage budget, and the 14-day free trial (including trial plan switching and early activation).
- One lead database: the former Home Improvement database was retired, so every request uses the Main database.
- Correct rate limits (600 requests per minute; 5 exports per minute) and error handling.
- `smb_api.py` rewritten: no third-party packages; CSV and JSON exports now save correctly (previously only XLSX did); downloads are saved instead of discarded; safe, bounded retries; a `--confirm` safety gate for purchases, plan changes, automatic charges, enrichments, sending email and deleting data (searches and exports spend credits without it, so the agent previews first and caps each one with `maxCredits`); `--dry-run`, `--compact` and `--out` options; the API key is read from the environment.
- New `REFERENCE.md` with every parameter, field, status and error, so `SKILL.md` stays short.

## Installation

The skill is a folder:

```
smb-sales-boost/
├── SKILL.md        Agent instructions (with OpenClaw metadata)
├── REFERENCE.md    Complete API details for the agent
├── smb_api.py      API client (Python 3.8+, standard library only)
├── openapi.json    Published OpenAPI 3.1 specification (reference)
├── README.md       This file
└── LICENSE
```

**Claude Code:** copy the folder to `~/.claude/skills/smb-sales-boost/` (available in every project) or to `.claude/skills/smb-sales-boost/` inside a project.

```bash
git clone https://github.com/Tomsonx232/smb-sales-boost-skill.git ~/.claude/skills/smb-sales-boost
```

**OpenClaw:** place the folder in your skills directory, for example `<workspace>/skills/smb-sales-boost/`.

## Requirements

- An SMB Sales Boost subscription: Starter, Growth, Scale, Platinum or Enterprise (an active free trial works too). New customers can also subscribe through the API; the agent can start the checkout for you.
- An API key from the dashboard: [Dashboard > API](https://smbsalesboost.com/dashboard?tab=api). Keys start with `smbk_`.
- Python 3.8 or newer. No packages to install. On Windows the agent runs it with `py -3` and passes JSON in files.

## Configuration

Set the API key as an environment variable before starting your agent:

```bash
export SMB_SALES_BOOST_API_KEY="smbk_your_key_here"
```

For OpenClaw, the skill declares `SMB_SALES_BOOST_API_KEY` as its required variable (`metadata.openclaw.requires.env` and `primaryEnv` in `SKILL.md`) and `python3` as its required program (`requires.bins`). You can configure it in `~/.openclaw/openclaw.json`:

```json
{
  "skills": {
    "entries": {
      "smb-sales-boost": {
        "enabled": true,
        "apiKey": { "source": "env", "provider": "default", "id": "SMB_SALES_BOOST_API_KEY" },
        "env": {
          "SMB_SALES_BOOST_API_KEY": "smbk_your_key_here"
        }
      }
    }
  }
}
```

Optional: set `SMB_SALES_BOOST_OUTPUT_DIR` to choose where exported files are saved. Otherwise they go to `/mnt/user-data/outputs` when that folder exists, or to `./smb-sales-boost-files`.

Never paste your API key into a chat, a shared document or version control.

## What you can ask

- **Search:** "Find new dental practices in Texas", "Auto repair shops in Chicago that just got a new phone number", "Bakeries and caterers in New York, excluding franchises"
- **Buying signals:** "Show me businesses with a buying signal in the last 7 days", "Only businesses that just added an email address"
- **Preview for free:** "How many med spas are in Florida?" (masked contacts, no credits)
- **Control spending:** "Search but spend at most 25 credits", "Show me only leads I already bought" (free)
- **Export:** "Export these leads as a CSV", "Export only leads I don't have yet", "Export as XLSX with my saved format"
- **Re-download:** "Download my export from last week", "Re-export the leads I bought in September" (free)
- **Enrich websites:** "Get the phone numbers and emails for these 200 websites"
- **Automate:** "Email new HVAC leads in Ohio to my team every day", "Split leads evenly among my reps"
- **Keywords and categories:** "What kinds of businesses should I target?", "Turn on auto-refine for my keyword list"
- **Integrations:** "Send every new lead to my Zapier webhook", "Connect my HubSpot", "Are my integrations working?", "Reconnect my HubSpot", "Pause the Make integration"
- **Account:** "How many credits do I have?", "Buy 1,000 more credits", "Upgrade to Growth", "Set up auto top-up", "Cancel my subscription"
- **Sign up:** "I want to start a Starter trial"

## Plans and credits

| Plan | Price / month | Credits / month | Extra credits | Free trial |
|---|---|---|---|---|
| Starter | $49 | 500 | $0.10 each | 14 days, 250 credits |
| Growth | $149 | 2,000 | $0.075 each | 14 days, 1,000 credits |
| Scale | $499 | 10,000 | $0.05 each | 14 days, 5,000 credits |
| Platinum | $1,999 | 100,000 | $0.03 each | No |
| Enterprise | $4,999 | 250,000 | $0.02 each | No |

- Each **new** lead you search or export costs 1 credit. Leads you already received are free to get again, and previews are always free.
- Unused credits roll over while your subscription is active. A downgrade makes the whole remaining balance (including purchased credits) expire at the next renewal, and cancelling forfeits it when the subscription ends (at once when you cancel during a free trial).
- Free trial: a payment method is required. The plan price is not charged until day 14, when it is charged automatically unless you cancel first. Cancelling during the trial ends it immediately, together with its access and credits (the agent asks you to confirm that). Credits you buy during the trial, and activating the plan early, are charged right away. One trial per person.
- URL enrichment: 1 credit per new database match, 0.1 credit per website fetched live, nothing for URLs that return no data.
- All charges are final; there are no refunds.

## Safety by design

- **Your approval for anything that costs money.** The agent must ask before buying credits, changing plans, starting a subscription checkout, turning on automatic charges (auto top-up, overage budget) or starting an enrichment. The client script refuses these calls unless the agent adds `--confirm`, which the instructions allow only after you approve.
- **Your approval before emailing anyone or deleting anything.** Email schedules are created paused for your review; sending, cancelling and deleting also need `--confirm`.
- **Your approval before lead data leaves SMB Sales Boost.** Creating a webhook integration, connecting a CRM, pointing an integration at a new destination, re-enabling it, changing the header API key it sends, pushing a lead, sending a test event, retrying a delivery and changing or testing a CRM field mapping all need `--confirm`, after the agent has told you where the data goes. When an API key creates or re-points an integration, the account owner is emailed for each change; during bursts of more than 10 changes in an hour, further changes are combined into summary emails. The webhook signing secret is shown once and the script never saves it to a file.
- **Credit caps.** The agent previews first for free and sets a credit limit on every search and export. The script refuses an uncapped search or export unless you approved it, and refuses a cap that the API would ignore.
- **Safe retries.** Only rate-limit and temporary-unavailability errors are retried automatically, and never on a call that creates, changes or sends through an integration. A request that may have charged or sent data is never repeated blindly; the script explains how to check first. Exports, schedule triggers and the other long-running calls carry an idempotency key, so re-running a timed-out call with that key returns the same job instead of charging or sending again.

## Security

- **No shell injection:** every call goes through `smb_api.py`, which sends structured JSON over HTTPS. User text is never built into a shell command (text containing quotes is passed in a file).
- **Fixed destination:** requests go only to `https://smbsalesboost.com/api/v1`. Endpoints are validated, redirects are never followed, and the key is never sent to the public sign-up endpoints. Short-lived download links are fetched without the key, over HTTPS, and only from Amazon S3 (`amazonaws.com`) hosts; they are not printed unless the agent explicitly asks for the link instead of the file (`--no-fetch`).
- **Safe files:** file names from the server are reduced to a plain base name with a `.csv`, `.json` or `.xlsx` extension and written only inside the output folder, as new files readable only by you (existing files are never overwritten).
- **Key protection:** the key is read from `SMB_SALES_BOOST_API_KEY` and sent only in the `Authorization` header. It is never printed, logged or saved.
- **Personal data:** exported files contain business phone numbers and email addresses. Keep them in a secure location and do not share them publicly.

## Verifying the published files

SMB Sales Boost publishes the SHA-256 digest of each file in this skill except LICENSE at [https://smbsalesboost.com/.well-known/agent-skills/index.json](https://smbsalesboost.com/.well-known/agent-skills/index.json). To check your copy:

```bash
sha256sum SKILL.md REFERENCE.md README.md smb_api.py openapi.json
```

## Also available

- **MCP server:** a remote Model Context Protocol server at `https://smbsalesboost.com/mcp` (Bearer API key). Details: [server card](https://smbsalesboost.com/.well-known/mcp/server-card.json).
- **API documentation:** [https://smbsalesboost.com/docs/api](https://smbsalesboost.com/docs/api) and the [OpenAPI specification](https://smbsalesboost.com/openapi.json).
- **Dashboard-only features:** API key management (including pausing the integrations a key set up when you revoke it), billing details, undoing a cancellation, pausing a paid subscription for one billing cycle and extending a free trial by 14 days.

## Data accuracy

Lead data comes from publicly available sources and is not verified. Phone numbers and email addresses are not checked for deliverability, and figures such as revenue, employee counts and ratings are estimates. Verify important details before relying on them.

## Support

support@smbsalesboost.com - https://smbsalesboost.com

## License

MIT - see `LICENSE`.
