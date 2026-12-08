# Liri Media Player – User Guide

*[Deutsche Version](ANLEITUNG.html)* · Version 1.6.0 (December 2026)

For Fire TV, Android TV, Google TV and Android (phone/tablet). The app contains **no channels and no content** – you use the login details of your own provider.

**Contents:** [Install](#1-install) · [Set up](#2-set-up) · [Overview](#3-overview) · [Live TV](#4-live-tv) · [TV guide](#5-tv-guide) · [Movies & Series](#6-movies--series) · [My List & Search](#7-my-list--search) · [Phone & Tablet](#8-phone--tablet) · [Settings](#9-settings) · [Parental control](#10-parental-control) · [Updates & problems](#11-updates--problems)

---

## 1. Install

**Android TV, Google TV, phone, tablet – Google Play**
[Liri Media Player on Google Play](https://play.google.com/store/apps/details?id=ch.leo.iptvplayer) – or search the Play Store for **"Liri Media Player"** → **Install**.

**Fire TV – Amazon Appstore**
1. Open **Search** (magnifier) on your Fire TV.
2. Type **"liri"**.
3. Select **Liri Media Player** → **Download**.

On the web: [Liri Media Player on the Amazon Appstore](https://www.amazon.com/dp/B0HPCPWDMG)

> **Using the earlier APK version (beta)?**
> Google Play: just install – the app is updated, your playlists and settings stay.
> Amazon: first *Settings → Backup → Save backup*, uninstall the old version, install the store version and *Load backup*.

---

## 2. Set up

On first start the home screen shows where to add a playlist (**+ Add playlist**):

- **Xtream login:** server address, username and password from your provider. This gives you live TV, TV guide, **movies and series**. You can show the password while typing (eye icon).
- **M3U link:** a link starting with `http`. Movies and series appear as groups in the channel list.

→ **Load**. The first load of movies and series takes a moment.

Several playlists: *Settings → Playlists* (OK = switch, long OK = remove). For Xtream logins the **expiry date** of your account is shown there.

---

## 3. Overview

Top bar:

| | |
|---|---|
| **Home** | Continue watching, Recently added, top rows and rows by genre (configurable) |
| **Live TV** | channels by category |
| **Movies** / **Series** | by category and genre |
| **Search** | channels, movies and series |
| **My List** | watchlist and favourite channels |
| **Settings** | ⚙ |

**Remote basics**
- **OK** = open / play · **long OK** = menu for the item (My List, move, hide, other language …)
- **Left** at the start of a row = category list
- **Back** = always returns where you came from, with the selection on the starting point · on Home **Back twice** = exit
- **Hold ↑** = jump to the top of the list

**Fire TV / Google TV home screen:** movies and episodes you started appear in the device's **"Continue watching"** row and open directly in Liri.

---

## 4. Live TV

**Full screen (default keys)**

| Key | Function |
|---|---|
| **OK** | info bar · **long OK** = TV guide over the running channel |
| **Left** | channel list |
| **Up / Down** | change channel (zapping) |
| **Long Up** | info about the current programme |
| **Right** / **⏪** | last watched channel |
| **⏯** | pause / resume (live pause) |
| **⏩** | TV guide |
| **Digits** | enter a channel number |
| **☰ Menu** | playback menu: audio track, subtitles, aspect ratio, sleep timer |
| **Back** | channel list · **long Back** = live TV overview |

All keys can be changed: *Settings → Live TV → Key mapping*.

**In the channel list**
- **⏩ / ⏪** (or **Right** in the list) = jump to the next / previous initial letter.
- **Long OK** on a channel: add to "My List" · set as **start channel** (plays when the app opens) · move · hide.
- Channels without a logo show a coloured abbreviation. Provider separator entries show the Liri logo.
- If the same channel exists several times (e.g. HD/FHD), "Also in:" shows the other versions.
- Coming back from the categories puts you on your running channel again.

**Categories – long OK:** add to "My List", set as start category, move, hide, lock (PIN).
Manage all groups at once: *Settings → Live TV → Manage groups* (OK = visible → hidden → locked, long OK = move).

**On-screen hints:** if a channel delivers no sound or only sound, Liri shows a hint. On reception problems a small window appears – Back hides it, zapping still works.

**"Still watching?"** After 4 hours without input Liri asks – if you press nothing, playback stops and TV and device can go to sleep.

---

## 5. TV guide

- Open: **⏩** in full screen, **long OK** on the running channel, from the info bar or from the channel list. Live TV keeps playing behind it.
- **⏩ / ⏪** = 2 hours forward / back. The time marker shows the current time.
- **OK** on a later programme = **🔔 reminder** (1 minute before start) · OK again = remove · **long OK** = watch the channel.
- No or wrong guide? *Settings → Live TV → Reload TV guide* or *Shift TV guide*; you can also enter your own XMLTV address.

---

## 6. Movies & Series

- **OK** on a cover = details page: **Play**, **From the start**, **Watchlist**, **Languages / versions**, for series seasons and episodes (Up goes to the seasons first).
- **Long OK** on a cover = watchlist, remove from history, other language/version.
- **Long OK** on a row title or category = **filter** (genres, rating from ★, languages).
- Descriptions are shown in the app language (where available).

**During playback**

| Key | Function |
|---|---|
| **Left / Right** | seek (step size in settings) |
| **⏪ / ⏩** | big jumps back / forward |
| **⏯** / **OK** | pause / show bar |
| **Up** | bar, Up again = info about the movie/episode |
| **Down** (2×) | recommendations and similar titles (your language first) |
| **☰ Menu** | audio track, subtitles (incl. size), aspect ratio, sleep timer |

- **Skip intro** (series): "OK = skip intro" appears bottom right. Optionally automatic per series.
- **Next episode** starts automatically (configurable). The audio track and subtitles you choose apply to all episodes of the series.
- Progress is saved → **Continue watching** row on Home.

**Titles that don't work**
- Liri detects movies and series that don't play at your provider and **hides them** (can be turned off: *Settings → Movies & Series → Hide broken movies/series*).
- If a version fails, Liri automatically starts another one **in the same language**. Broken episodes are marked.
- New titles are checked in the background (paused while playing). *Recheck everything* also checks hidden titles again (takes hours).
- If something still won't play: try **Other version** or **Open in another app**.

**Watch Party – watch together** (from 1.6.0)
- Everyone watches with **their own playlist** on their own device – Liri only syncs play, pause and position. The title must be in everyone's playlist.
- **Start:** play a movie or episode → in the bar select **👥 Watch-Party** → *Start Watch-Party* → send the **6-digit code** to your friends.
- **Join:** in Liri select the **Liri logo** at the top left → *Join Watch-Party (code)* → enter the code → *Join*. Liri opens the title at the same position.
- During the party: reactions (emojis), *☕ Short break?* (break request to everyone), *Ready?* check, and *Offset ±5 s* for a different version.
- The host decides whether guests may control playback (*Settings → Watch-Party*) and can remove guests.
- Privacy: only display name, title ID, position and reactions are sent to the other participants – no stream addresses, no login details.

---

## 7. My List & Search

- **My List:** watchlist (movies & series) and favourite channels. Add with **long OK** → "Add to My List" or "+ Watchlist".
- **Search:** finds channels, movies and series at once. Each title appears only once – other languages with **long OK**. Your recent searches appear below the search field.

---

## 8. Phone & Tablet

**Live TV**
- Swipe **up / down** = change channel · **left** = last channel · **right** = channel list
- Tap = info bar · long press right = programme info · long press left = live TV overview
- In portrait the picture is on top, the list below; tap the picture = full screen.

**Movies & Series**
- Tap = bar on/off · double tap left/right = seek back/forward · double tap centre = pause
- Swipe horizontally = seek · swipe vertically on the left = **brightness**, on the right = **volume**

**Everywhere**
- Double tap on an empty area = Back · swipe from the left edge = category list
- Close a window: tap outside it or Back.

---

## 9. Settings

Settings are grouped in four blocks:

| Section | What you can set |
|---|---|
| **Controls & appearance** | |
| General | app language (24 languages, Arabic and Hebrew right-to-left), start screen, start channel, **autostart** on power-on, **key sounds**, screensaver |
| Appearance | design & themes (own colours, font and cover size, focus style, transparency) |
| Clock & time zone | time zone, show clock, size, position, visibility |
| **TV & movies** | |
| Live TV | zapping delay, manage groups, **key mapping**, TV guide (reload, shift, own address) |
| Movies & Series | next episode automatically, seek steps, "watched" from, skip intro, **hide / check broken titles**, overlays on covers, home rows |
| Language & subtitles | preferred audio track, subtitles, subtitle style, description language |
| Picture & sound | default aspect ratio, auto frame rate (against stutter), audio decoder, technical info |
| **Account & data** | |
| Playlists | switch, add, refresh (also automatically), expiry date |
| History | clear recently watched channels, movies and series |
| Parental control | PIN, locked categories |
| Backup | save / load (favourites, orders, watchlist, settings, playlists) – login details only encrypted with your own password, or left out; also on boxes without a file picker |
| **Help & info** | |
| About / Legal | version, updates, privacy, licences |
| Report a problem | note and technical log to the developer |

**Stutter?** Turn on *auto frame rate*; for sound problems set the *audio decoder* to "Automatic" or "Always software" (takes effect after restarting the app).

**Screensaver:** only appears when nothing is playing (menus, pause) – shows covers from your movies and series.

---

## 10. Parental control

1. *Settings → Parental control → **Set PIN*** (4 digits).
2. Lock categories (live TV, movies, series): under "Manage locked categories" or **long OK** on the category → **Lock**.
3. Locked categories show a 🔒 and only open after entering the PIN.

Without a PIN nothing can be locked.

---

## 11. Updates & problems

- **Updates** arrive automatically via Google Play or the Amazon Appstore. Manually: *Settings → About / Legal → Check for update*.
- **Report a problem:** *Settings → Report a problem* – briefly describe what doesn't work → **Send**. App version, device model and a technical log are sent – **no login details**. Optionally an e-mail address for questions.
- **After a crash** the app asks on the next start whether it may send the report. Optionally "Send automatically in future".
- **Backup:** before switching devices *Save backup* – on the new device *Load backup*.
  When saving, choose **"With password"** (login details and PIN are encrypted with your password – you are asked for it when loading) or **"Without login details"** (only settings, favourites and watchlist; enter your login details again afterwards). Without the password the login details cannot be restored.

**FAQ**
- *No movies/series?* These are only available with an Xtream login.
- *No TV guide?* *Settings → Live TV → Reload TV guide*; if the time is off: *Shift TV guide*.
- *A channel doesn't play?* Choose another version of the channel ("Also in:") – often it's the provider.
- *Liri starts on Home after a long break?* That's intended: after longer standby Liri may start fresh to stay smooth.

---

Contact: **mediaplayerliri@proton.me** · © Liri Media Player
