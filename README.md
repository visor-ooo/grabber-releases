<p align="center">
  <img src="icon.png" width="112" alt="Grabber">
</p>

<h1 align="center">Grabber</h1>

<p align="center">
  Paste a link, get the video. A small Windows app for saving videos from YouTube, Vimeo, Instagram, LinkedIn, Behance and hundreds of other sites.
</p>

<p align="center">
  <a href="https://github.com/visor-ooo/grabber-releases/releases/latest"><b>⬇ Download for Windows</b></a>
  &nbsp;·&nbsp; Windows 10 / 11 (64-bit) &nbsp;·&nbsp; free
</p>

---

## What it does

- **Paste and go.** Drop in one link or a whole list. Grabber cleans tracking junk out of the links, queues them and saves each video as an MP4 in the best quality available, with the thumbnail and title built in.
- **Signed in when it needs to be.** Some posts only open for logged-in people, like members-only LinkedIn posts, Instagram stories, or private Facebook and X videos. You sign in once inside Grabber, and after that it uses your login on its own. No browser extensions and no cookie files.
- **Finds videos inside pages.** Paste a Behance project and Grabber lists the videos on it (skipping GIFs). Pick the ones you want and download them all at once.
- **Explains what went wrong.** When a download fails, you get a plain sentence saying why: login needed, video removed, DRM protected, no internet, disk full. Not a wall of error text.
- **Choose the format** when you want something specific, like audio only or a smaller file.
- **History** of everything you saved, with one click to open the file or its folder.
- **Updates itself.** When there's a new version, an *Update* button shows up at the top of the app. One click and Grabber restarts on the new version.

## Install

1. Download `Grabber_x.y.z_x64-setup.exe` from the [latest release](https://github.com/visor-ooo/grabber-releases/releases/latest).
2. Run it. It installs just for your user, so it doesn't ask for admin rights.
3. If Windows shows *"Windows protected your PC"*, click **More info → Run anyway**. That warning shows up for apps that aren't sold through the Microsoft Store. Every update is signed, and Grabber refuses any file that isn't.

You only install by hand the first time. After that, Grabber updates itself.

## Supported sites

Anything [yt-dlp](https://github.com/yt-dlp/yt-dlp) supports, which is over 1,800 sites, including:

YouTube · Vimeo · Instagram · Facebook · X / Twitter · LinkedIn · TikTok · Behance · Twitch · Reddit · Dailymotion · SoundCloud · Pinterest · Bluesky · Threads · Loom · Bandcamp …

Grabber never gets around DRM. Netflix, Disney+ and similar services won't download, and Grabber says so up front.

## Privacy

- Everything runs on your computer. Grabber doesn't have a server and doesn't track you.
- Your logins stay inside the app on your PC. They're only used to talk to the site you're downloading from.
- The only things Grabber looks up online are its own updates (from this page) and yt-dlp updates.

## Built with

[yt-dlp](https://github.com/yt-dlp/yt-dlp) does the actual downloading. Grabber is the friendly window around it, and it ships the official yt-dlp build untouched.
[FFmpeg](https://ffmpeg.org) merges and converts the files, [Deno](https://deno.com) handles some newer YouTube pages, and [Tauri](https://tauri.app) is the app framework.
Platform logos come from [Simple Icons](https://simpleicons.org).

---

<p align="center"><sub>Made by <a href="https://visor.ooo">VISOR</a>. Only download things you have the right to keep.</sub></p>
