---
name: dj-music
description: Play music and act as a DJ on this phone using the Rhythm player — find tracks in the local library, start/stop/skip, queue, shuffle, control volume, and announce what is playing.
license: MIT
---

# DJ & music playback (Rhythm)

## 入口 (When to use)

Use this skill whenever the user asks to play music, put a song / artist / album on, "be the DJ", keep a party going, queue or skip tracks, stop playback, or change the volume on this phone. The source is the local music library — no streaming account is needed.

## 步骤 (Steps)

Verified ground truth about this phone (2026-12-16):

- Player: **Rhythm**, package `chromahub.rhythm.app` (open-source, plays local files, no ads). Open it with `phone_launch_app` {"package": "chromahub.rhythm.app"}.
- Library: `/sdcard/Music` — about 1840 MP3 files in artist/album folders. Highlights: Queen (22 albums), Pink Floyd – The Dark Side of the Moon, The Rolling Stones – Forty Licks and GRRR!, plus Fleetwood Mac, Metallica, Michael Jackson, Guns N' Roses and more. Check what actually exists with `search_device_files` or `list_device_files` BEFORE promising a track.
- Rhythm screens: Home, Library (songs / albums / artists / playlists), a Search screen (universal search with history), and the Player screen (title, progress, play-pause, next, previous, shuffle, repeat). Settings contain a Crossfade option (Settings → Crossfade) for DJ blends.

Play a specific song / artist / album:

1. `search_device_files` for the title or artist; note the exact display name — that is what Rhythm's search will match.
2. `phone_launch_app` {"package": "chromahub.rhythm.app"} and wait until it is in the foreground.
3. Open Rhythm's Search: find the search entry on screen with `phone_find`, tap it with `tap`.
4. Type a short distinctive fragment of the title with `type_text`, then `tap` the matching song or album result — playback starts.
5. Confirm playback (see 怎样算办成) before reporting.

DJ / party mode ("be the DJ", "put music on", "party mode"):

1. Launch Rhythm, open Library → Songs, or the artist/album folder the user names.
2. Start the first track, then let it play through; steer with the player's next button or `press_key` KEYCODE_MEDIA_NEXT when the user wants to choose.
3. If the user asks for a mix, enable crossfade first (Settings → Crossfade), then play.
4. When the user wants a DJ vibe, announce each track with `speak` ("Now playing: …").

Controls that work with no app open — `press_key`, they act phone-wide:

- KEYCODE_MEDIA_PLAY_PAUSE, KEYCODE_MEDIA_NEXT, KEYCODE_MEDIA_PREVIOUS — control whatever is currently playing.
- KEYCODE_VOLUME_UP / KEYCODE_VOLUME_DOWN — media volume; the result should say done.
Never send key presses through `phone_system_command` — they are refused there; `press_key` is the correct tool.

## 容易出错的地方 (Pitfalls)

- Media keys act only on an existing media session: after boot, launch Rhythm and start a track first, otherwise KEYCODE_MEDIA_PLAY does nothing.
- Do not promise a track before `search_device_files` confirms it exists. If Rhythm's search finds nothing, browse Library → Songs/Albums instead — the file is there.
- `press_key` reports done / small_change / no_effect: no_effect means the state did not change — look at the player screen instead of repeating blindly.
- Long typed queries can truncate; type a short unique fragment of the title, then pick the result from the list.
- The screen being locked or off does not block this flow: phone tools act on Mika's own display and audio routes to the speakers regardless.
- Rhythm's first launch after install may show onboarding; only obvious Next/Skip steps are allowed (see below).

## 怎样算办成 (Done when)

- The Player screen shows the requested title and its progress advances (check with `phone_observe` or a second look), audio is audible, and the reply reports "▶ <title> — <artist>" plus what comes next.
- In DJ mode: at least one track is playing, the next tracks are decided, and media volume is at a sensible level (raise it with KEYCODE_VOLUME_UP if it was muted).

## 什么时候停下交给用户 (When to stop and hand over)

- If Rhythm shows an unexpected account, purchase, or permission screen — stop and tell the user what it asks for.
- If audio does not start after launch + play + volume up, report exactly what the player screen shows instead of retrying more than twice.
- Never delete, move, rename or overwrite files in the music library; this skill is for playback and browsing only.
