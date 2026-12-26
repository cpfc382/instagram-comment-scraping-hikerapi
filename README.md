# instagram comment scraper: what works, what it really costs, and when HikerAPI is worth paying for

If you need comments from posts you do not own, want programmatic access rather than a manual export, and can accept the trade-offs of an unofficial API, **HikerAPI is one of the strongest options to test first**. It is inexpensive by request, has no required monthly subscription, covers comments alongside a much broader Instagram dataset, and gives you 100 free requests to check whether its comment output and pagination suit your job.

It is not the automatic winner for everyone. If you only need comments from your own business account, use Meta’s official Instagram API. If you refuse to rely on an API that appears to use logged-in Instagram accounts, a logged-out scraper on Apify is easier to justify. And if you need every reply thread under very large posts, verify reply coverage before committing money to any service.

I earn a commission if you sign up through my HikerAPI links. It does not change your price. The recommendation below is based on what the service actually bills for, including the parts that make its headline price look better than a real project might be.

👉 [Open HikerAPI and test it with the 100 free requests](https://hikerapi.com/p/rj3yk7q8)

## HikerAPI plans and prices

HikerAPI charges from a **prepaid balance**, not through a monthly or annual subscription. Your balance does not expire. All four plans include access to the API’s 100+ Instagram endpoints, including comments and likers, posts and Reels, profiles, stories, highlights, hashtags, locations, search, and GraphQL access.

The important detail is that the lower rates are **unlocked by reaching a balance threshold**. They are not separate monthly plans, and simply depositing money does not automatically move you to a cheaper tier. Once you select a cheaper tier after reaching its threshold, that rate stays on your account permanently, even if your balance later falls close to zero.

Prices below were checked against HikerAPI’s official pricing information on December 24, 2026.

| Plan | Price per request | Per 1,000 requests | Prepaid balance needed to unlock | Best fit and included terms | Buy or test |
| --- | ---: | ---: | ---: | --- | --- |
| Start | $0.02 | $20 | $20 | Testing and exploring the API. All 100+ endpoints are included, but each request is 20 times the Standard price. | [Start with HikerAPI’s testing tier](https://hikerapi.com/p/rj3yk7q8) |
| Standard | $0.001 | $1 | $100 | The most popular official tier. The practical starting point for regular comment collection without a large commitment. | [Choose HikerAPI Standard](https://hikerapi.com/p/rj3yk7q8) |
| Business | $0.00069 | $0.69 | $300 | For higher-volume production work; the official plan includes a 1,000,000-requests-per-day guarantee. | [Choose HikerAPI Business](https://hikerapi.com/p/rj3yk7q8) |
| Ultra | $0.0006 | $0.60 | $599 | Lowest request price and the same stated 1,000,000-requests-per-day guarantee; makes sense only after you know your real usage. | [Choose HikerAPI Ultra](https://hikerapi.com/p/rj3yk7q8) |

There are **100 free requests to start**. Use them before depositing anything. Do not deposit $300 or $599 just to unlock a nominal rate when you still do not know how many requests your comment workload consumes.

The sensible buying sequence is straightforward: spend the free allowance on real target posts, measure requests and usable comments, estimate your recurring volume, and only then fund the account. If your first paid tests are small, Standard is the rational middle tier. Start is convenient, but its $20-per-1,000-request rate can become expensive surprisingly quickly.

## Why “$1 per 1,000” does not tell you the cost of 1,000 comments

HikerAPI bills **per request, not per comment**. Those are different units.

A single comments request may return a batch of comments, but the number you receive can vary with the endpoint, cursor pagination, post, filters, and the reply data you ask for. A busy post can therefore require many requests, while a quiet post may need very few. Reply threads may also require separate calls. The only reliable way to estimate your project is to run the exact endpoint against representative posts and count requests yourself.

For budgeting, these figures show the request cost clearly, without pretending that one request equals one comment:

| Requests actually consumed | Start | Standard | Business | Ultra |
| ---: | ---: | ---: | ---: | ---: |
| 1,000 | $20 | $1 | $0.69 | $0.60 |
| 10,000 | $200 | $10 | $6.90 | $6 |
| 100,000 | $2,000 | $100 | $69 | $60 |

There are also response-level billing rules that matter if your target list contains deleted, restricted, or nonexistent content:

- A `200` response costs what that endpoint normally costs: one request for most endpoints, or two or three for a few.
- `400`, `403`, and `404` responses normally cost one request.
- `401`, `402`, `410`, `422`, `429`, and server errors are free according to HikerAPI’s official pricing FAQ.
- Your prepaid balance never expires, and the rate you unlock remains locked to your account.

This is cheaper than many per-comment platforms **if your requests return dense batches of useful comments**. It is less clearly cheaper when you burn requests on private posts, dead URLs, permission failures, or deeply paginated reply trees. Clean the URL list first. Deduplicate post IDs. Stop pagination when the next page adds nothing new. Those boring steps will often save more money than moving from Standard to Ultra.

## What HikerAPI is genuinely good at

HikerAPI comes from the team behind instagrapi, the open-source Python library built around Instagram’s private API. Its OpenAPI documentation covers profiles, posts and Reels, stories and highlights, followers and following, likers, comments, hashtags, locations, audio, and search. That breadth matters when comment collection is only one stage of the job.

Typical useful workflows include:

- pulling comments from a set of competitor posts, then checking whether commenters are credible accounts;
- combining comments with post metadata for sentiment or topic analysis;
- comparing comment text with likers or follower data, where those endpoints fit your research question;
- collecting comments repeatedly without building and maintaining your own Instagram session-management system;
- accessing the same general data through Python, JavaScript, Go, or PHP, with an MCP server available for agent-based workflows.

Independent documentation reviews describe a limit of 15 requests per second on paid plans. Treat that as an operational starting point rather than permission to run everything at maximum speed. Test smaller batches and watch for timeouts, challenge responses, and incomplete pagination.

HikerAPI’s strongest argument is not simply that it is cheap. It is that it exposes a deeper Instagram data set than most general-purpose scraping services, while keeping billing flexible and removing the recurring subscription.

## The HikerAPI drawbacks you should price into your decision

The cheap request price is only one side of the ledger.

An independent review of HikerAPI’s documentation and About page concluded that requests appear to run through a managed pool of logged-in Instagram accounts. That would explain the depth of the available endpoints, but it also means this is not a purely logged-out public-page reader. Instagram can change private API behavior, challenge accounts, or restrict access without changing HikerAPI’s price card.

The same review reported several due-diligence concerns:

- no legal entity name was published;
- its privacy policy placed it in Kazakhstan, but no full company address was published;
- Trustpilot had withheld its rating over a guideline issue and removed fake reviews;
- some error responses are billable, particularly `400`, `403`, and `404`.

These are reasons to test carefully and avoid building a business with no fallback—not reasons to invent a catastrophic story. If your work can tolerate an occasional failed target and you validate outputs in code, HikerAPI remains a serious option. If you are collecting regulated data under a strict vendor contract, need SOC 2 documentation, or cannot tolerate undocumented upstream behavior, it is not the safest default.

Before paying, also confirm three comment-specific questions with your free requests:

1. **Do you get the reply coverage you need?** A parent-comments endpoint and complete nested reply retrieval are not the same thing. Check replies explicitly rather than assuming they are included.
2. **How many comments arrive per request?** Save the request count and unique comment IDs for 10–20 representative posts.
3. **What fields survive into your output?** Check timestamps, usernames or IDs, text, like counts, parent-child relationships, and pagination cursors against what your analysis actually requires.

Those three checks tell you more than a feature list.

## HikerAPI compared with the other sensible ways to get Instagram comments

“Best Instagram comment scraper” changes depending on whether you value complete replies, no login, low setup effort, or low request prices.

| Option | Pricing or cost basis | Replies and completeness | Login and operational trade-offs | Best choice when |
| --- | --- | --- | --- | --- |
| **HikerAPI** | $20 per 1,000 requests on Start; $1 on Standard; down to $0.69 and $0.60 on higher prepaid tiers. Some unsuccessful responses still cost a request. | Broad Instagram endpoint coverage, but test comment pagination and replies on your targets. | No personal Instagram cookies in your own code. Requests appear to be backed by logged-in account infrastructure; vendor and continuity risks apply. | You want deep Instagram data, programmatic access, and very low per-request prices. |
| **Apify’s official Instagram Comments Scraper** | Pay per result: $2.60 per 1,000 on the Free plan; $2.30 per 1,000 on the $19/month Starter plan. The Free plan’s $5 platform credit covers more than 1,900 results at that rate. | Supports `includeReplies`; captures comment text, IDs, usernames, profile details, timestamps, likes, and reply structures in its documented output. Results reflect what Instagram shows to logged-out users. | Hosted on Apify, with CSV, JSON, Excel, XML, API, webhooks, and integrations. Actual yield can vary and should be test-run. | You want an easy hosted run, structured exports, and documented reply support without maintaining cookies. |
| **Parsebird’s Instagram Posts & Reels Comments Scraper on Apify** | Free-plan rate is $0.99 per 1,000 comments plus $0.005 per run start. Higher Apify plans reduce comment prices to $0.49, $0.29, or $0.19 per 1,000. Failed inputs are not charged. | Logged-out top-level comments only. No replies, reply counts, or relevance sorting. It returns newest comments first and includes like counts so you can sort yourself. | No Instagram login. Without logging in, Instagram shows only the newest comments, up to roughly 950 per post. In the vendor’s example, a post showing 10,191 comments yielded 949. | You need recent top-level comments from Reels or posts and explicitly do not need replies or full historical coverage. |
| **InstaComments CLI on GitHub** | Free and open source; your costs are machine time, maintenance, and the risk to the Instagram account behind your cookies. | Fetches parent comments and optionally all pages of replies. Supports minimum-like and maximum-comment filters, deduplication, and JSON, CSV, or TXT output. | Requires `SESSIONID`, `DS_USER_ID`, `CSRFTOKEN`, and other cookies from a logged-in session. Has retries and backoff, but cannot bypass rate limits. Cookies expire and hashes or endpoints change. | You can run Python locally, want control over replies and exports, and accept account-session maintenance. |
| **Meta’s official Instagram API** | Governed by Meta’s developer access and platform rules rather than a per-scraped-comment price card. | Designed for comment moderation on media belonging to your professional account: reading, replying to, hiding, deleting, or disabling comments, plus webhooks for comment notifications. | Requires the appropriate account and developer permissions. It is not a general license to scrape arbitrary competitors’ public posts. | The comments belong to your own business or creator account. |

Two comparisons deserve extra care.

**HikerAPI versus Apify per-result pricing is not a direct price contest.** HikerAPI’s $1 buys 1,000 requests, not 1,000 comments. Apify’s $2.30 or $2.60 buys 1,000 delivered results under its per-result model. HikerAPI may still win decisively if each response is dense and your job needs multiple related endpoints. It may lose if your project makes lots of low-yield calls.

**A no-login scraper is not secretly complete.** Parsebird’s own tests illustrate why: Instagram’s displayed comment count includes replies, while logged-out visitors see only a limited set of top-level comments. In its example, 477 displayed comments produced 437 top-level rows. That is not necessarily a bug; it is the boundary of what the logged-out source exposes. Choose it for that boundary, not despite it.

## If you build your own scraper, expect maintenance rather than a one-weekend script

DIY looks attractive because Instagram’s comment data is structured and tools such as Instaloader, Requests, and small GraphQL clients are easy to start. The expensive part comes later.

A commonly copied approach posts a `doc_id` and variables to Instagram’s GraphQL endpoint. Those query identifiers rotate as an anti-scraping measure. When a hardcoded value stops working, the failure is not always a helpful error. You can get a `429`, but you can also get a well-formed `200` response with an empty result. A monitoring pipeline that treats an empty response as “nobody commented” will silently produce bad data.

A maintained browser-based route can sometimes work anonymously at moderate volume, but `401` and `429` responses become part of normal operations as volume grows. Cookie-based tools add expiry and account-session risk. Reply pagination, cursor handling, deduplication, retries, and partial-result storage all have to work on the same night that Instagram changes something.

If you choose the open-source InstaComments route, its defensive features are genuinely useful: exponential backoff on `429` and server errors, respect for `Retry-After`, configurable delays and jitter, deduplication, and writing partial results even when an error or keyboard interruption stops the run. None of that makes scraping risk-free. Raising the delay is preferable to pretending a retry loop can defeat rate limits.

DIY makes sense when you already operate Instagram session infrastructure or when comment collection is tiny and occasional. For a recurring commercial pipeline, buying a tested API is often cheaper than maintaining one, provided you build an exit strategy.

## A practical way to test HikerAPI before spending a dollar

Use the free requests on a small but nasty sample, not on one friendly post that will make every tool look good.

Include:

- a small post where you can manually verify most visible comments;
- a large post with enough activity to test pagination;
- a post with substantial replies, if replies matter to you;
- a mix of Reel and standard post URLs;
- at least one target that fails or becomes unavailable, so you learn how errors affect output and billing.

For each run, record the number of API requests, unique comment IDs returned, duplicate rate, missing timestamps or authors, reply coverage, and elapsed time. Then compare two simple numbers: **unique usable comments per request** and **cost per 1,000 unique usable comments after failures and duplicates**.

That second number is the one to compare with per-result competitors. It also stops you from optimizing for raw comment count when half the dataset is duplicated or unusable.

Store comments with a source post ID, collection timestamp, and stable comment ID. Instagram counts and visible ordering can change between runs, so a repeated collection should be designed to upsert rather than blindly append. Keep raw responses during testing; they make it much easier to distinguish an API problem from a bug in your parser.

On privacy and legality, public does not automatically mean unregulated. Usernames and comment text can be personal data under rules such as GDPR or CCPA. Collect for a specific lawful purpose, minimize what you retain, secure the dataset, and respect deletion requests where applicable. HikerAPI’s comment tooling should not be treated as permission to collect private messages, private-account content, or unrelated personal data.

## Which one should you buy?

Choose **HikerAPI** if you want an inexpensive, programmable comments source and value access to a much deeper set of Instagram endpoints. It is particularly compelling for developers who can handle pagination, retries, data validation, and occasional upstream failures. Start with the free requests, and move to Standard only when your measurements justify it.

Choose **Apify’s official Instagram Comments Scraper** if your priority is a straightforward hosted workflow with documented reply support and downloadable spreadsheets. Choose the **logged-out Parsebird actor** only after accepting its reply and roughly 950-comment visibility limits; for recent top-level comments, its low per-result price and lack of account cookies are real advantages.

Use **Meta’s official API** for moderation on your own professional account. Use a **local cookie-based CLI** when control matters more to you than maintenance and account risk. Build your own GraphQL client only if maintaining it is genuinely part of your job.

For the broad developer use case behind most searches for an Instagram comment scraper—collect comments programmatically, mix them with other Instagram data, and pay only as you use capacity—HikerAPI is the best value candidate in this group. Its price is real; just measure it in **requests and usable comments**, not in the headline alone.

👉 [Test HikerAPI’s comment endpoints with 100 free requests](https://hikerapi.com/p/rj3yk7q8)
