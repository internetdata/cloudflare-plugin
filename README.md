# [<img src="https://s3.internetdata.io/internetdata-public/brand/mark.svg" alt="InternetData" height="28"/>](https://internetdata.io/?utm_source=readme&utm_medium=referral&utm_campaign=cloudflare-plugin) InternetData Cloudflare Worker

[![release](https://img.shields.io/github/v/release/internetdata/cloudflare-plugin)](CHANGELOG.md)
[![license](https://img.shields.io/github/license/internetdata/cloudflare-plugin)](LICENSE)

The official [InternetData](https://internetdata.io/?utm_source=readme&utm_medium=referral&utm_campaign=cloudflare-plugin) Worker for Cloudflare passes each visitor's IP data to your site from Cloudflare's edge, on any plan, and can block or challenge visitors by country, network and privacy signals.

Cloudflare already tells your site where a visitor is. This Worker adds who is behind the address, from InternetData's data: the company and the type of network it belongs to, and whether it's a VPN, proxy, Tor or hosting address, which Cloudflare keeps for its Enterprise plan. It works in front of any site behind Cloudflare, whatever runs it.

![The Worker deployed with the Deploy to Cloudflare button and a rule allowing the US alone, routed in front of example.com, then a visitor on a VPN in the Netherlands refused and let in from a US home address](https://raw.githubusercontent.com/internetdata/cloudflare-plugin/main/assets/demo.gif)

## Getting Started

[![Deploy to Cloudflare](https://deploy.workers.cloudflare.com/button)](https://deploy.workers.cloudflare.com/?url=https://github.com/internetdata/cloudflare-plugin)

1. Create an API key in the [InternetData console](https://app.internetdata.io/?utm_source=readme&utm_medium=referral&utm_campaign=cloudflare-plugin). An account is free, and so is the plan it starts on.
2. Click **Deploy to Cloudflare** above. Cloudflare copies this repository into your GitHub or GitLab account, asks for your API key, and deploys the Worker.
3. Open the Worker's `workers.dev` address, which the deploy shows. The page there says whether your key works and what the Worker makes of your own connection.
4. Put the Worker in front of your site. In the Cloudflare dashboard, open **Workers & Pages**, select **internetdata**, then **Settings** > **Domains & Routes** > **Add** > **Route**. Pick your zone, enter `example.com/*` with your own domain, and select **Add route**; a site on subdomains too takes a second route, `*.example.com/*`. The Worker sees only traffic whose DNS record is proxied through Cloudflare, the orange cloud.
5. Set each route to **Fail open**, so your site still loads as if the Worker weren't there if your account ever runs past the Workers free plan's 100,000 requests a day.

From then on every request on the route reaches your site with the visitor's data in the `X-InternetData` header. Out of the box the Worker refuses no one: set `BLOCK`, `BLOCK_COUNTRIES` or `ALLOW_COUNTRIES` to act on visitors.

## The data at your site

With `FORWARD` on, every request the Worker checks reaches your site with the answer in the `X-InternetData` header, as JSON. The Worker deletes any copy of the header a visitor sends, so your site can trust it.

```json
{"ip":"185.65.134.1","matched":false,"signals":[],"result":{"ip":"185.65.134.1","location":{"country":"NL","city":"Amsterdam"},"asn":{"asn":39351,"name":"31173 Services AB","type":"isp"},"company":{"name":"31173 Services Netherlands","type":"business"},"is_vpn":true}}
```

`result` is the API's answer as served, with the fields your plan includes. `matched` says whether the visitor matched your rules, which with `ACTION` set to `log` is all that happened, and `signals` names what matched. `challenge` is `passed` once the visitor passed the Turnstile check, `exempt` is `verified-bot` for a crawler let through, and `error` says why a lookup failed. A request the Worker didn't check, such as one to an allowed path, carries no header.

```php
$visitor = json_decode($_SERVER['HTTP_X_INTERNETDATA'] ?? 'null', true);
$country = $visitor['result']['location']['country'] ?? null;
$network = $visitor['result']['asn']['type'] ?? null;
```

## Settings

Every setting has a default, so the deploy asks only for your API key. To change one, add it as a variable of type **Text** under **Workers & Pages** > **internetdata** > **Settings** > **Variables and Secrets**. `wrangler.jsonc` sets `keep_vars`, so later deploys from your copy keep it. You can also set it under `vars` in `wrangler.jsonc` in your copy of the repository and push, since Cloudflare deploys every push. For routes: while `wrangler.jsonc` names no `routes`, a deploy leaves the ones you added in the dashboard as they are, and once it names some, each deploy sets exactly those.

| Variable | Default | What it does |
| --- | --- | --- |
| `BLOCK` | | What the Worker acts on, from the signals below, comma-separated |
| `BLOCK_COUNTRIES` | | Countries whose visitors the Worker acts on, as two-letter codes, such as `CU, IR, KP` |
| `ALLOW_COUNTRIES` | | The only countries whose visitors the Worker lets through untouched; set this or `BLOCK_COUNTRIES` |
| `ACTION` | `block` | `block` refuses a visitor who matches, `challenge` asks them for a Turnstile check, and `log` lets them through marked |
| `PROXY_MIN_HITS` | `1` | How many times an address must have been seen in a residential, mobile or datacenter proxy pool before those signals count |
| `ALLOW_IPS` | | Addresses and ranges never checked, such as `203.0.113.7, 2001:db8::/32` |
| `ALLOW_PATHS` | | Skip lookups for paths starting with one of these prefixes, such as `/webhooks/, /assets/, /robots.txt`. A path that can lead outside the prefix, or a request with `X-Original-URL`, `X-Rewrite-URL`, `X-Script-Name`, `SCRIPT_NAME` or `PATH_INFO`, still gets checked unless the address is in `ALLOW_IPS` |
| `BLOCK_MESSAGE` | | The sentence a refused visitor reads, in place of one naming what was found |
| `TURNSTILE_SITE_KEY` | | Your Turnstile widget's site key, for `challenge` |
| `FAIL_CLOSED` | `false` | `true` refuses visitors while the API can't be reached. Search engines still get in from the addresses they publish |
| `FORWARD` | `true` | Whether each answer reaches your site in the `X-InternetData` header |
| `TIMEOUT_MS` | `2500` | How long a lookup may hold a request before the Worker gives up on it |
| `CACHE_TTL` | `3600` | How long an answer is kept, in seconds |

Your API key is the secret `INTERNETDATA_API_KEY`. The deploy asks for it, and you can change it under **Settings** > **Variables and Secrets** in the dashboard, or with `npx wrangler secret put INTERNETDATA_API_KEY`.

## Signals and countries

| Signal | Matches | Plan |
| --- | --- | --- |
| `tor` | Any Tor node | Every plan |
| `relay` | iCloud Private Relay and company web gateways, mostly ordinary people | Every plan |
| `hosting` | Servers at hosting and cloud providers, where bots and scripts run | A paid plan |
| `smtp` | Addresses that run a mail server, which home and mobile connections can't | A paid plan that includes it |
| `vpn` | Commercial and self-hosted VPN servers | A paid plan |
| `pubproxy` | Open proxies anyone can connect through | A paid plan that includes it |
| `resproxy` | Home connections rented out as proxies | A paid plan that includes it |
| `mobproxy` | Phone connections rented out as proxies, whose addresses carriers share with ordinary customers | A paid plan that includes it |
| `dcproxy` | Proxies running in datacenters | A paid plan that includes it |
| `ispproxy` | Proxies running in datacenters on address space an internet service provider registers or announces, which look like home connections to a lookup that reads only the network | A paid plan that includes it |
| `spoofed` | A client whose `User-Agent` names a crawler, such as Googlebot, from an address that crawler doesn't use | A paid plan that includes it |

A visitor from a country `BLOCK_COUNTRIES` names, or one `ALLOW_COUNTRIES` leaves out, matches `country`, on every plan. A visitor whose country isn't known matches neither list.

An answer from the [free plan](https://internetdata.io/pricing?utm_source=readme&utm_medium=referral&utm_campaign=cloudflare-plugin), with a free key or without one, lacks the signals the table lists under a paid plan, so those never match, and the Worker logs that once. The pricing page says which plan answers what. A privacy relay never matches `hosting` or a proxy signal, though many of its addresses are both: `relay` alone decides about the people on it.

**Search engines' crawlers are never refused.** Google, Bing, Apple and DuckDuckGo publish the addresses their crawlers use, and those pass whatever they matched, on every plan. So does any other bot whose operator vouches for its address, on a paid plan that includes it. Without one, your country lists and `hosting` can refuse such a bot.

**`spoofed` catches a forged crawler**, a scraper that calls itself Googlebot to get past rules that let crawlers in. It's off unless `BLOCK` names it. While it's on, a lookup also sends the visitor's `User-Agent` when it names a crawler, never a browser's. An address is looked up with at most four crawler agents an hour, or while its answers are cached when `CACHE_TTL` is longer, and a crawler it claims past those is judged spoofed if one before it was. So is one that calls itself Googlebot, Bingbot, Applebot or DuckDuckBot from any address their owners don't publish, or that a `User-Agent` names past its first 1,024 bytes.

## Challenge instead of block

A Turnstile check lets a person in after proving they're a person, and stops scripts.

1. In the Cloudflare dashboard, open **Turnstile** > **Add widget**, name it, add your site's hostname, and keep the **Managed** mode.
2. Set `TURNSTILE_SITE_KEY` to the widget's site key and `ACTION` to `challenge`, as [Settings](#settings) says.
3. Add the widget's secret key as the secret `TURNSTILE_SECRET_KEY`, under **Settings** > **Variables and Secrets** or with `npx wrangler secret put TURNSTILE_SECRET_KEY`.

A visitor who matches then sees the check. Passing it sets a cookie that lets that visitor's address through for 24 hours. A request that isn't a page load, such as an API call, is refused with `403` until then. The pass is for one hostname: if your pages load files from another one the Worker runs on, such as `static.example.com`, give that hostname a route with no Worker, or those files stay refused.

## Costs and failures

The Worker looks each address up at most once an hour in each Cloudflare data center, and every copy of the Worker there shares the answer. A page's images, scripts and styles are checked with it, on the answer already kept for that visitor, unless `CACHE_TTL` is `0`. Only what you allow skips the lookup and, with `ACTION` set to `challenge`, a browser's CORS preflights, which can't carry the cookie of a passed check. Your site's answer to one goes back without its body. List a folder of files in `ALLOW_PATHS` if nothing in it needs checking. Every request on the route counts against your Workers plan. To keep a path off the Worker altogether, such as `example.com/assets/*`, add a route for it with no Worker: the most specific route wins.

A path that looks allowed is checked anyway when a server could read it as another one: many take `/webhooks/..%2Fadmin` for `/admin`.

If the API doesn't answer within `TIMEOUT_MS`, or answers with an error, the visitor is let through and the header says why, unless `FAIL_CLOSED` is `true`. So is a lookup past your organization's quota, which the Worker also logs as an error, once a minute at most. It's the same with an API key we refuse, and the Worker's logs say so. An address whose lookup failed isn't asked about again for ten seconds, so a page's files don't each wait. A setting that's wrong stops the Worker checking anyone until it's fixed, and the page at its `workers.dev` address names the setting. Each refusal, challenge and logged match is a line in the Worker's logs, under **Workers & Pages** > **internetdata** > **Logs**.

## Updating

Your copy of the repository doesn't follow this one, and shares none of its history. The first time you take a newer release, mark the release your copy was made from, then merge and push:

```bash
git remote add upstream https://github.com/internetdata/cloudflare-plugin.git
git fetch upstream
git merge -s ours --allow-unrelated-histories -m "Track internetdata/cloudflare-plugin" "v$(node -p "require('./package.json').version")"
git merge --no-edit upstream/main
git push
```

After that, `git fetch upstream`, `git merge --no-edit upstream/main` and `git push` take each release. Your Worker's name and anything you changed stay as they are.

## Deploying without the button

```bash
git clone https://github.com/internetdata/cloudflare-plugin.git internetdata-cloudflare
cd internetdata-cloudflare
npm install
npx wrangler secret put INTERNETDATA_API_KEY
npx wrangler deploy
```

Then add the route as in steps 4 and 5, or uncomment `routes` in `wrangler.jsonc` before you deploy. `npm test` runs the Worker in Cloudflare's own runtime, and `npm run dev` serves it locally, where it shows the same page as on `workers.dev`.

## What it sends

The Worker calls the InternetData API at `https://api.internetdata.io` with your API key and the visitor's IP address, at most once an hour per address in each Cloudflare data center. With `BLOCK` naming `spoofed`, it sends the visitor's `User-Agent` too when it names a crawler, for up to four such agents an hour per address. With `ACTION` set to `challenge`, it sends a Turnstile token and the visitor's address to Cloudflare's Turnstile service when a visitor submits the check.

## Other Libraries

There are official InternetData client libraries available for many languages including PHP, Python, Go, Java, and Ruby. See our GitHub at https://github.com/internetdata for more.

## About InternetData

Geolocation, anonymity, ownership, network, service and domain data for any IP address, AS or domain, by API or as databases you download.

[<picture><source media="(prefers-color-scheme: dark)" srcset="https://s3.internetdata.io/internetdata-public/brand/logo-dark.svg"><img src="https://s3.internetdata.io/internetdata-public/brand/logo.svg" alt="InternetData" height="40"/></picture>](https://internetdata.io/?utm_source=readme&utm_medium=referral&utm_campaign=cloudflare-plugin)

## License

This project is licensed under the [MIT License](LICENSE).
