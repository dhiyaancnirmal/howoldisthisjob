# Growth brainstorm: howoldisthisjob.com

Date: 2026-11-26. Task: REC-10. Research only; nothing here has been built, deployed or posted.

Labels used below:

- **Measured**: we ran it ourselves on 2026-11-26. The command or method is given.
- **Source**: a primary page we read. Linked.
- **Secondary**: a search summary or third-party estimate we could not confirm at the primary page. Treat as directional.
- **Inference**: our reasoning, not a fact.

## Where we start

Usage since 2026-04-22 (production history database, from the task brief):

- 1,955 successful analyses from 501 anonymous cookie sessions; 519 analyses from 106 sessions in the last 30 days.
- About 370 visits in the last 30 complete days (Cloudflare Web Analytics, sampled).
- 28 supported platforms. npm package `howoldisthisjob` at 0.1.0, 261 lifetime downloads, 14 in the last month.
- Of analysed postings: median age 22 days, 45.8% at least 30 days old, 23.4% at least 90 days, 6.1% flagged as likely reposts. These are URLs people chose to check, so they are not a market rate. Sessions are not users.

Three facts about the current product shape every idea below (all **measured**):

1. **Crawlers see an empty page.** `curl https://howoldisthisjob.com/about/` returns the Vite shell: a `<head>` with one site-wide description and an empty `<div id="root">`. Search engines that render JavaScript can still read it, but AI crawlers and Cloudflare's indexer get almost no text. The sitemap lists five pages.
2. **The extension is not in any store.** The extension page offers `/downloads/how-old-is-this-job-extension.zip` and tells people to turn on Chrome developer mode and "Load unpacked" (`site/src/pages/extension.tsx`, `extension/README.md`).
3. **Public ATS job-board APIs expose real posting dates with no login.** Greenhouse's board API returns `first_published` per job, Lever's postings API returns `createdAt`, and Ashby's posting API returns `publishedAt`. Field presence checked with `curl` against `boards-api.greenhouse.io/v1/boards/stripe/jobs`, `api.lever.co/v0/postings/skio?mode=json` and `api.ashbyhq.com/posting-api/job-board/ramp`. Greenhouse documents these read endpoints without auth; only application submission needs Basic Auth ([Greenhouse Job Board API](https://docs.greenhouse.io/job-board.html)).

A quick sample of five Greenhouse boards on 2026-11-26 (**measured**, age = days since `first_published`):

| Company board | Open jobs | Median age (days) | Open 90+ days |
|---|---:|---:|---:|
| stripe | 768 | 53 | 193 (25%) |
| databricks | 881 | 95 | 461 (52%) |
| figma | 141 | 62 | 56 (40%) |
| airbnb | 201 | 35 | 43 (21%) |
| discord | 30 | 33 | 7 (23%) |

This is five hand-picked boards, not a sample of the market. It shows that the data exists, is free to read, and varies a lot between companies. That variation is what makes it interesting to job seekers and to reporters.

## What the Cloudflare post makes possible

[Search for Agents](https://blog.cloudflare.com/search-for-agents) (Cloudflare, 2026-11-25) is a dashboard toggle that creates an AI Search index of your zone, crawls it, and serves `https://<domain>/.well-known/search?q=...`. It also adds `agent:endpoint`, `agent:method`, `agent:instructions` and `agent:documentation` meta tags to every HTML page so agents can find the endpoint. Results are retrieved page chunks in Markdown with relevance scores, "not a generated answer". It also accepts the new HTTP `QUERY` method (RFC 10008) ([docs](https://developers.cloudflare.com/ai-search/how-to/search-for-agents/)).

What that means for us (**inference** from the docs):

- **Today it would have almost nothing to index.** It crawls pages on the zone (subdomains off by default, so `api.howoldisthisjob.com` is not included). AI Search does offer a rendered mode with a headless browser ([website data source](https://developers.cloudflare.com/ai-search/configuration/data-source/website/)), so the empty shell can be worked around, but even rendered we have only five short pages. It can search content we publish; it cannot run an estimate.
- **It becomes useful once we publish a corpus.** If we publish thousands of company and job-age pages (idea 1), the toggle gives agents a search endpoint over them at no build cost. So it multiplies idea 1 rather than standing alone.
- **Costs** ([limits and pricing](https://developers.cloudflare.com/ai-search/platform/limits-pricing/)): AI Search billing starts 2026-12-01. Every account gets 1,000 semantic and 1,000 full-text queries a month and 5M ingestion tokens; after that, $0.75 per 1,000 semantic queries and $2.00 per GB-month of stored Markdown. Workers Free crawls at most 500 pages a day, which matters for a large corpus.
- **The neighbouring pieces matter more for an API product.** Cloudflare's [Agent Readiness](https://blog.cloudflare.com/agent-readiness/) post scores sites on discoverability (robots, sitemap, Link headers), Markdown content negotiation, bot controls, and capabilities: an API Catalog at `/.well-known/api-catalog` (RFC 9727), an MCP Server Card, Agent Skills and WebMCP. Across the top 200,000 domains, Markdown negotiation passed on 3.9% of sites and MCP Server Cards plus API Catalogs appeared on "fewer than 15 sites". Being early here is cheap. [Markdown for Agents](https://developers.cloudflare.com/fundamentals/reference/markdown-for-agents/) needs a Pro zone plan or higher.

## What the evidence says about demand

- **Job seekers worry about this a lot.** In ResumeBuilder's 2026-08-27 survey of 1,011 U.S. adults who searched for work in the past two years, 86% said they had met a suspected ghost job and 58% said they had interviewed for one ([Source](https://www.resumebuilder.com/ghost-jobs/)). This measures suspicion, not the share of fake postings.
- **The press covers ghost-job data steadily.** Fortune, Fox 5, Allwork.Space, CPA Practice Advisor and Moneywise all ran ghost-job stories in 2025 and 2026 based on company data (for example Greenhouse's figure of about 19% of postings with no hiring activity, and MyPerfectResume's JOLTS analysis claiming about 30% of openings never led to a hire) ([Fox 5](https://www.fox5atlanta.com/news/ghost-jobs-greenhouse-analysis), [Moneywise](https://moneywise.com/news/top-stories/ghost-jobs-job-openings-hiring-gap), [MyPerfectResume](https://www.myperfectresume.com/career-center/careers/basics/ghost-job-economy)). **Secondary**: we could not find the original Greenhouse report, and its year is inconsistent across articles.
- **The law is starting to require it.** Ontario's Employment Standards Act rules, in force since 2026-01-01 for employers with 25 or more staff, require public postings to say whether a vacancy exists. New Jersey (S2136) and California have bills ([Bloomberg Law](https://news.bloomberglaw.com/states-of-play/state-job-ad-bills-shift-from-pay-ranges-to-ghost-jobs-ai-use), [SHRM](https://www.shrm.org/topics-tools/news/talent-acquisition/new-york-law-ghost-job-postings), [Employment Hero](https://employmenthero.com/en-ca/news/ontario-anti-ghosting/)). **Secondary**: the Ontario government page refused our fetch, so check it before quoting details.
- **Comparable date-reveal extensions have thousands of users.** Indeed Date Reveal: 4,000 users, 4.3 stars from 15 ratings, free ([Chrome Web Store](https://chromewebstore.google.com/detail/indeed-date-reveal/olkkdbmdiemfkamddhglaacahonabkdl)). JobScrub for Indeed: 1,000 users, freemium with 50 free reveals a day ([Chrome Web Store](https://chromewebstore.google.com/detail/jobscrub-for-indeed-revea/kllffaphjphbkjjnmpegofkkcokbfahk)). "Ghost job detector" extensions that guess a score are much smaller: Ghost Jobs shows 263 users and no ratings ([Chrome Web Store](https://chromewebstore.google.com/detail/ghost-jobs/jhmmhjhhpibfampmkjfbiancbnbgogik)), and others in search results showed 9 to 70 users (**secondary**). That suggests a real date beats a guessed "ghost score". Simplify, a broader job-search extension, is reported at 500,000+ users (**secondary**, from a rival's blog).
- **A competitor already publishes a data report for press and search.** SeekerScore's ["How long job postings live" 2026 report](https://www.seekerscore.com/insights/how-long-job-postings-live-2026) uses 339,289 postings from its own index, with a "suggested citation" block and "free to cite with attribution". It measures age from first-seen in its index, not the employer's posting date. We can measure the employer's own date.
- **The direct competitor already serves agents.** whenthisjobwasposted.com is free, has a beta MCP server at `mcp.whenthisjobwasposted.com/mcp`, a REST API, and setup guides for Claude, ChatGPT, Cursor, Zapier, n8n and others, rate limited at 60 requests per minute per IP ([Source](https://whenthisjobwasposted.com/connect)). We beat it on 5 of 23 ATS families, lost 1, tied 17, and were about 5x faster at the median (`docs/head-to-head-whenthisjobwasposted-2026-04-21.md`).
- **AI referral traffic is real but small.** AI referrals were 0.32% of all website traffic in January to April 2026, across 101,574 sites ([SE Ranking](https://seranking.com/blog/ai-traffic-study/)). Cloudflare reports AI crawlers fetch hundreds to tens of thousands of pages per referral they send back ([Cloudflare](https://blog.cloudflare.com/ai-search-crawl-refer-ratio-on-radar)). So "agents as users" should be measured in API calls, not visits.
- **Google's own AI guidance says special AI files do not help.** Google's generative AI search guide says llms.txt is not needed and warns against over-investing in structured data for AI features ([Search Engine Journal](https://www.searchenginejournal.com/googles-new-ai-search-guide-calls-aeo-and-geo-still-seo/), [SE Roundtable](https://seroundtable.com/google-llms-txt-files-hurt-help-41512.html)). **Secondary**. Content that is actually on the page is what counts.

## Ranked ideas

Ranking weighs size of the upside, strength of evidence, cost to build and how well it fits what we already have.

### 1. A public job-age index: a page for every company's open jobs

- **Mechanism.** Pull every open job from public Greenhouse, Lever and Ashby boards (then Workable, SmartRecruiters and others we already support), store the real posting date, and publish one static page per company: "How old are Stripe's open jobs?", with median age, share open 90+ days, likely reposts, and a sortable list. Add per-role and per-city rollups later. Each job links to our estimate page. Refresh daily.
- **Who uses it.** People searching a company name with "jobs", "hiring" or "ghost jobs"; reporters who want a number; AI answer engines that need a citable fact.
- **Evidence.** The data is free and real (see the table above: Databricks has 52% of 881 open jobs older than 90 days). The press runs this kind of number often. SeekerScore built exactly this content shape with a weaker date signal. Programmatic pages are a known pattern (for example Retool and UserPilot are reported near 100K monthly organic visits each from template pages; **secondary**, [upGrowth](https://upgrowth.in/how-retool-programmatic-seo-delivers-104-3k-monthly-organic-traffic/)), but we found no verified traffic number for a job-data index like this one.
- **Rough size (inference).** No verified comparable, so the first 1,000-company pass is the test. If even 1 in 10 company pages earned 10 visits a month, that is 1,000 visits a month, about 3x today's 370. The upside is in the long tail of company names, which grows with coverage.
- **Also unlocks.** A large corpus is what Search for Agents and Markdown for Agents need. It also gives us something to say in idea 4.
- **What it takes.** A scheduled Worker that reads board APIs into D1; prerendered HTML pages (not the SPA shell); a sitemap index. The hard part is the list of company board slugs, not the crawl. Seed from public company lists and from careers pages that link to ATS boards. Whether to also seed from companies in our own history table is Dhiyaan's call, since those are URLs users submitted. Respect each API's rate limits.
- **Risks.** `first_published` appears only in an example response in Greenhouse's docs, and we have not tested whether it resets when an employer reposts; check against our estimator before trusting it at scale. Thin or duplicate pages can be ignored by Google; every page needs real numbers and enough jobs to be worth reading. Naming companies as "ghost job" offenders invites complaints, so describe the data neutrally ("open 90+ days") and do not call a job fake.
- **How we'd measure it.** Pages indexed and impressions in Google Search Console; organic visits in Cloudflare Web Analytics; estimates started from index pages; inbound links and press mentions.

### 2. Put the extension in the Chrome Web Store and Firefox Add-ons

- **Mechanism.** Store listing, search placement in the store, one-click install, automatic updates. Today the only way in is a zip and developer mode, which loses nearly everyone (**inference**).
- **Who uses it.** Active job seekers browsing ATS pages, LinkedIn and Indeed.
- **Evidence.** Indeed Date Reveal has 4,000 users and JobScrub 1,000 with a narrower job (Indeed only). Our extension covers 11 ATS families plus LinkedIn, Indeed and Google Careers source-link recovery (`extension/README.md`). Store listings rank on name and description words like "job posting date" and "ghost job".
- **What it takes.** A store developer account (needs Dhiyaan, it is a new account), privacy disclosures, screenshots we already have (`site/public/extension-screenshots`), and a review that may question the `tabs` permission. Firefox needs a small manifest change.
- **Rough size (inference).** The comparables sit at 1,000 to 4,000 users. Even 1,000 weekly users would be about 10x the 106 sessions we saw in the last 30 days, and an installed extension checks jobs without anyone visiting the site.
- **How we'd measure it.** Weekly users and ratings on the store pages; batch-estimate calls with an extension origin; installs per site visit.

### 3. Make the estimator an agent tool: MCP server, API catalog and app listings

- **Mechanism.** Wrap the existing `/api/v1/estimate` and `/api/v1/batch-estimate` in a remote MCP server (Cloudflare's Agents SDK runs on Workers), publish `/.well-known/api-catalog` and an MCP Server Card, and list it in the ChatGPT app directory, Anthropic's connector directory and MCP registries. Give agents one clear job: "before you suggest or apply to a job, check how old it is."
- **Who uses it.** People who run their job search through ChatGPT or Claude, and the growing set of job-search agents and auto-apply tools that need a freshness filter. Job-search MCP servers already exist from ZipRecruiter, Startup.jobs, Applystead and others ([mcpservers.org](https://mcpservers.org/servers/applystead-com-developers), [Startup.jobs](https://startup.jobs/mcp)); none of the ones we saw checks posting age, so we would complement them.
- **Evidence.** Weaker than ideas 1 and 2. OpenAI opened app submissions on 2025-12-17 ([OpenAI](https://openai.com/index/developers-can-now-submit-apps-to-chatgpt/)), but we found no install or usage numbers for any directory. Our main competitor already ships MCP, so this is parity, not an edge. Our edges are accuracy and speed.
- **What it takes.** About a day for the MCP wrapper around existing endpoints; rate limits and abuse controls on a free endpoint; directory review. Later, Cloudflare's [Monetization Gateway](https://blog.cloudflare.com/monetization-gateway-beta/) (closed beta, U.S., per-request charging over HTTP 402 and x402) could charge heavy agent users without accounts.
- **Rough size (inference).** Unknown; no directory publishes usage. One job-search agent that checks every job it suggests could send more estimates a day than the site does a month (519 in the last 30 days), so the ceiling is high but unproven.
- **How we'd measure it.** MCP and API calls per week split by client; distinct calling clients; repeat callers. Not visits.

### 4. A monthly "job age report" built from the index

- **Mechanism.** Each month publish the median age of open jobs by company, industry and ATS, the share open 90+ days, and repost rates, with a citation block and a CSV. Pitch it to the reporters who already write ghost-job stories, timed with news like New Jersey's or California's bill votes.
- **Who uses it.** Labor and careers reporters, career coaches, and job seekers who share it; AI answer engines that cite it.
- **Evidence.** The steady stream of press stories above, and SeekerScore choosing the same format. Our signal is the employer's own posting date, which is a better story ("the employer's own system says this job has been open 200 days").
- **What it takes.** Idea 1's data plus a report template. Low marginal cost once idea 1 exists.
- **How we'd measure it.** Press mentions, referring domains, and traffic spikes on report days.

### 5. Prerender the existing site and add useful pages

- **Mechanism.** Serve real HTML for the five pages (Vite prerender or a Worker), give each its own description, and add pages that answer real questions: how each ATS shows dates, why "posted 2 days ago" can be a repost, what Ontario's rule means for job seekers. This is a prerequisite for ideas 1 and 4 and for any AI crawler reading us at all.
- **Who uses it.** Search engines and AI crawlers first; then job seekers searching questions like "how to tell if a job posting is old".
- **Evidence.** **Measured**: the current HTML has no body text. Google says AI features use the normal search index and ranking, so plain, real content is what matters, not llms.txt.
- **What it takes.** Small. A build step and a few hand-written pages.
- **How we'd measure it.** Search Console impressions per page; whether Markdown fetches return real text.

### 6. A freshness API for job boards and auto-apply tools (B2B)

- **Mechanism.** Sell batch freshness checks to job boards, aggregators and auto-apply tools so they can hide or label stale jobs.
- **Evidence.** Thin. Auto-apply tools are crowded and reviews question their value ([Hiration](https://www.hiration.com/blog/ai-auto-apply-bots/)); the one early player we found, Sonara, reportedly shut down (**secondary**). We found no public pricing for a comparable freshness API. Worth one or two conversations once ideas 1 and 3 show the data holds up, not before.
- **What it takes.** The batch endpoint already exists; add API keys, usage metering, a terms page and a price. The real cost is sales time.
- **How we'd measure it.** Paying customers, calls per customer.

### 7. An employer-side vacancy-disclosure checker

- **Mechanism.** A free tool for employers in Ontario (and later New Jersey or California, if bills pass) that checks whether their public postings carry a vacancy statement and how long they have been open.
- **Evidence.** The law is real in Ontario (secondary sources above). Employers are a different audience and a different sales motion from job seekers. Park it until the bills move.
- **What it takes.** A page that takes a careers-site URL, lists its postings via the ATS API, and flags missing vacancy statements and long-open jobs. Needs a legal review of the wording.
- **How we'd measure it.** Checks run by employer domains; sign-ups for alerts.

### Not recommended now

- **Turning on Search for Agents for the current five pages.** It would index an empty shell. Turn it on after idea 1 or 5 ships, and watch the 2026-12-01 billing start.
- **llms.txt and extra schema for AI.** Google says they do not help its AI features; the content itself matters.
- **Chasing AI referral visits as a goal.** They are 0.32% of web traffic on average; measure agent calls instead.

## Build plans for the top three

**1. Job-age index.** Start with Greenhouse only, because its API gives `first_published` and needs no login. Write a scheduled Worker that reads a list of board slugs, stores each open job (company, title, location, posted date, last seen) in D1, and marks jobs closed when they drop off the board. Seed the slug list from a public list of a few thousand tech companies (adding companies from our history table is Dhiyaan's call); first confirm on 50 jobs that `first_published` matches our estimator; target 1,000 companies in the first pass. Generate one prerendered page per company with real numbers and a list of open jobs linking to our estimator, plus a sitemap index. Stay under Cloudflare's Free crawl limit of 500 pages a day for AI Search, or move to Workers Paid. Add Lever and Ashby next, then the other platforms we support. Check after four weeks: pages indexed, impressions, and clicks per page in Search Console. If fewer than half the pages are indexed, the pages are too thin and need more per-company content before we add more companies.

**2. Store listing.** Dhiyaan creates the Chrome Web Store developer account (one-time fee, his decision). We tighten permissions to what the extension uses, write a privacy policy page on the site, reuse the existing screenshots, and write a listing that names the problem plainly ("see when a job was really posted"). Submit, fix review feedback, then port to Firefox Add-ons. Replace the zip on `/extension` with store buttons. Track weekly users and ratings; a reasonable first target, based on comparables, is 1,000 weekly users within three months.

**3. Agent tool.** Build a remote MCP server on Workers with two tools, `check_job_age(url)` and `check_job_ages(urls)`, that call the existing estimate and batch endpoints and return the date, age, confidence, repost flag and a one-line summary. Publish `/.well-known/api-catalog` and an MCP Server Card, and add a `/connect` page with setup steps for Claude, ChatGPT and Cursor (the competitor's page is a good checklist). Add per-IP rate limits. Submit to the ChatGPT app directory and Anthropic's connector directory. Log calls by client so we can see whether agents use it. Revisit paid access through Cloudflare's Monetization Gateway only if call volume is high.

## Sources

- Cloudflare, [Search for Agents](https://blog.cloudflare.com/search-for-agents), 2026-11-25; [Search for Agents docs](https://developers.cloudflare.com/ai-search/how-to/search-for-agents/); [AI Search limits and pricing](https://developers.cloudflare.com/ai-search/platform/limits-pricing/); [website data source](https://developers.cloudflare.com/ai-search/configuration/data-source/website/); [MCP endpoint](https://developers.cloudflare.com/ai-search/api/search/mcp/); [Markdown for Agents](https://developers.cloudflare.com/fundamentals/reference/markdown-for-agents/); [Agent Readiness](https://blog.cloudflare.com/agent-readiness/); [Monetization Gateway beta](https://blog.cloudflare.com/monetization-gateway-beta/); [crawl-to-refer ratio](https://blog.cloudflare.com/ai-search-crawl-refer-ratio-on-radar)
- Greenhouse, [Job Board API](https://docs.greenhouse.io/job-board.html)
- ResumeBuilder, [ghost jobs survey](https://www.resumebuilder.com/ghost-jobs/), surveyed 2026-08-27
- SeekerScore, [How long job postings live, 2026](https://www.seekerscore.com/insights/how-long-job-postings-live-2026)
- whenthisjobwasposted.com, [connect page](https://whenthisjobwasposted.com/connect)
- Chrome Web Store: [Indeed Date Reveal](https://chromewebstore.google.com/detail/indeed-date-reveal/olkkdbmdiemfkamddhglaacahonabkdl), [JobScrub](https://chromewebstore.google.com/detail/jobscrub-for-indeed-revea/kllffaphjphbkjjnmpegofkkcokbfahk), [Ghost Jobs](https://chromewebstore.google.com/detail/ghost-jobs/jhmmhjhhpibfampmkjfbiancbnbgogik)
- SE Ranking, [AI traffic study](https://seranking.com/blog/ai-traffic-study/), 2026-06-18
- OpenAI, [developers can now submit apps to ChatGPT](https://openai.com/index/developers-can-now-submit-apps-to-chatgpt/), 2025-12-17
- Job-search MCP servers: [Startup.jobs](https://startup.jobs/mcp), [Applystead listing](https://mcpservers.org/servers/applystead-com-developers)
- Ghost-job coverage (secondary): [Fox 5](https://www.fox5atlanta.com/news/ghost-jobs-greenhouse-analysis), [Moneywise](https://moneywise.com/news/top-stories/ghost-jobs-job-openings-hiring-gap), [MyPerfectResume](https://www.myperfectresume.com/career-center/careers/basics/ghost-job-economy), [Fortune](https://fortune.com/2026/03/20/job-seekers-arent-imagining-things-candidates-ghosted-by-employers-hit-three-year-high/)
- Ghost-job law (secondary): [Bloomberg Law](https://news.bloomberglaw.com/states-of-play/state-job-ad-bills-shift-from-pay-ranges-to-ghost-jobs-ai-use), [SHRM](https://www.shrm.org/topics-tools/news/talent-acquisition/new-york-law-ghost-job-postings), [Employment Hero](https://employmenthero.com/en-ca/news/ontario-anti-ghosting/)
- Google AI search guidance (secondary): [Search Engine Journal](https://www.searchenginejournal.com/googles-new-ai-search-guide-calls-aeo-and-geo-still-seo/), [SE Roundtable](https://seroundtable.com/google-llms-txt-files-hurt-help-41512.html)
- Programmatic SEO examples (secondary): [upGrowth on Retool](https://upgrowth.in/how-retool-programmatic-seo-delivers-104-3k-monthly-organic-traffic/); auto-apply reviews: [Hiration](https://www.hiration.com/blog/ai-auto-apply-bots/)
- Internal: `docs/head-to-head-whenthisjobwasposted-2026-04-21.md`, `extension/README.md`, `site/src/pages/extension.tsx`
