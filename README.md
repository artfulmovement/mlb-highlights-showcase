# MLB Highlights

Daily highlight videos for Japanese and Korean MLB players, made and published by a pipeline.

![Japanese season home run recap thumbnail](assets/jp-every-home-run-thumbnail.jpg)

Two YouTube channels run on it: [@mlbjapandaily](https://www.youtube.com/@mlbjapandaily) and [@mlbkoreadaily](https://www.youtube.com/@mlbkoreadaily).
The source code is private. This repo shows what it does and how it works.

## The problem

Fans in Japan and Korea want every game of their players, in their own language.
MLB's own feeds are in English and cover one player and one game at a time.
Doing this by hand for a dozen-plus players on two channels is a full-time daily job.

## How it works

A scheduler reads the free MLB Stats API and matches each day's games to a list of tracked players.
A game monitor waits for final status, then writes each player's box score line.
Pitchers who never entered the game are marked and skipped.
A stats step adds season totals, milestones and Statcast data, then builds a prompt.
Claude writes the script: English narration with Japanese or Korean subtitles, led by the strongest hook of the day.
ElevenLabs voices it, and ffmpeg plus headless Chromium render vertical and widescreen cuts.
Every video waits in a Telegram approval queue before a publisher posts it to YouTube, Instagram, Facebook and TikTok.
launchd jobs on a Mac mini run the whole day, with health checks and a watchdog around them.

```mermaid
flowchart LR
  A["MLB Stats API"] --> B["Game monitor"]
  B --> C["Stats and Statcast"]
  C --> D["Claude script"]
  D --> E["ElevenLabs voice"]
  E --> F["ffmpeg and Chromium render"]
  F --> G["Telegram approval"]
  G --> H["YouTube, Instagram, Facebook, TikTok"]
```

## Screens

Korean season recap title card over game footage:

![Korean season recap title card](assets/kr-season-recap-title-frame.jpg)

Korean extra-base hits recap thumbnail:

![Korean extra-base hits thumbnail](assets/kr-extra-base-hits-thumbnail.jpg)

## Stack

Python, SQLite, ffmpeg, Playwright with headless Chromium, Pillow, numpy, Claude API, ElevenLabs, MLB Stats API, Baseball Savant, YouTube Data API, Instagram and Facebook Graph API, TikTok API, Telegram Bot API, Cloudflare R2, launchd.

## Scale

Counted on 2026-12-03.

| | |
| --- | --- |
| Public uploads | 786 (Japan: 397 Shorts, 141 videos. Korea: 161 Shorts, 87 videos) |
| First public post | 2026-06-14 |
| Commits | 2,596 since 2026-05-07 |
| Code | 289 Python modules, about 130,000 lines |
| Tests | 5,109 test functions in 322 files |
| Scheduled jobs | 21 launchd jobs, daily run at 08:00 Pacific |

## What was hard

**The approval image had to match the shipped video.**
Early review sheets were built from templates, and they drifted from the real render.
Now every review frame, including frame one, is pulled from the final .mp4 at real segment boundaries.

**Leaving a paid renderer in 19 days.**
The hosted video renderer was cancelled with a hard stop three weeks out.
Every video and still was ported to local ffmpeg and Chromium, checked element by element against the old output before each series switched over.

**A stale process held a post for two weeks.**
The approval listener kept running old code and kept re-holding one video on a bug already fixed.
The health check now restarts it once a day when its code is stale, and waits if anything is mid-publish.

## Status

Live since June 2026. The season is over, so the channels now run season recaps and montages on a drip.
