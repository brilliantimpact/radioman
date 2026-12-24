# Between the Notes

A phone-friendly web page that turns your Spotify classical listening into a public-radio-style program. Near the end of each piece it pauses Spotify, an ElevenLabs voice reads the title, the performers and an interesting fact, then the next track plays.

It's a single static page (`index.html`): no build step, no server code. API keys are typed into the page and kept only in that browser's local storage.

## Setup

1. Host this repo as a static site (for example Sevalla Static Sites), with no build command and the repo root as the publish folder.
2. Create an app at https://developer.spotify.com/dashboard (needs Spotify Premium). Add your site's address, with the trailing slash, as the redirect URI, e.g. `https://your-site.sevalla.app/`. Tick **Web API**.
3. Open the site, go to **Settings & setup**, and paste the Spotify Client ID, your ElevenLabs API key and, optionally, a Claude API key (without one, facts come from Wikipedia).
   Between pieces the announcer changes how it talks each time and sometimes mentions Twin Cities weather (free, from Open-Meteo) or a small local news item (needs the Claude key; one web search about every two hours, roughly two cents). Choose what it mentions under **Between pieces, also mention**.
4. Start a playlist in Spotify on your phone, then tap **Connect Spotify** and **Start the station**. Keep the page open with the screen on.
5. Choose **Back up my keys** in Settings. In Chrome the keys go into your own Google Password Manager; other browsers download a small private file. **Restore my keys** fills them back in if they're ever lost.

To hear it on a Google/Nest speaker, use **Cast my audio** in the Google Home app so the music and the announcer both go to the speaker.

Spotify development-mode apps work for the owner plus up to 5 users you add in the Spotify dashboard.
