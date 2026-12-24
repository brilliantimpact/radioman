# Between the Notes: project handoff

Repo: brilliantimpact/radioman (app name for now: "Between the Notes").

Johnathan misses NPR naming each classical piece after it plays, along with a fact about it. This project recreates that on top of his own Spotify.

## What it is

A **phone website** (one static `index.html`, no build step). Spotify plays classical music. Near the end of each piece the page pauses Spotify, speaks a radio-style back-announce (title, composer, performers and one interesting, true fact), then skips to the next track.

## Decisions so far

- **A website, not a native app.** Hosting plan: GitHub repo → **Sevalla** static site (no build command, publish the repo root). Not deployed yet.
- **Runs on his phone (Windows laptop for dev).** To hear it on a Google/Nest speaker, he uses **Cast my audio** in the Google Home app so the music and the announcer voice both go to the speaker. Casting from Chrome alone would send only the Spotify music.
- **Spotify Web API, PKCE sign-in, no secret.** Redirect URI = the site's own URL (`location.origin + pathname`). Scopes: `user-read-playback-state user-modify-playback-state user-read-currently-playing`.
  - Development Mode limits (2026): owner needs **Premium**, **one Client ID per developer**, **up to 5 users**. Extended access needs about 250k monthly users plus a business, so this stays personal or family use. He chose to stick with the website. A native Android app using media-session controls (which could skip the Spotify API and its cap) was discussed and set aside.
  - Spotify's audio-analysis endpoints are closed to new apps, and Spotify audio is copy-protected, so the page can't read it.
- **Announcement timing:** a setting for "end of each complete work" (default; detected from track names like `Symphony No. 9 …: IV. Allegro` plus the next item in `/me/player/queue`) or "every track." The pause is fixed at 1 s before the end (`LEAD_MS`), with no settings for it (Dec 24, his ask: remove all delay and early-fade options). If Spotify reaches the next track first, `poll()` notices, pauses, announces the finished piece and restarts the new one from its beginning.
- **Phone playback (Dec 24, he reported no announcements on his phone):** `unlockAudio()` primes both voices inside the tap; `browserSay()` never calls `speak()` right after `cancel()`, retries once, and reports a visible error if the voice doesn't start. Claude calls need a large `max_tokens` because the model's thinking counts toward it (400 came back empty). Not confirmed on his actual phone at the time of writing.
- **Announcement content (Dec 8, his ask):** talk like a radio DJ, conversationally: "That was The Four Seasons by Vivaldi on Radioman, a piece that..." (station name in the `STATION` constant). Keep it short. Name only the main composer and the piece's shortest familiar name (no catalog numbers, keys, movements or performers), then spend the time on one obscure, surprising, true fact. Claude prompt is 35 to 65 words. The fallback text uses `shortWork()` to trim long Spotify titles. Cached notes moved to the `btn.notes3` key so old long ones aren't reused.
- **Organic variety (Dec 8, his ask: "exactly the same every time, less robotic"):** each announcement picks a talk shape (`STYLES`: name first, story first, question, reaction, "you've been listening to", time of day, short) and an angle (piece, composer, genre, Twin Cities weather, local news), never repeating the last shapes or the previous angle, and varies length and whether the station is named. Weather: Open-Meteo for Minneapolis-St Paul (free, no key), at most every 25 min. News: Claude web search (`web_search_20250305`, Haiku, `max_uses` 1) every two hours, up to three light items (no crime, deaths, politics), each said once; needs the Claude key. Setting "Between pieces, also mention" (weather and news / weather only / just the music). Claude output is no longer cached per track; the last three for each work are kept in `btn.said` so repeats get a different fact. Without a Claude key, `plainNote()` rotates openers and mixes Wikipedia facts (`btn.wiki1`), built-in genre facts (`GENRE`) and weather lines.
- **Talk-over option:** removed Dec 24 at his request, along with the pause and gap settings. Don't add it back unless he asks.
- **Facts:** a Claude API key (optional, browser call with `anthropic-dangerous-direct-browser-access`), falling back to Wikipedia summaries. Notes are cached in localStorage.
- **Voice:** he has an **ElevenLabs** account (`/v1/text-to-speech/{voice}`, default voice George `JBFqnCBsd6RMkjVDRZzb`, model `eleven_multilingual_v2`), with the browser's speechSynthesis as fallback. Free options requested as well: **phone voice (default free)**, **Kokoro in-browser (free, about 80 MB download)**, **ElevenLabs (premium)**.
- **Keys** are typed into the page and kept only in that browser's localStorage. Nothing secret is in the repo. The site is public, so never put his keys in it. Back up / Restore buttons (Dec 24, his ask) use the browser's password manager (`PasswordCredential`), or a downloaded JSON file where that's missing.
- **Visualizer:** uses the **phone mic** (getUserMedia + Web Audio AnalyserNode) to react to the actual room sound, with a simulated fallback if mic permission is denied. **Current reference (Dec 8): `mockup/visualizer-reference-wave.png`**, a folded sheet of dot columns on black, blue on the left fading to violet on the right; this is what `index.html` now draws. Older references, kept for history: a 3D audio-reactive ball of dots like After Effects CC Ball Action (YouTube ErWZx79Pqgk, "Turn Audio Into Procedural 3D Motion Graphics", Noble Kreative). Earlier he asked for a Winamp-style spectrum analyzer and replaced it with this 3D look. **Final reference: `mockup/visualizer-reference.png`**: a flowing, folded wave surface made of rows of white dots on black, monochrome, with sparkles on the crests and large soft bokeh dots in the foreground (depth of field). `mockup/Main.dc.html` has a canvas version of it (rows of dots in perspective, rippling outward in rings from a center point, camera tilted for the diagonal look, crest sparkles and foreground bokeh; audio bands push the rings; simulated audio for now).
- **Look:** the **"Mooshy"** design language is his app in the `brilliantimpact/shlomo` repo (`src/app/globals.css`): GitHub-dark surfaces (`#0d1117`, `#151b23`, lines `#30363d`), Brilliant Impact pink `#e248e1` / purple `#7f54c2` / blue `#0595ce`, Titillium Web headings with Lato text, blue buttons with purple rising from the bottom-left corner, and the breathing purple/pink/blue "aura" glow in the header corner. `index.html` now uses it. Don't copy the Mooshy mascot itself; it belongs to that app.
- Keep the screen awake with the Wake Lock API. Phones pause pages when locked.

## Files

- `index.html`: the working app (Spotify + ElevenLabs/Claude/Wikipedia + browser-voice fallback, wake lock). Includes the Mooshy styling and the mic-driven dot-wave visualizer (tap "Use the mic", or it starts with the station; simulated motion if the mic is refused). **Not yet built:** Kokoro voice, voice picker UI and On air / Announcing / Settings screen layout from the mock-up, caching ElevenLabs audio so repeat pieces cost nothing.
- `mockup/`: Claude Design canvas source for three 390×844 phone screens: `Main.dc.html` (On air + 3D dot visualizer), `Announcing.dc.html`, `Settings.dc.html`. Live canvas: https://claude.ai/artifact/4jAxdiqf8tBKZmnEiaBEAm
- `README.md`: user-facing setup steps.

## Next steps

1. Rebuild `index.html` to match the mock-up screens (On air / Announcing / Settings) in the Mooshy style, if he still wants that layout.
2. Check the mic visualizer on his phone (some Android phones lower music volume while a page uses the mic).
3. Add the voice choice (phone / Kokoro / ElevenLabs) and audio caching.
4. Deploy to Sevalla, then add the Sevalla URL as the Spotify redirect URI.

Note his preferences: he likes to be asked before paid generation steps.
