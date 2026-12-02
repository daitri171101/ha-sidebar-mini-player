# 🎵 ha-sidebar-mini-player - Your Music, Always in the Sidebar

[![Download ha-sidebar-mini-player](https://img.shields.io/badge/⬇%20Download-ha--sidebar--mini--player-ff4f81?style=for-the-badge&logo=homeassistant&logoColor=white)](https://github.com/daitri171101/ha-sidebar-mini-player/releases)

A now-playing mini media player that docks right into your Home Assistant sidebar on every single page. No dashboard editing, no YAML, no fuss. It finds whatever is playing in your home — Music Assistant, Apple TV, Sonos, Spotify, Cast, or Kodi — and shows it with artwork, play/pause, skip, volume, and a swipe to make it go away.

## ✨ What This App Does

ha-sidebar-mini-player is a small companion panel for Home Assistant. Once it is running, a compact media card appears in the sidebar of your Home Assistant interface. That card follows you around: open your lights page, your climate page, your security page — the mini player is still there.

It automatically detects any `media_player` entity that is currently active. You do not have to tell it which speaker to watch, and you do not have to list your devices anywhere. If something in your home starts playing music or video, the mini player wakes up and shows you what it is.

Everything happens on your own home network. Your music never leaves your house.

## 🚀 Getting Started

Getting the mini player onto your system is a short, three-part job. Read the whole section once before you start, then work through it step by step.

[![Download ha-sidebar-mini-player](https://img.shields.io/badge/⬇%20Get%20the%20Latest%20Release-22c55e?style=for-the-badge&logo=github&logoColor=white)](https://github.com/daitri171101/ha-sidebar-mini-player/releases)

### Step 1 — Visit the Download Page

Visit this link to download the application:

https://github.com/daitri171101/ha-sidebar-mini-player/releases

A page will open showing a list of releases. The newest one is always at the top. Look for the heading marked "Latest" — that is the one you want. Do not pick an older release unless someone helping you specifically tells you to.

### Step 2 — Save the Release File

In the "Assets" area of the latest release, you will find the downloadable file for the mini player. Click it, and your browser will save it to your Downloads folder. On Windows this is usually `C:\Users\YourName\Downloads`.

If a small bar appears at the bottom of your browser asking what to do with the file, choose "Save" or "Keep". Browsers sometimes flag files they have not seen before — that is normal for a brand-new plugin release.

### Step 3 — Add It to Home Assistant

Open your Home Assistant page in a browser on the same Windows computer. Go to **HACS** in the sidebar, open the menu (the three dots in the top right), and choose **Custom repositories**. In the window that appears, paste the address of the project:

`https://github.com/daitri171101/ha-sidebar-mini-player/releases`

Set the category to **Dashboard** (sometimes shown as **Lovelace** or **Frontend**), then confirm. The mini player now appears in your HACS search results. Open it and click **Download**.

### Step 4 — Restart Home Assistant

When the download finishes, HACS will ask you to restart Home Assistant. Click the restart button it offers, then wait about a minute. Your Home Assistant page will reload on its own.

### Step 5 — Refresh Your Browser

After the restart, close the Home Assistant tab in your browser completely and open it again. This clears the old cached version of the interface so the new sidebar item can appear. Hard-refresh with **Ctrl + F5** if you want to be extra sure.

That is it. The mini player is now part of Home Assistant and will load automatically on every page from now on.

## 🎛️ Using the Mini Player

The docked panel is designed to be used with a thumb on a phone and a mouse on a desktop, so the controls are large and simple.

When a media player in your home starts playing, the mini player appears with the album art, the track title, and the artist name. A progress bar runs along the bottom so you can see how far into the track you are.

- **Play / Pause** — the big centre button stops and starts playback instantly.
- **Skip** — the arrows on either side jump to the next or previous track.
- **Volume** — drag the slider to raise or lower the volume on the active speaker.
- **Swipe to dismiss** — on a touchscreen, swipe the card sideways and it slides away. It comes back the next time something starts playing.
- **Switch devices** — if more than one thing is playing in your home, tap the device name to move between them.

If nothing is playing anywhere in your home, the mini player stays quietly out of the way. It does not take up space and it does not show an empty black card.

## 🎨 Features at a Glance

- **Zero configuration.** Install it and it works. There is no settings page to fill in and no device list to maintain.
- **Automatic detection.** Any `media_player` entity is picked up the moment it becomes active.
- **Artwork support.** Album covers and video thumbnails are displayed when the source provides them.
- **Sidebar docking.** The panel lives in the Home Assistant sidebar, so it is available on every page without editing a single dashboard.
- **iOS app friendly.** The layout is sized for the Home Assistant companion app on iPhone and iPad, with safe spacing around notches and home indicators.
- **Swipe to dismiss.** Clear the card with a gesture and it returns automatically on the next playback.
- **HACS plugin.** Updates arrive through HACS like any other integration, so you can keep it current in one click.
- **Works offline.** All communication stays inside your local network.

## 📱 Works With Your Devices

The mini player does not care which brand you own. It listens for standard Home Assistant media players, which covers the most popular platforms in home automation:

- Music Assistant
- Apple TV and AirPlay speakers
- Sonos
- Spotify
- Google Cast and Chromecast
- Kodi

If a device shows up in Home Assistant as a media player, the mini player can control it.

## 🖥️ Running on Windows

You do not install anything on Windows itself. The mini player runs inside your Home Assistant system, and your Windows PC simply opens Home Assistant in a browser — Microsoft Edge, Google Chrome, or Firefox all work fine. A screen resolution of 1280 × 720 or higher gives you the most comfortable layout, and a modern browser from the last two years is recommended.

For the smoothest experience, keep Home Assistant and your Windows computer on the same home network.

## ❓ Frequently Asked Questions

**Do I need to edit any files?**
No. Everything is done through the Home Assistant and HACS menus.

**The sidebar item is not showing. What should I check?**
Restart Home Assistant once more, then fully close and reopen your browser tab. Cached pages are the most common reason a new sidebar item appears late.

**Will it show a player that is paused?**
The panel appears when a player becomes active. A paused track usually stays visible so you can resume it, and it fades away when playback ends.

**Does it slow down Home Assistant?**
No. It is a lightweight front-end panel that only reads the media player state that Home Assistant already tracks.

**Can I hide it on some pages?**
The default behaviour is to show on every page. Removing it is as simple as swiping or dismissing the card; it returns when new playback begins.

**Will it work on my phone?**
Yes. The layout is built for the Home Assistant mobile app, including iPhone and iPad.

## 🛠️ Troubleshooting

If the panel does not appear after installation, work through these in order:

1. Confirm the restart completed. The Home Assistant interface should have reloaded by itself.
2. Force-refresh the browser with **Ctrl + F5** on Windows.
3. Start playback on any media player in your home and wait a few seconds.
4. Check that the device you are playing on appears as a media player entity in Home Assistant.
5. Clear the browser cache if the old interface still loads.

If the artwork is missing for one particular device, that device is simply not sending cover images to Home Assistant. Playback controls will still work normally.

## 🔄 Keeping It Updated

Open HACS, find ha-sidebar-mini-player in your installed list, and click **Update** when a new version is offered. Restart Home Assistant afterwards, then refresh your browser. Updates bring new device support and layout fixes, so it is worth checking once a month.

## 💬 Getting Help

If something does not behave as described, open the releases page and look at the notes for the version you installed. Many common questions are answered there. When reporting a problem, mention your Home Assistant version, the type of device you were playing on, and what you expected to see.

[![Download ha-sidebar-mini-player](https://img.shields.io/badge/⬇%20Download%20Now-6366f1?style=for-the-badge&logo=github&logoColor=white)](https://github.com/daitri171101/ha-sidebar-mini-player/releases)

Keywords: airplay, apple-tv, chromecast, hacs, hacs-dashboard, hacs-plugin, home-assistant, home-assistant-frontend, home-automation, homeassistant, kodi, lovelace, media-player, mini-player, music-assistant, now-playing, sidebar, smart-home, sonos, spotify