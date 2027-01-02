# Changelog

What each release changed for you, newest first. Each line is a commit's summary, linked to its full description and diff.

## 1.4.20 - 2027-01-02

### Fixes

- With `spoofed` in `BLOCK`, go on refusing a forged crawler once the record that another copy of the Worker kept of it is over ([`1fb2d71`](https://github.com/internetdata/cloudflare-plugin/commit/1fb2d712d17a9de3afa3514529215c72a1ff944f))
- Check the visitor at more spellings of a path out of `/assets`, such as `/assets/img..%E9/admin` and `/assets/img..%00x` ([`fb7d68a`](https://github.com/internetdata/cloudflare-plugin/commit/fb7d68a636b2ebbf824ba9f7963cfa3f5a7ac1ad))

## 1.4.19 - 2027-01-02

### Fixes

- Check the visitor at a path such as `/assets../admin` when `/assets` is allowed. A server that puts a folder in the prefix's place could open a folder beside it with no check ([`5684e3c`](https://github.com/internetdata/cloudflare-plugin/commit/5684e3c4adcf8a815d76ce6ffb05e80a72dda3c3), [`cdde4c9`](https://github.com/internetdata/cloudflare-plugin/commit/cdde4c9acd93a923dded15d9e51965658639704b))
- After an allowed prefix that ends in a dot, check the visitor where a server could stop reading the path behind a space or a stray byte too ([`5684e3c`](https://github.com/internetdata/cloudflare-plugin/commit/5684e3c4adcf8a815d76ce6ffb05e80a72dda3c3))
- With `spoofed` in `BLOCK`, let an honest crawler back in once the record of a forged one on its address is over ([`b5a5bde`](https://github.com/internetdata/cloudflare-plugin/commit/b5a5bde9c085fdc00baf5451f69bbaf9a4aaef9b))

## 1.4.18 - 2027-01-01

### Fixes

- Check the visitor when an allowed prefix ends in a dot and the server can stop reading the path there. File names that start with a dot and a space still match. ([`2e6a596`](https://github.com/internetdata/cloudflare-plugin/commit/2e6a59687872cd4f6829bfc64fb74f91a0cfe93c))

## 1.4.17 - 2027-01-01

### Fixes

- Check the visitor when a request for an allowed path carries a header that names a prefix, such as `X-Script-Name`, which some apps take off the path. An address you allowed still gets through ([`f5153bb`](https://github.com/internetdata/cloudflare-plugin/commit/f5153bb921d90fd9cb08231eee56add14bb8ce7f))

## 1.4.16 - 2026-12-31

### Fixes

- Check the visitor when a header can send a request for an allowed path to a different page. An address you allowed still gets through ([`bdbe923`](https://github.com/internetdata/cloudflare-plugin/commit/bdbe923047514d095cbf99bd3452977458362dfe))
- Check more paths that can leave an allowed directory and leave file names with a dot beside an emoji alone ([`bdbe923`](https://github.com/internetdata/cloudflare-plugin/commit/bdbe923047514d095cbf99bd3452977458362dfe))

## 1.4.15 - 2026-12-31

### Fixes

- Look up more paths that can step out of `ALLOW_PATHS`, such as `/webhooks/.%C2.%E9admin` and `/webhooks/%c0%ae%c0%ae%c0%c0admin` ([`cb8d262`](https://github.com/internetdata/cloudflare-plugin/commit/cb8d262b7a5e755029c64d55e3988bfd4aafce3d), [`6d9b930`](https://github.com/internetdata/cloudflare-plugin/commit/6d9b930f22e993a29e8010de46713686e7e1a8aa))
- Leave names such as `%8A.%8A.%8Akoda.pdf` alone under `ALLOW_PATHS`, where every initial is an accent in an old encoding ([`cb8d262`](https://github.com/internetdata/cloudflare-plugin/commit/cb8d262b7a5e755029c64d55e3988bfd4aafce3d))

## 1.4.14 - 2026-12-30

### Fixes

- Check a visitor whose path under `ALLOW_PATHS` is more than some 100,000 characters long. The check failed on one, so whoever sent it got in ([`4265478`](https://github.com/internetdata/cloudflare-plugin/commit/426547882b3713c9e079acb8a8a1295a98064bda))
- Look up more paths that can step out of `ALLOW_PATHS`, such as `/webhooks/%u00c0%ud841%u00ae%u00c0%ud841%u00ae/admin`, and `/files/..%00x` where the allowed path is `/files/.` ([`4265478`](https://github.com/internetdata/cloudflare-plugin/commit/426547882b3713c9e079acb8a8a1295a98064bda), [`346c453`](https://github.com/internetdata/cloudflare-plugin/commit/346c453aa5eafb94dab978c934c41601743787d2))
- Leave names such as `%C9.%C9.%C9tude.pdf` alone under `ALLOW_PATHS`, where every initial is an accent in an old encoding ([`4265478`](https://github.com/internetdata/cloudflare-plugin/commit/426547882b3713c9e079acb8a8a1295a98064bda))
- Stop saying to write the `@` in an `INTERNETDATA_BASE_URL` as `%40`. Where a password holds a slash, that sent your key to another host ([`4265478`](https://github.com/internetdata/cloudflare-plugin/commit/426547882b3713c9e079acb8a8a1295a98064bda))
- Take the InternetData library's 3.11.0, which recognizes more crawlers. It refuses every `INTERNETDATA_BASE_URL` with an `@` past its host, so one with an `@` in its path is a wrong setting now ([`4265478`](https://github.com/internetdata/cloudflare-plugin/commit/426547882b3713c9e079acb8a8a1295a98064bda))

## 1.4.13 - 2026-12-29

### Fixes

- Read any path under `ALLOW_PATHS` in milliseconds. One request with a crafted path could keep the Worker busy until the platform stopped it ([`d8841d3`](https://github.com/internetdata/cloudflare-plugin/commit/d8841d3b6cf5ae40455eb493e078799397ac8429), [`701b52e`](https://github.com/internetdata/cloudflare-plugin/commit/701b52e2ef7b79cf23a685b7b6348c5b07fb7fc9))
- Leave long ordinary paths alone under `ALLOW_PATHS`. One past 4096 characters was looked up, such as a signed token, and its visitor could be refused ([`d8841d3`](https://github.com/internetdata/cloudflare-plugin/commit/d8841d3b6cf5ae40455eb493e078799397ac8429), [`701b52e`](https://github.com/internetdata/cloudflare-plugin/commit/701b52e2ef7b79cf23a685b7b6348c5b07fb7fc9))
- Look up more paths that can step out of `ALLOW_PATHS`, such as `/webhooks/%c0%c0%ae%c0%c0%ae/admin` ([`d8841d3`](https://github.com/internetdata/cloudflare-plugin/commit/d8841d3b6cf5ae40455eb493e078799397ac8429), [`701b52e`](https://github.com/internetdata/cloudflare-plugin/commit/701b52e2ef7b79cf23a685b7b6348c5b07fb7fc9))
- Take an `INTERNETDATA_BASE_URL` with an `@` in its path wherever the InternetData library takes it. 1.4.12 called every one a wrong setting, and then checked nobody ([`701b52e`](https://github.com/internetdata/cloudflare-plugin/commit/701b52e2ef7b79cf23a685b7b6348c5b07fb7fc9))

## 1.4.12 - 2026-12-29

### Fixes

- Leave ordinary file names alone under `ALLOW_PATHS`. One with a full-width sign, a percent sign or an accent in an old encoding, such as `50％.pdf`, was looked up, and its visitor could be refused ([`fbcd796`](https://github.com/internetdata/cloudflare-plugin/commit/fbcd796059d99fc2dc9fc935d3f1d1ba00e7457a), [`ab97f92`](https://github.com/internetdata/cloudflare-plugin/commit/ab97f922897945e22c94fb23ac38f01b925185db))
- Look up more paths that can step out of `ALLOW_PATHS`, such as `/webhooks/%ef%b8%b0/admin`, and any that is too long or too tangled to read through ([`fbcd796`](https://github.com/internetdata/cloudflare-plugin/commit/fbcd796059d99fc2dc9fc935d3f1d1ba00e7457a), [`ab97f92`](https://github.com/internetdata/cloudflare-plugin/commit/ab97f922897945e22c94fb23ac38f01b925185db))
- Name an `INTERNETDATA_BASE_URL` with an `@` in its path as a wrong setting. The InternetData library refuses one from this version on, and every visitor would have been let through ([`ab97f92`](https://github.com/internetdata/cloudflare-plugin/commit/ab97f922897945e22c94fb23ac38f01b925185db))
- Take the InternetData library's 3.10.1, which recognizes three more crawlers ([`fbcd796`](https://github.com/internetdata/cloudflare-plugin/commit/fbcd796059d99fc2dc9fc935d3f1d1ba00e7457a))

## 1.4.11 - 2026-12-28

### Fixes

- Look up more paths that can step out of `ALLOW_PATHS`: ones with a dot or slash encoded twice in part (`/webhooks/..%e0%2580%25afadmin`), in broken UTF-8, or written as a look-alike such as the full-width dot. A visitor you refuse could get in with one on a server that still takes it for one ([`2a1cfe5`](https://github.com/internetdata/cloudflare-plugin/commit/2a1cfe565138b327324a35ce58091152689187f0), [`4d86d53`](https://github.com/internetdata/cloudflare-plugin/commit/4d86d538d9862ecb65374a70959a5cb64e2d49ba))

## 1.4.10 - 2026-12-28

### Fixes

- Take the InternetData library's 3.10.0: with `spoofed` in `BLOCK`, a forged copy of five more crawlers is refused ([`580debf`](https://github.com/internetdata/cloudflare-plugin/commit/580debff69a1ee0d6b0a43367898225651a8160a))

## 1.4.9 - 2026-12-28

### Fixes

- Check every path that can step out of `ALLOW_PATHS`, whatever is written between or in place of its dots. `/webhooks/..%20x`, `/webhooks/%2%00e%2%00e%00x` and `/webhooks/%c0%ae%c0%ae/admin` got past, so a visitor you refuse could get in that way ([`3526e59`](https://github.com/internetdata/cloudflare-plugin/commit/3526e59ed612ae5334a599ba8d54f80983e90e28), [`b101b02`](https://github.com/internetdata/cloudflare-plugin/commit/b101b020e97c457260ad7fa510859f79e257089a))
- With `spoofed` in `BLOCK`, go on refusing a forged crawler, and letting an honest one in, while Cloudflare's cache is slow or stops answering. What it had said counted for one request ([`3526e59`](https://github.com/internetdata/cloudflare-plugin/commit/3526e59ed612ae5334a599ba8d54f80983e90e28), [`b101b02`](https://github.com/internetdata/cloudflare-plugin/commit/b101b020e97c457260ad7fa510859f79e257089a))

## 1.4.8 - 2026-12-28

### Fixes

- With `spoofed` in `BLOCK`, answer a crawler as soon as the API does when Cloudflare's cache is slow. Each of its requests waited out `TIMEOUT_MS`, and one that came in the meantime was judged without the verdict ([`d59c47e`](https://github.com/internetdata/cloudflare-plugin/commit/d59c47e3a783259a2a9fe8942109fb46fb304042)), ([`6908ba1`](https://github.com/internetdata/cloudflare-plugin/commit/6908ba1b934a4b3bab335ca0528ec75f7b177485))
- Refuse a forged crawler that this copy of the Worker once passed, when Cloudflare's cache says so and then stops answering ([`6908ba1`](https://github.com/internetdata/cloudflare-plugin/commit/6908ba1b934a4b3bab335ca0528ec75f7b177485))

## 1.4.7 - 2026-12-28

### Fixes

- Check a path that steps out of `ALLOW_PATHS` behind an encoded tab, `%00` or `?`, such as `/webhooks/%2e%09%2e/admin`. It was taken for one under `/webhooks/`, so a visitor you refuse could get in that way ([`3347ac9`](https://github.com/internetdata/cloudflare-plugin/commit/3347ac9a1852e0d8015b89d7faa2f291a5d80472), [`c4d4e1a`](https://github.com/internetdata/cloudflare-plugin/commit/c4d4e1afec80b3e3f843bb0c0d39c56eaa1959a6))
- With `spoofed` in `BLOCK`, refuse a forged crawler when its address is known for forging and Cloudflare's cache doesn't say so a second time ([`c4d4e1a`](https://github.com/internetdata/cloudflare-plugin/commit/c4d4e1afec80b3e3f843bb0c0d39c56eaa1959a6))
- Never show a login on the setup page when it's written into `INTERNETDATA_BASE_URL` with no `https://` in front ([`c4d4e1a`](https://github.com/internetdata/cloudflare-plugin/commit/c4d4e1afec80b3e3f843bb0c0d39c56eaa1959a6))
- Take an `INTERNETDATA_BASE_URL` with an `@` in its path, which was refused as a login ([`444d362`](https://github.com/internetdata/cloudflare-plugin/commit/444d36252c79f79be8a2dd775d04e4a87c75385e))

## 1.4.6 - 2026-12-27

### Fixes

- Take SDK 3.9.1, so an answer the Worker keeps expires after `CACHE_TTL`. A copy of the Worker that ran for long could go on using an old one ([`494e034`](https://github.com/internetdata/cloudflare-plugin/commit/494e0348748ec91be4faf6cad7cb0597a1929192))
- Recognize four more crawlers ([`494e034`](https://github.com/internetdata/cloudflare-plugin/commit/494e0348748ec91be4faf6cad7cb0597a1929192))

## 1.4.5 - 2026-12-26

### Fixes

- With `FAIL_CLOSED` on, let search engines in from the addresses they publish while the API can't be reached ([`f56528f`](https://github.com/internetdata/cloudflare-plugin/commit/f56528fca813185486d13d526e1a6b0f1a753ac8))
- With `spoofed` in `BLOCK`, refuse a forged crawler in every copy of the Worker once one has found it out, and one that comes back within the hour ([`f56528f`](https://github.com/internetdata/cloudflare-plugin/commit/f56528fca813185486d13d526e1a6b0f1a753ac8))
- With `spoofed` in `BLOCK`, never hold a crawler's request past `TIMEOUT_MS` while Cloudflare's cache doesn't answer ([`f56528f`](https://github.com/internetdata/cloudflare-plugin/commit/f56528fca813185486d13d526e1a6b0f1a753ac8)), ([`9c7d0c2`](https://github.com/internetdata/cloudflare-plugin/commit/9c7d0c27ded71ac7cbec96cd9fc8302de15e3016))

## 1.4.4 - 2026-12-26

### Fixes

- Take SDK 3.9.0, which recognizes eight more crawlers ([`437cf86`](https://github.com/internetdata/cloudflare-plugin/commit/437cf86ddab23beaf94224a9aab1e21887abee23))
- Name an `INTERNETDATA_BASE_URL` with a login in it as a wrong setting, on the setup page and in the log ([`0f15172`](https://github.com/internetdata/cloudflare-plugin/commit/0f15172b9967423c0894c0a4f64f86cf46b86795))

## 1.4.3 - 2026-12-26

### Fixes

- With `spoofed` in `BLOCK`, refuse a crawler's name that starts before the 1,024th character of a `User-Agent` and ends after it ([`0509052`](https://github.com/internetdata/cloudflare-plugin/commit/0509052267aedc89a66ee42f07fee1fb155e27b5))
- With `spoofed`, refuse a `User-Agent` that opens with Googlebot and names another crawler after 1,024 other characters, from another operator's crawler too ([`0509052`](https://github.com/internetdata/cloudflare-plugin/commit/0509052267aedc89a66ee42f07fee1fb155e27b5))
- With `spoofed`, go on refusing an address that forged a crawler for as long as its next user agents go unjudged: more than an hour after the first, a new one could get in ([`0509052`](https://github.com/internetdata/cloudflare-plugin/commit/0509052267aedc89a66ee42f07fee1fb155e27b5)), ([`5ef0214`](https://github.com/internetdata/cloudflare-plugin/commit/5ef0214ea1510d8e43e690d743111e6b62217bf5))

## 1.4.2 - 2026-12-25

### Fixes

- With `spoofed` in `BLOCK`, keep honest bots in after an API outage: lookups that failed used up an address's four, and for up to an hour the next bot from it was refused ([`ba32709`](https://github.com/internetdata/cloudflare-plugin/commit/ba327094b196e4de46973a705a287923ff01d893))
- With `spoofed`, refuse a client that says Googlebot, Bingbot, Applebot or DuckDuckBot from an address their owners don't publish, once its address has used its four lookups with a crawler's name. Four harmless names used to let a forged Googlebot in ([`ba32709`](https://github.com/internetdata/cloudflare-plugin/commit/ba327094b196e4de46973a705a287923ff01d893)), ([`53b8619`](https://github.com/internetdata/cloudflare-plugin/commit/53b861947f84edeb05a46c1badab55a235382c8d))
- With `spoofed`, refuse a `User-Agent` that names one bot, then another such as Googlebot after 1,024 other characters ([`ba32709`](https://github.com/internetdata/cloudflare-plugin/commit/ba327094b196e4de46973a705a287923ff01d893)), ([`ea2931e`](https://github.com/internetdata/cloudflare-plugin/commit/ea2931e7b5b3cf04a1883cd4c40e0abec2d13901))
- Judge forged crawlers that arrive at once by each other's verdicts, and lose none of them ([`ba32709`](https://github.com/internetdata/cloudflare-plugin/commit/ba327094b196e4de46973a705a287923ff01d893))
- Keep a bot in that was judged fine when it shares its address with a forged one ([`ba32709`](https://github.com/internetdata/cloudflare-plugin/commit/ba327094b196e4de46973a705a287923ff01d893)), ([`53b8619`](https://github.com/internetdata/cloudflare-plugin/commit/53b861947f84edeb05a46c1badab55a235382c8d))

## 1.4.1 - 2026-12-25

### Fixes

- Recognize seven more crawlers, Catchpoint's and Cloudflare AI Search's among them, with `@internetdata/internetdata` 3.8.1 ([`a9d5e67`](https://github.com/internetdata/cloudflare-plugin/commit/a9d5e6739c69098a93844e5d141406e99541f33f))

## 1.4.0 - 2026-12-24

### Features

- Let the crawlers of Google, Bing, Apple and DuckDuckGo by on every plan, from the addresses they publish: `hosting` and the country lists refused Googlebot on a plan whose answers vouch for no bot ([`806287b`](https://github.com/internetdata/cloudflare-plugin/commit/806287b5974c3260c42d4e3a0c156476884909d8))

### Fixes

- Send a request your site fails on to it once, not twice ([`806287b`](https://github.com/internetdata/cloudflare-plugin/commit/806287b5974c3260c42d4e3a0c156476884909d8))
- Judge a forged crawler that sends many agents at once, hangs up before its answer, or pads its `User-Agent`: each got past `spoofed` ([`55c2c7f`](https://github.com/internetdata/cloudflare-plugin/commit/55c2c7f4f23e73422f61d42ec026360666d25860)), ([`8ad57fb`](https://github.com/internetdata/cloudflare-plugin/commit/8ad57fb717c2c8a877b76e706efa86d0e99381fa))
- Check a CORS preflight unless `ACTION` is `challenge`, since a visitor can write one and a site can answer it with its page. Under `challenge` your site's answer to one goes back without its body ([`806287b`](https://github.com/internetdata/cloudflare-plugin/commit/806287b5974c3260c42d4e3a0c156476884909d8)), ([`55c2c7f`](https://github.com/internetdata/cloudflare-plugin/commit/55c2c7f4f23e73422f61d42ec026360666d25860))
- Drop a visitor's own copy of the `X-InternetData` header with any mark in place of its dash, which servers such as lighttpd read as the same name ([`55c2c7f`](https://github.com/internetdata/cloudflare-plugin/commit/55c2c7f4f23e73422f61d42ec026360666d25860))
- Take `@internetdata/internetdata` 3.8.0 ([`55c2c7f`](https://github.com/internetdata/cloudflare-plugin/commit/55c2c7f4f23e73422f61d42ec026360666d25860))
- Keep only a lookup's answer in the cache: an error page sent as JSON left its address unchecked for an hour ([`806287b`](https://github.com/internetdata/cloudflare-plugin/commit/806287b5974c3260c42d4e3a0c156476884909d8))
- Finish a lookup that other requests wait on when the visitor who started it leaves ([`806287b`](https://github.com/internetdata/cloudflare-plugin/commit/806287b5974c3260c42d4e3a0c156476884909d8))

## 1.3.1 - 2026-12-24

### Fixes

- Look up an `OPTIONS` request that is no CORS preflight, which let a refused visitor reach a site that answers one with its page ([`dfad4e9`](https://github.com/internetdata/cloudflare-plugin/commit/dfad4e9284f9f72e946fa0a15ef37450539389ee))
- Drop a visitor's own `X_InternetData` header too, which PHP and other CGI-style servers read as `X-InternetData` ([`dfad4e9`](https://github.com/internetdata/cloudflare-plugin/commit/dfad4e9284f9f72e946fa0a15ef37450539389ee))
- Check an IPv6 visitor by their own address where the zone's Pseudo IPv4 setting overwrites it ([`dfad4e9`](https://github.com/internetdata/cloudflare-plugin/commit/dfad4e9284f9f72e946fa0a15ef37450539389ee))
- Name an API key with a stray character on the setup page, where it stopped every check without a word ([`dfad4e9`](https://github.com/internetdata/cloudflare-plugin/commit/dfad4e9284f9f72e946fa0a15ef37450539389ee))
- Never count a crawler's agent against an address whose lookup failed ([`dfad4e9`](https://github.com/internetdata/cloudflare-plugin/commit/dfad4e9284f9f72e946fa0a15ef37450539389ee))
- Log a failed lookup as well as a refused key, once a minute, and say whether the visitor was let through or refused ([`892a55c`](https://github.com/internetdata/cloudflare-plugin/commit/892a55cebff48bf0f410dd015ae7da61bbc43844))
- Build with `@internetdata/internetdata` 3.7.0, which knows 8 more crawlers by name ([`892a55c`](https://github.com/internetdata/cloudflare-plugin/commit/892a55cebff48bf0f410dd015ae7da61bbc43844))

## 1.3.0 - 2026-12-23

### Features

- Check images, scripts and styles as any path, since many apps answer `/login/x.css` with the page. List a folder of files in `ALLOW_PATHS` to leave it out ([`7cf35dd`](https://github.com/internetdata/cloudflare-plugin/commit/7cf35dd227307450051a2dbc70100833a46158a4))

### Fixes

- Keep `ALLOW_PATHS` to the folder it names: `/webhooks/..%2Fadmin` no longer passes under `/webhooks/` ([`7cf35dd`](https://github.com/internetdata/cloudflare-plugin/commit/7cf35dd227307450051a2dbc70100833a46158a4))
- Never count a privacy relay, such as iCloud Private Relay, as a proxy ([`7cf35dd`](https://github.com/internetdata/cloudflare-plugin/commit/7cf35dd227307450051a2dbc70100833a46158a4))
- Keep an IPv6 visitor's answer in the data center's cache, and look up when that cache fails ([`7cf35dd`](https://github.com/internetdata/cloudflare-plugin/commit/7cf35dd227307450051a2dbc70100833a46158a4))
- Say in the log when InternetData refuses the API key, and read `UK` as `GB` in the country lists ([`7cf35dd`](https://github.com/internetdata/cloudflare-plugin/commit/7cf35dd227307450051a2dbc70100833a46158a4))
- Build with `@internetdata/internetdata` 3.6.3 ([`7e05ead`](https://github.com/internetdata/cloudflare-plugin/commit/7e05ead8673c6c75a126a6cbaa5dc0efbc18bf3c))

## 1.2.11 - 2026-12-23

### Fixes

- Bundle @internetdata/internetdata 3.6.2 and build with wrangler 4.174.0 ([`7f63e10`](https://github.com/internetdata/cloudflare-plugin/commit/7f63e10ec80f340fe887356697728967a24ebc1d))
  - Blocking forged crawlers now checks 15 more named crawlers.
- Keep the redirect after a passed Turnstile check on the site ([`2dab6ff`](https://github.com/internetdata/cloudflare-plugin/commit/2dab6ff8ec9f9c2f66149f635ee41a78a058514a))
  - A crafted form could send a visitor who passed the check to another site.

## 1.2.10 - 2026-12-21

### Fixes

- Bundle @internetdata/internetdata 3.6.1 ([`a34c862`](https://github.com/internetdata/cloudflare-plugin/commit/a34c86271757bedcd79a3ac54893b5d9d801aba2))
  - Blocking forged crawlers now checks 25 more named crawlers.

## 1.2.9 - 2026-12-18

### Fixes

- Bundle @internetdata/internetdata 3.6.0 and build with wrangler 4.173.1 ([`fb53efc`](https://github.com/internetdata/cloudflare-plugin/commit/fb53efca6ed56ceaf15f056759b785ee3496cf51))
  - Blocking forged crawlers now checks 27 more named crawlers.

## 1.2.8 - 2026-12-14

### Fixes

- Build with wrangler 4.171.1 ([`ee6aa43`](https://github.com/internetdata/cloudflare-plugin/commit/ee6aa4357b4456777417e0037b632e4b16ceb1a8))

## 1.2.7 - 2026-12-11

### Fixes

- Bundle @internetdata/internetdata 3.5.0 ([`2fd5421`](https://github.com/internetdata/cloudflare-plugin/commit/2fd5421654324e32f2e78882ef6cc470899e2b41))
  - Blocking forged crawlers now checks 14 more named crawlers.
- Build with wrangler 4.171.0 ([`d709250`](https://github.com/internetdata/cloudflare-plugin/commit/d7092500647d08f6cdf4168b0f915847e864ed18))

## 1.2.6 - 2026-12-10

### Fixes

- Take the lint tools' minimatch fix ([`75bb170`](https://github.com/internetdata/cloudflare-plugin/commit/75bb1707fd7a8d810aec345b69928477609ccf7b))

## 1.2.5 - 2026-12-09

### Fixes

- Build with wrangler 4.170.0 ([`dc049a9`](https://github.com/internetdata/cloudflare-plugin/commit/dc049a9b0fd59856b120a2b182efd3667ee534d2))

## 1.2.4 - 2026-12-08

### Fixes

- Bundle @internetdata/internetdata 3.4.1 ([`5ffdce3`](https://github.com/internetdata/cloudflare-plugin/commit/5ffdce32dee2d93707dc141d20c21b4d9739ad95))
  - Blocking forged crawlers now checks 36 more named crawlers.

## 1.2.3 - 2026-12-07

### Fixes

- Bundle @internetdata/internetdata 3.4.0 ([`a83cb74`](https://github.com/internetdata/cloudflare-plugin/commit/a83cb74960df2cd0a9f83ca931bc9fe8e68780aa))

## 1.2.2 - 2026-12-07

### Fixes

- README: a loop of the Worker deployed, routed and refusing by country ([`8a38bd5`](https://github.com/internetdata/cloudflare-plugin/commit/8a38bd50b950f21ea2b13e6fb3c2da7e4fce050f))

## 1.2.1 - 2026-12-06

### Fixes

- Build with wrangler 4.169.1 ([`fb6de35`](https://github.com/internetdata/cloudflare-plugin/commit/fb6de35e36b8e58870c19e8bba26276393a4703a))

## 1.2.0 - 2026-12-05

### Features

- Signals: ispproxy, a proxy in a datacenter on an ISP's address space ([`f79a2a2`](https://github.com/internetdata/cloudflare-plugin/commit/f79a2a2456cb0b8941b03a6f7b2766396d73b49b))
- Bundle @internetdata/internetdata 3.3.0 ([`9334d77`](https://github.com/internetdata/cloudflare-plugin/commit/9334d770858d35898a1443d8aeec43a88d665486))

## 1.1.10 - 2026-12-03

### Fixes

- README: a lookup past the organization's quota lets the visitor through ([`1779938`](https://github.com/internetdata/cloudflare-plugin/commit/17799389f0df3301fb702114434973620df627df))

## 1.1.9 - 2026-12-03

### Fixes

- README: the free plan's answer, with a key or without, lacks the paid signals ([`a43d48c`](https://github.com/internetdata/cloudflare-plugin/commit/a43d48cbce005a34cc35d3e368be39d36acbbb6c))

## 1.1.8 - 2026-12-03

### Fixes

- Bundle @internetdata/internetdata 3.2.0 ([`77fd831`](https://github.com/internetdata/cloudflare-plugin/commit/77fd8316208101c65ea5d2fbff6228741e24a31d))

## 1.1.7 - 2026-12-02

### Fixes

- Build with wrangler 4.168.0 ([`aa3aee1`](https://github.com/internetdata/cloudflare-plugin/commit/aa3aee15da4fec83b8d517f3ea3defd472a62d35))

## 1.1.6 - 2026-11-30

### Fixes

- Bundle @internetdata/internetdata 3.1.0 ([`7cbaab7`](https://github.com/internetdata/cloudflare-plugin/commit/7cbaab71381a5673ff641dea163fcedbe3ed9465))

## 1.1.5 - 2026-11-29

### Fixes

- Bundle @internetdata/internetdata 3.0.0: a capped lookup lets the visitor through, said at error level ([`a812138`](https://github.com/internetdata/cloudflare-plugin/commit/a812138c98e654f360786ef84fc8423c97e6a6dc))
- Keep a capped answer a minute by cap_reached alone ([`1bf8af7`](https://github.com/internetdata/cloudflare-plugin/commit/1bf8af73f97595443714b32f47c0431d73876161))

## 1.1.4 - 2026-11-29

### Fixes

- Bundle @internetdata/internetdata 2.21.0, which reads an answer without a company ([`82d5576`](https://github.com/internetdata/cloudflare-plugin/commit/82d5576bd381d0aa932152c041b099e7599c3462))

## 1.1.3 - 2026-11-28

### Fixes

- Bundle @internetdata/internetdata 2.20.0 ([`9ad31ef`](https://github.com/internetdata/cloudflare-plugin/commit/9ad31ef21d89d6a52fa906012f58c0c59a52518a))
- Name crawlers by the SDK's terms and keep an address's agents an hour ([`6a512fd`](https://github.com/internetdata/cloudflare-plugin/commit/6a512fdbf45c181691beab3651dc39f7ea4b955d))
- Check hosting on a paid plan or a free key's full answers ([`11cf200`](https://github.com/internetdata/cloudflare-plugin/commit/11cf20022e86996810e1768eb5cc391ef818f434))

## 1.1.2 - 2026-11-27

### Fixes

- Read the free plan's answer as the API now serves it ([`18e4395`](https://github.com/internetdata/cloudflare-plugin/commit/18e4395cc6ab7a21af7397a3837b453f143eac36))

## 1.1.1 - 2026-11-26

### Fixes

- Send only a crawler's User-Agent, at most four per address ([`65253f5`](https://github.com/internetdata/cloudflare-plugin/commit/65253f5015690037c45dfcf50bd696e6fd03ecbc))

## 1.1.0 - 2026-11-25

### Features

- Refuse forged crawlers with the spoofed signal ([`719b3bd`](https://github.com/internetdata/cloudflare-plugin/commit/719b3bd8b7f954a26db4b8ae584e34eb4bb38895))

## 1.0.3 - 2026-11-24

### Fixes

- Bundle @internetdata/internetdata 2.17.0 and wrangler 4.163.0 ([`89358ea`](https://github.com/internetdata/cloudflare-plugin/commit/89358ea3c31c322ac3f9f03af0ecfb6854badd3b))

## 1.0.2 - 2026-11-23

### Fixes

- Fix the Updating steps for a copy the Deploy button made ([`603b3f9`](https://github.com/internetdata/cloudflare-plugin/commit/603b3f98d64702cd9ce4e0bba0efd5ab1a380f3f))

## 1.0.1 - 2026-11-23

### Fixes

- Ask only for the API key when deploying with the button ([`5ce3f53`](https://github.com/internetdata/cloudflare-plugin/commit/5ce3f5358f18d4a957f7ab17526050a914174ffa))

## 1.0.0 - 2026-11-21

### Features

- Pass each visitor's IP data to the site, and act on country and network ([`2948120`](https://github.com/internetdata/cloudflare-plugin/commit/2948120b020b8775da9a7eaa87402a662a85fc2a))
