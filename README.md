# Bright Data Web Unlocker: what it costs per 1,000 requests, when failed requests still get billed, and which sites to send elsewhere (plan table plus a success-rate check you can run yourself)

Bright Data Web Unlocker takes one POST request with a target URL and returns a page that is already unblocked, either raw HTML or a JSON envelope. Proxy selection, browser fingerprints, CAPTCHA solving and retries all happen on Bright Data's side, and the official documentation puts the success rate at 98% at $1.50 per 1,000 requests on pay as you go. You are charged for successful requests only.

Two conditions decide whether that rate applies to your project. If you switch on the Custom Web Unlocker features, billing moves to 100% of requests, failures included. And three job types sit outside the product entirely: social account management, browser automation through Puppeteer, Playwright, AdsPower or Multilogin, and search engine result pages.

> **Quick verdict.** Default mode, public pages behind anti-bot protection, no browser interaction: Web Unlocker is the cheapest of Bright Data's scraping APIs per successful page, and pay as you go covers most teams below roughly 333,000 requests a month. Need to click, scroll or fill forms? That is Browser API. Need Google or Bing results? That is SERP API, which returns parsed results instead of raw HTML. 👉 [See current Web Unlocker plans and per-request rates](https://get.brightdata.com/1i6720kvc3fm)

## What one request actually does

The recommended access method is a single REST call to `https://api.brightdata.com/request`. The body carries three things: your `zone` name, the `url` you want, and a `format` value of `"raw"` for the untouched response or `"json"` for a JSON envelope.

bash
curl -H "Content-Type: application/json" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -d '{"zone":"YOUR_ZONE_NAME","url":"https://example.com","format":"raw"}' \
  https://api.brightdata.com/request


The alternative is native proxy access, where requests go through `brd.superproxy.io:22225` with a username built from your customer ID and zone name. Bright Data says both methods return identical results; the direct API is the one it recommends, and the one that gives you `format` control.

Between your call and the response, four things happen: the service picks a proxy network for that specific site, sets headers and fingerprints to look like real browser traffic, solves CAPTCHAs and anti-bot challenges, then retries with different configurations until the request lands. You get page content back, not a browser session. There is no way to click a button, scroll a list, or wait for a user action mid-request.

Zone names are permanent. Bright Data states plainly that a zone name cannot be changed after creation, so name it after the project, not after today's test.

## All Web Unlocker plans compared

Bright Data prices Web Unlocker per request, in USD, with a free monthly allowance that is shared across Web Unlocker, SERP API, Web Scraper API and Scraper Studio. The table below reflects the published list rates; Bright Data bills in USD and states on its pricing page that any local-currency figure is an indicative estimate only, with exchange-rate differences absorbed by the customer.

| Plan | Requests included | Rate past the included volume | Price and billing | Start here |
| --- | --- | --- | --- | --- |
| Free | 5,000 per month, shared across the four scraping APIs; 1,000 requests/minute | n/a | $0, no card required; credits reset on the 1st and do not roll over | [Open a free Web Unlocker account](https://get.brightdata.com/1i6720kvc3fm) |
| Pay as you go | None; prepaid balance | $1.50 per 1,000 | No commitment, monthly spend limits, unlimited concurrency as listed | [Start pay as you go at $1.50 per 1,000](https://get.brightdata.com/1i6720kvc3fm) |
| Scale $499 | 383,000 per month | $1.30 per 1,000 | $499/month, cancel anytime | [Compare the $499 Scale plan](https://get.brightdata.com/1i6720kvc3fm) |
| Scale $999 | 908,000 per month | $1.10 per 1,000 | $999/month, cancel anytime | [Compare the $999 Scale plan](https://get.brightdata.com/1i6720kvc3fm) |
| Scale $1,999 | 2,000,000 per month | $1.00 per 1,000 | $1,999/month, cancel anytime | [Compare the $1,999 Scale plan](https://get.brightdata.com/1i6720kvc3fm) |
| Enterprise | Custom volume | Custom | Quoted, with account manager and priority support | [Ask for Enterprise pricing](https://get.brightdata.com/1i6720kvc3fm) |

The commonly quoted crossover is 333,000 requests a month: below that, pay as you go is cheaper than the $499 plan ($499 ÷ $1.50 per 1,000 ≈ 332,700 requests). Most write-ups stop there, which leaves the wrong impression that the $499 plan is the answer for everything above that line.

Run the arithmetic across the tiers and each plan has its own crossover. Above roughly 768,000 requests a month, the $999 plan costs less than staying on the $499 plan and paying $1.30 overage. Above roughly 1.8 million, the $1,999 plan wins on the same comparison. At 100,000 pages a month you are looking at $150 on pay as you go, and the whole Scale ladder is irrelevant.

Interpolation note: these are list rates as published, and the binding source is Bright Data's own pricing page. Rates for premium domains and any negotiated discount are quoted separately and will not match the numbers above.

## The billing rule that changes when you touch Custom mode

Default Web Unlocker billing charges successful requests only. Bright Data repeats this in the docs and in the FAQ: you are charged only for successful requests to your target domain, same as SERP API. A run of 502s costs nothing.

That rule has a documented exception, buried in the features page rather than the product page. Enable **Custom Headers & Cookies** or **Manual 'expect' elements** and you are billed for 100% of requests, successful and failed. Bright Data's stated reason is that once you control part of the request, it no longer takes full responsibility for the unlocking process and its performance.

So the question to ask before enabling either feature is not "does this improve my results" but "can I absorb paying for failures". A custom cookie that lifts your success rate from 60% to 90% might still be a worse deal than the default mode if the failures are the expensive part.

Where to watch the meter: in the control panel under My APIs, the **Requests** column is the basis for per-request (CPM) billing. The **Traffic** column shows bandwidth and is informational. Teams that assume traffic drives the bill tend to misread their own usage.

The Premium Domains toggle is a separate mechanism. Enable it and Bright Data charges a premium rate for requests to domains it classifies as harder to unblock, with the premium visible in the "Estimated cost" area of the zone. Requests to every other domain stay on the default tier. It is a per-domain surcharge, not a blanket price increase across your account.

## Sites that cost more, and jobs this product cannot do

Premium Domains is Bright Data's tiered classification of sites that "are more challenging to unblock than others and require additional Web Unlocker API resources". The premium list is not published as a browsable catalogue; the rate for a given domain shows up inside your zone's cost estimate, so the practical check is to create the zone, add the target domain, and read the estimated cost before you commit volume.

Then there is the harder set of limits. Bright Data names three categories it will not serve, and each has a designated alternative:

- **Social network account management.** Facebook, TikTok, Instagram, X (Twitter), LinkedIn, YouTube, Reddit, Pinterest, Snapchat and Discord account work is explicitly out of scope. This is not a scraping restriction; it is a product boundary.
- **Browser automation and third-party browser tools.** AdsPower, Puppeteer, Playwright and Multilogin are named directly. If your workflow needs scripted clicks, scrolling or form filling, the answer is Browser API (Scraping Browser), which bills per GB rather than per request.
- **Search engines.** Google, Bing and other SERPs belong to SERP API, which returns parsed results rather than a page you have to parse yourself.

There is a fourth limit that catches people mid-integration. In native proxy mode, Web Unlocker manages all headers and cookies itself, and Bright Data states that headers you attach to the request "will be disregarded". If your target needs a specific `Accept-Language` or an auth cookie, you cannot get there through the proxy path. You need Custom Web Unlocker, which means accepting the 100%-billing rule described above.

## Check the success rate yourself before you architect around 98%

The 98% figure is a documented average, not a promise for your domain. Bright Data exposes a success rate endpoint that returns two numbers for your own traffic: the success rate as a value between 0 and 1, and `time_p90`, the 90th percentile response time in milliseconds. The default window is the past 7 days, and the call needs your API key.

Parameters worth knowing:

- `{domain}` in the path accepts a single domain (`example.com`), a prefix wildcard (`example.*`), or a subdomain wildcard (`*.example.com`).
- `from_datetime` and `to_datetime` accept ISO 8601 UTC dates or date-times; a bare date means midnight UTC, so `2026-10-19` covers everything up to the end of October 18.
- `url_pattern` filters to URLs containing a string, case-insensitive.

A `time_p90` of `3347.98` means 90% of your requests to that domain completed within about 3.3 seconds. No matching requests returns HTTP 200 with an empty object, which is easy to mistake for a broken endpoint.

Set your client timeout above `time_p90`. Bright Data recommends exactly this, and it is the single most useful thing to do with the endpoint: a 3-second timeout against a domain whose p90 is 3.3 seconds will abort requests that were about to succeed, and in Custom mode you pay for those aborted attempts.

The same data answers a second question. If requests carrying your custom cookies show a success rate below the domain average, the cookies are the problem, not the proxy pool.

## Three configuration traps

**`render` is expensive in time.** Adding the `render` parameter forces browser rendering of JavaScript. Bright Data's own guidance is that it causes a significant increase in response time and should be used only when needed, and scarcely. Most pages that look JavaScript-heavy still return usable HTML from a plain request; try default mode first.

**502 is the error you will actually see.** Bright Data calls 502 the most common error for Web Unlocker users, with the descriptive detail in the `x-luminati-error-code` response header. A 429 is rarer and usually means auto-throttling triggered by a low success rate; if the response carries `sr_rate_limit`, the fix is a support ticket, not a retry loop. 407 means your zone password or zone name is wrong, 401 means the API key is missing or not sent as a Bearer token, and 503 means the browser check failed or did not finish.

**Debug headers tell you what you were billed for.** Add `x-brd-debug` and the response includes `billed` (true or false per request), `peer_ip` and `peer_country` (verify your rotation and geo-targeting actually worked), `render`, `captcha_solved`, `captcha_type`, `bytes_up`/`bytes_down`, and `req_id` for support tickets. When a request looks successful but the invoice disagrees, `billed` settles it.

## What it handles without configuration

Bright Data maintains solver coverage for a long list of anti-bot systems, including Akamai Bot Manager, Cloudflare Turnstile, DataDome, PerimeterX, Kasada, Imperva, Shape Security, AWS WAF CAPTCHA, reCAPTCHA v2 and v3, hCaptcha, GeeTest, Arkose Labs and a set of smaller puzzle and image CAPTCHA types. hCaptcha and reCAPTCHA v3 solving are on by default with no setup. For Akamai, Bright Data describes the approach as browser fingerprint emulation, IP rotation, TLS fingerprint management and behavioural mimicry across network, protocol, browser and OS layers, and states no additional configuration is required on your side.

CAPTCHA solving can be turned off. With it disabled you still get proxy selection, header customisation and fingerprinting; you simply handle challenges yourself. That option exists for teams with a policy reason to do so, not as a cost saving.

Output formats beyond HTML and JSON: Markdown (`data_format: 'markdown'` on the API, or the `x-unblock-data-format: markdown` header in proxy mode) for feeding text into a model, and `screenshot` for a PNG, useful when you need to see what the page actually rendered.

## FAQ

**Do failed requests cost money?** No in default mode. Yes if Custom Headers & Cookies or Manual expect elements are enabled, where 100% of requests are billed.

**Can it click, scroll or fill a form?** No. It returns the content of a single request. Use Browser API for scripted interaction.

**Can it scrape Google results?** No. SERP API is the product for search result pages.

**Can I run multiple social accounts through it?** No. Account management on the named social platforms is explicitly excluded.

**How do I get Markdown instead of HTML?** Set `data_format: 'markdown'` in the API body, or send `x-unblock-data-format: markdown` in proxy mode.

**Is there a free trial?** There is a free tier of 5,000 requests a month shared across the scraping APIs, plus a $5 credit when you add a payment method for the first time. Bright Data states the card is for verification and nothing is charged at that point.

**Why does my custom header disappear?** Native proxy mode discards attached headers by design. Custom mode is the only path that carries them, and it changes the billing rule.

## How to decide

Public pages, anti-bot protection, no interaction: stay in default mode and buy by volume. Under 333,000 requests a month, pay as you go at $1.50 per 1,000 is the cheapest option and needs no commitment. Between roughly 333,000 and 768,000, the $499 Scale plan. Above 768,000, run the tier arithmetic before defaulting to the middle plan, because the $999 and $1,999 tiers each take over at a volume most comparison articles never calculate.

You genuinely need your own cookies or headers: accept that every request is billed and size your budget on attempts rather than successes, or reduce attempt volume by targeting fewer, better-understood URLs. You need clicks and scrolls: Browser API, billed per GB. You need search results: SERP API.

Two checks before you pay. First, create the zone with your real target domains and read the Estimated cost line, since premium classification is only visible there. Second, pull the success rate endpoint for those domains and set client timeouts above `time_p90`, so the 98% average has a chance to apply to your traffic.

👉 [Start with the free 5,000 requests or pick a plan on Bright Data's Web Unlocker page](https://get.brightdata.com/1i6720kvc3fm)
