# SONORA — Free music discovery & streaming PWA

A client-side progressive web app starter for discovering free-to-play music from supported catalogs. It does **not** scrape the whole internet, bypass subscriptions, defeat DRM, or extract paid streams.

## Run locally

Requirements: Node.js 18+

```bash
npm install
cp .env.example .env
npm run dev
```

Open the local URL printed by Vite. To make a production build:

```bash
npm run build
npm run preview
```

Deploy the `dist/` folder to any static HTTPS host (for example, Cloudflare Pages, Netlify, or GitHub Pages with suitable base-path configuration). HTTPS is required for service-worker/PWA installation.

## Sources currently wired

- **Audius:** searches tracks through the public Audius API and uses its documented stream endpoint. Respect Audius API terms and creator settings.
- **Internet Archive:** searches audio records, then includes a file only when metadata provides a recognizable Public Domain or Creative Commons license signal. This is a conservative filter, not a legal guarantee; verify each item's license and rights before redistribution or commercial use.
- **Apple/iTunes Search:** displays Apple's 30-second preview clips only. These are not full-song streams.
- **Jamendo:** optional. Add `VITE_JAMENDO_CLIENT_ID` to `.env` to enable Jamendo catalog search. Follow Jamendo's API and licensing terms.

## Important limitations

1. There is no reliable way to scan *all* of the internet for playable music. Many sources block automated access, require authentication, or do not grant streaming rights.
2. "Free to listen" and "free to redistribute/embed" are different permissions. This starter only surfaces streams exposed by providers and applies a conservative Archive metadata filter. Always confirm current provider terms and track-level licenses.
3. Apple preview URLs are short previews. Full tracks that require a paid service are not playable here.
4. Some providers may change API behavior, enable CORS restrictions, rate-limit requests, or require an app registration. A production release should add a small backend proxy, provider-specific compliance checks, and monitoring.
5. This demo uses localStorage for favorites, playlists, and history. It has no accounts or cloud sync.
6. The three demo tracks are test audio URLs to demonstrate the player; replace/remove them before production.

## Suggested production hardening

- Verify provider-specific stream and license status server-side.
- Keep API keys on a backend where required; do not expose secret keys in Vite variables.
- Add provider attribution and license links for each result.
- Add takedown/contact process, abuse reporting, privacy policy, and terms.
- Use only official APIs, feeds, and permitted embeds; do not scrape login-only or paid services.
- Consider server-side search aggregation with provider rate limits and caching.
