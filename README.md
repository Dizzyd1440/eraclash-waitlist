# eraclash-waitlist

The pre-launch site at **eraclash.com**, served by GitHub Pages (custom domain in `CNAME`).

| Path | Page |
| --- | --- |
| `/` | Landing page and waitlist signup (`index.html`) |
| `/links/` | Link-in-bio page for every social profile (`links/index.html`) |
| `/privacy.html` | Privacy notice |
| `/404.html` | Not-found page |
| `/assets/` | EC hex logo, favicons, social share image (1200 × 630) |

## Signups

Both forms on `/` post to the `join-waitlist` edge function in the EraClash Supabase project (`SIGNUP_URL` in `index.html`; source in the app repo under `supabase/functions/join-waitlist`). Rows land in the `public.waitlist` table; `public.waitlist_by_source` counts signups per source and campaign. Each signup sends:

- `email`, `matchup` (optional)
- `form_location` (`hero` or `bottom`), `page`
- campaign fields when present: `utm_source`, `utm_medium`, `utm_campaign`, `utm_content`, `utm_term`, `ref`, `referrer`

A hidden `_gotcha` field blocks simple bots. For stronger protection, add a Cloudflare Turnstile site key to `TURNSTILE_SITE_KEY` in `index.html` and set `TURNSTILE_SECRET_KEY` on the function.

## Adding social profiles

Fill in the empty URLs and push:

- `links/index.html` → the `LINKS` list (links with an empty URL stay hidden)
- `index.html` → the `SOCIALS` object (footer links)

## Campaign links

Use one tagged link per platform, so every signup shows where it came from. In bios, link to the link page; in posts and ads, link straight to the landing page.

| Where | Link |
| --- | --- |
| TikTok bio | `https://eraclash.com/links/?utm_source=tiktok` |
| Instagram bio | `https://eraclash.com/links/?utm_source=instagram` |
| YouTube channel links | `https://eraclash.com/links/?utm_source=youtube` |
| X bio | `https://eraclash.com/links/?utm_source=x` |
| Threads / Bluesky bio | `https://eraclash.com/links/?utm_source=threads` · `?utm_source=bluesky` |
| Facebook Page | `https://eraclash.com/?utm_source=facebook&utm_medium=social&utm_campaign=prelaunch_jan27` |
| Reddit (where allowed) | `https://eraclash.com/?utm_source=reddit&utm_medium=social&utm_campaign=prelaunch_jan27` |
| Discord | `https://eraclash.com/?utm_source=discord&utm_medium=community&utm_campaign=prelaunch_jan27` |
| Newsletter | `https://eraclash.com/?utm_source=newsletter&utm_medium=email&utm_campaign=prelaunch_jan27` |
| A specific video or post | add `&utm_content=<short-post-name>` |

The link page carries a bio's `utm_source` through to the waitlist link automatically. People who share after signing up use `?ref=share`.
