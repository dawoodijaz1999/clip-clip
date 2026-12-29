# STATUS

In daily personal use. Discord posting is tested live (PC mode, multiple videos).

## Files
- clip.py: Discord poll -> input (YouTube via yt-dlp, Discord attachment, Drive/Dropbox link) -> Gemini picks 5 moments (30-60s) -> ffmpeg 1080x1920 center crop + hook line -> GitHub Release links posted in Discord; releases older than 7 days deleted.
- .github/workflows/clip.yml: runs every 15 min (GitHub may delay by 1-4 h) + manual, cheap check first, heavy deps only when there is work. `test_url` input checks the YouTube cookies.
- .github/workflows/keepalive.yml: monthly timestamp commit + re-enables clip.yml.
- requirements.txt, .gitignore, README.md

## Commands run and results
- Actions download test (5 player clients): all blocked by YouTube "Sign in to confirm you're not a bot" -> cookies needed (YT_COOKIES secret).
- Local `clip.py --local` on U65nZIA0QhM (7 min): 5 clips, 1080x1920, 31-59s, hooks + captions OK, 12 min with preset slow (now medium).

## Left
- PC mode: systemd user service clip-clip (auto-starts at login, updates yt-dlp first), secrets in local .env.
- A full clip run on GitHub Actions (with cookies) has not been tested yet; only the cookie download test passed.
- Drive and Dropbox were tested with URL conversion and a local server, not with real share links.
- YT_COOKIES expire every few weeks; refreshing needs a desktop browser.

## 2026-10-19 fix
- 403 on download: yt-dlp needs a JS runtime (PC Node 18 too old). Installed `deno` via pip into .venv, clip.py passes it as js_runtimes; added 10 MB chunked downloads, retries, one retry on 403.
- Re-queued the failed link XV4KSC5nmL0 by clearing the bot's fail mark.
- Service now runs `pip install -U "yt-dlp[default]"` before every start (skipped if offline); yt-dlp 2026.08.19 is current.
- 2026-10-19: YT_COOKIES (throwaway account), DISCORD_BOT_TOKEN, GEMINI_API_KEY added as repo secrets. Cloud cookie test downloaded 20s of a Rajab vlog OK. Manual workflow has a test_url input to check cookies.

## 2026-10-20
- File inputs: Discord video attachments (mp4/mov/mkv/webm) and Google Drive / Dropbox share links, converted to direct downloads and run through the same pipeline (`get_source` -> `find_moments` -> `render`). Clear Discord errors for unsupported type, over 500 MB, private/unreachable link, unplayable file, video under 30 s. `--check` detects all input types.
- `--local` accepts a local file path or any supported URL.
- Lock: a bot ⏳ reaction means "in progress", so the PC service and the cloud never take the same message; a ⏳ whose "Working on it" reply is older than 2 h is retried.
- Gemini fallback chain fixed: gemini-2.5-flash and gemini-2.0-flash were shut down (caused evenly spaced clips on sKLTvXQI7nw). Now gemini-flash-latest (twice, 15 s apart), gemini-3.5-flash, gemini-flash-lite-latest; each failure is logged.
- clip.yml schedule restored (every 15 min); keepalive.yml added.
- .gitignore: cookies files, media outputs (mp4/mov/mkv/webm/mp3/m4a), test.*, *.pyc.
- Security scan of current files and all git history (Discord token / Google key / cookie / GitHub token patterns, plus exact values of the current token and key): nothing found.
- README rewritten for clients/recruiters.
- Tests: `--local` on a 2-min sample file -> 3 clips 1080x1920, 30-32 s, Gemini hooks/captions OK (7 min). `download_file` against a local server: good file OK, attachment name kept, HTML page / 404 / 5 s video / fake file / over-limit all give the right user error.
- PC service restarted on the new code.
- 2026-10-21: when Gemini fails (including the audio upload), clips use a basic caption "<title> 🔥 #viral #foryou #fyp #pakistan #trending" and Discord gets a warning that the AI step failed. Tested with an invalid key.

## 2026-10-31
- Bug: clip links returned 404. cleanup_old_releases used the release createdAt, which GitHub sets to the date of the commit the tag points to (2026-10-21), so every new release looked >7 days old and was deleted on the next cleanup (cloud: same run; PC: within the hour). Now uses publishedAt. Verified with a temporary release: kept, link HTTP 200, then removed.
- Clips from 2026-10-26..29 were deleted and cannot be recovered; re-send those links to regenerate.
- Delay: the 2026-10-29 link was picked up 3 h later by the cloud schedule (GitHub free-tier delay); use Run workflow for speed.

## 2026-11-03
- Nov 2 and Nov 3 clips fell back to evenly spaced clips + title captions: Gemini returned 503 "model is experiencing high demand" on all models and the bot gave up after ~1.5 min. Now up to 7 attempts rotating the 3 models with 20/40/80/160/300/300 s pauses (~15 min) before falling back; the audio upload also retries 3 times. Tested with a fake overloaded Gemini (recovers after 3 failures; full fallback after 7).
- Hooks and fallback captions are cut at a word boundary (was "Engagement of my Boy Love st").
- Phone-only flow confirmed: cron-job.org triggers clip.yml every 10 min (fine-grained token with Actions read/write + User-Agent header); the 2026-10-30 run posted working links.

## 2026-11-10
- AI step failed on jW2QjwYl8ng (cloud run 42788423251): google-genai 3.0.0 (unpinned, installed fresh in the cloud) defaults to API v1, where gemini-flash-latest / gemini-flash-lite-latest return 404; the third model was overloaded (503). Fix: Client forced to api_version v1beta and google-genai pinned to 2.31.0 (the PC version). Checked: SDK 3.0 default is v1, with the option it is v1beta.
- 2026-11-09 failure emails: 2 runs with 0 jobs during a GitHub Actions incident (18:12 UTC); 298 of the last 300 runs succeeded.
- Retrying the same message failed: gh release create refused the existing tag clips-<msg_id>. Tags are now clips-<msg_id>-<unix time>; tested two publishes for one message.

## 2026-11-13
- PC mode turned off (systemctl --user disable --now clip-clip): the PC kept grabbing links first and stalled when the laptop slept (lid closed 14:47, ⏳ lock held the cloud off). Cloud only from now on: cron-job.org -> clip.yml every 10 min. Re-enable with `systemctl --user enable --now clip-clip`.

## 2026-11-25
- dDAdJCqCmeI failed: GitHub upload server returned HTTP 502 on clip 3 and gh release create was not retried. publish() now retries 3 times (30 s, 90 s), deleting the half-made release before each retry.
- hm2lT-LUnSc (2026-11-24) fell back: Gemini 503 on 6 of 7 attempts, and the one answer (attempt 5) was a bare JSON list, which crashed the parser ("list object has no attribute get"). _clips_from_json now accepts {"clips": [...]} or a bare list.
- Tested: parser variants, upload failing twice then succeeding, failing 3 times, and a real upload (HTTP 200, removed).

## 2026-11-27
- Auto-posting (posting.py): after clips are published they are queued in queue.json (committed by the workflow). Clip 1 is due at once, then one every 2 h. Facebook Page: Reels API (start/upload/finish, Graph v23.0), fully automatic. TikTok: inbox draft via Content Posting API FILE_UPLOAD (unaudited apps cannot post publicly); the caption cannot be pre-filled, so Discord gets the caption to paste. Each platform is used only when its secrets exist (FB_PAGE_ID, FB_PAGE_TOKEN / TIKTOK_CLIENT_KEY, TIKTOK_CLIENT_SECRET, TIKTOK_REFRESH_TOKEN). 3 tries per platform per clip, then a Discord error.
- Tested offline with fake APIs: 0/2/4/6/8 h schedule, Facebook failure retried on next run, TikTok chunking (40 MB -> 1 chunk, 130 MB -> 13 x 10 MB).
- Not yet tested against the real Facebook/TikTok APIs (needs the user's app setup).
- 2026-11-27: TikTok connected (Sandbox app "Viral Went", Login Kit web redirect https://dawoodijaz1999.github.io/clip-clip/tiktok-callback.html, scopes user.info.basic + video.upload, via tiktok_login.py; secrets saved). Cloud test (workflow input test_tiktok) uploaded a real clip as an inbox draft: publish_id v_inbox_file~v2.7712893438399825923. GitHub Pages serves docs/ (callback, privacy, terms).
- 2026-11-27: Facebook via Make.com (Meta blocked developer registration: "device you don't usually use"). Make scenario 7215093 "Webhook -> Facebook Pages: Publish a Reel" (Page Viral Went, URL upload = video_url, Description = caption) is Active; bot posts JSON to MAKE_WEBHOOK_URL (secret). Per-platform timing GAP_HOURS: TikTok 0 (all drafts at once), Facebook 2 h. Simulated 0/2/4/6/8 h offline.
- 2026-11-27: first real Facebook reel via Make (hm2lT-LUnSc clip 1, Make run Success, 38 s); clips 2-5 queued 2 h apart. TikTok: inbox upload of a 61 MiB clip stuck in PROCESSING_UPLOAD; later TikTok refused uploads with spam_risk_too_many_pending_share (about 5 unposted drafts per 24 h; tests count too). Uploads over 20 MB now go in 10 MB chunks; draft status is checked after upload.
- 2026-11-27: TikTok inbox drafts turned off (posting.TIKTOK_DRAFTS = False) at the user's request; they upload and schedule clips themselves in TikTok Studio from the Discord links and captions. Facebook via Make unchanged. TikTok secrets kept, so drafts can be turned back on by setting TIKTOK_DRAFTS = True.

## 2026-12-03
- Double Facebook post (2026-11-30 clip 4): queued runs checked out the commit they were triggered on, so the second run read a stale queue.json. Checkout now uses ref: main.
- A run hung 11+ min in apt-get (slow Ubuntu mirror). The install step now has a 10 min timeout and apt retries; a timed-out run leaves the link unlocked so the next run retries.

## 2026-12-20
- Policy filter: the Gemini prompt now lists TikTok Community Guidelines + Facebook Community Standards risks (plus misleading/graphic content) (violence/injuries, dangerous acts, smoking/drugs/gambling, sexual content, minors at risk, bullying/hate/swearing, religious/political/legal controversy, private info) and asks for 8 candidates with policy_risk (none/low/high) and score. _clean drops "high" risk, then keeps the 5 best-scored non-overlapping clips in video order. Tested offline (2 risky + 1 overlapping dropped, 5 kept).
- 2026-12-29: IqG-0De62Gg failed with "Failed to extract any player response" (second transient YouTube block after 2026-12-05). Temporary YouTube/network errors now leave the message unmarked with a "🔁 ... (try N/3)" reply so the next run retries; the 3rd failure gets the ❌. Tested offline.
