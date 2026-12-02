# Listening

> **Archived (December 2026).** As of December 1, 2026, Last.fm requires a paid Pro subscription for any API key that calls non-scrobbling methods like `user.getRecentTracks` ([announcement](https://support.last.fm/t/api-keys-will-require-pro-from-1st-december/121030)). Requests now fail with `403` / error 33 "Pro Required", so this project no longer works and its Cloudflare Worker has been taken down. It was a good run.

Automatically updated a GitHub gist with current Last.fm listening status.

## How it worked

Fetched the most recent track from Last.fm API and updated a public GitHub gist with the current listening status. The gist showed whether you were currently listening or last listened to a track, along with the song title and artist.

## Features

-   Ran as a Cloudflare Worker on a cron trigger (every 5 minutes, see `wrangler.jsonc`)
-   Handled long song titles with smart text wrapping
-   Centered text within 50 character width
-   Showed live listening status vs last played

## Setup (for reference)

Requires a Last.fm account with an active Pro subscription.

1. Create a Last.fm API key
2. Create a GitHub personal access token with gist permissions
3. Create a public gist on GitHub
4. Set the Worker secrets:
    ```bash
    npx wrangler secret put LASTFM_API_KEY
    npx wrangler secret put GH_TOKEN
    npx wrangler secret put GIST_ID
    ```
5. Deploy: `npm run deploy`

## Local development

```bash
npm install
npm run dev
curl "http://localhost:8787/__scheduled?cron=*/5+*+*+*+*"
```

Requires a `.dev.vars` file with the same variables as the Worker secrets.
