# Listening

Automatically updates a GitHub gist with current Last.fm listening status.

## How it works

Fetches the most recent track from Last.fm API and updates a public GitHub gist with the current listening status. The gist shows whether you're currently listening or last listened to a track, along with the song title and artist.

## Features

-   Runs as a Cloudflare Worker on a cron trigger (every 5 minutes, see `wrangler.jsonc`)
-   Handles long song titles with smart text wrapping
-   Centers text within 50 character width
-   Shows live listening status vs last played

## Setup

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
