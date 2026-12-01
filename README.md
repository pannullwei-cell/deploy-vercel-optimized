# deploy-vercel (optimized)

VLESS / Trojan / Shadowsocks node for Vercel, based on
[vvxw/deploy-vercel](https://github.com/vvxw/deploy-vercel), with the
following changes:

- Nezha agent code removed (the function is `api/index.js`, ~290 lines)
- Dependencies reduced to `ws` only; install with `npm ci` (lockfile included)
- Per-request ISP lookup in the subscription handler removed
- DNS resolution via HTTPS DoH with a 5-minute in-memory cache
- `BLOCKED_DOMAINS` emptied — no websites are blocked
- Modernized `vercel.json` (functions + rewrites)
- Decoy homepage replaced with a neutral company site (`index.html`)

No secrets are stored in this repository. All configuration is done with
environment variables.

## Deploy

1. Import this repo into Vercel (or deploy the files with the Vercel API/CLI).
2. Set the project's **Serverless Function Region** to the region you want
   (Project → Settings → Functions). Vercel has 19 compute regions:
   `iad1 cle1 pdx1 sfo1 yul1 hnd1 kix1 icn1 hkg1 sin1 bom1 syd1 lhr1 cdg1
   dub1 fra1 arn1 cpt1 gru1`.
3. **Disable Deployment Protection** (Settings → Deployment Protection →
   Vercel Authentication: Disabled), otherwise the subscription URL sits
   behind a login page.
4. Set environment variables (Production):
   - `UUID` — generate a fresh UUID; **do not reuse anyone else's**
   - `SUB_PATH` — subscription path, e.g. `vercel` (default)
   - `NAME` — node display name, e.g. `美国 · 华盛顿 (Vercel)`
   - `DOMAIN` — the public hostname clients connect to (e.g. a
     Cloudflare-proxied custom domain), without scheme
5. Deploy. The subscription is served at `https://<DOMAIN>/<SUB_PATH>` and
   contains VLESS, Trojan and SS links (WebSocket + TLS on port 443,
   WS path `/<first segment of UUID>`).

## Optional: Cloudflare fronting

Point a Cloudflare Worker (simple `fetch` reverse proxy to the project's
`*.vercel.app` origin) at a custom domain and set `DOMAIN` to that domain.
WebSocket upgrades pass through the Worker unchanged.

## Notes

- One Vercel project = one function region. For multiple cities, create
  one project per region with the same files and the same `UUID`.
- Verified end-to-end (WS upgrade + VLESS relay) on all 19 regions,
  2026-11-30.
