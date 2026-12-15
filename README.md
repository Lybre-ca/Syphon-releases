# Syphon Help

*[Version française](AIDE.md)*

Syphon is a Mac app that saves the videos, images and audio from a web page. Paste a link, click **Analyze**, then **Download** or **Record** what you want.

**[Download Syphon](https://github.com/Lybre-ca/Syphon-releases/releases/latest/download/Syphon.dmg)** · macOS 14 Sonoma or later · [All versions](https://github.com/Lybre-ca/Syphon-releases/releases)

## Installing

1. Download **Syphon.dmg** from the link above and open it. A window shows **Syphon** and your **Applications** folder.
2. Drag **Syphon** onto **Applications**. If you open Syphon from anywhere else (the disk image, or your Downloads folder), it offers to move itself there: click **Move to Applications**. That's where it can keep itself up to date.
3. Open Syphon from your Applications folder. The first time, macOS says it can't verify the app. Click **Done**, then go to **System Settings › Privacy & Security**, scroll down and click **Open Anyway** next to Syphon. You only do this once.

Syphon updates itself. When a new version is out, it tells you when you open it. Click **Install Update** and it restarts on the new version. You can also check any time with **Syphon › Check for Updates…**.

Each version on the [releases page](https://github.com/Lybre-ca/Syphon-releases/releases) also has a **Syphon.zip**: that's the file Syphon's updates use. To install, take **Syphon.dmg**.

## What Syphon can get

- **Files and streams.** Videos, images and audio that the page loads directly, including streaming video, saved at full quality.
- **Sites like YouTube and Vimeo.** Syphon uses a tool called yt-dlp, which knows how to get videos from [many sites](https://github.com/yt-dlp/yt-dlp/blob/master/supportedsites.md).
- **Pitch, Instagram and Pinterest.** Every video in a Pitch presentation, and whole Instagram posts and Pinterest boards.
- **Players that can't be downloaded.** Syphon plays the video in its own window and records it. Recording takes as long as the video, and you can keep working meanwhile.
- **Google Slides, Docs and Sheets.** The original images and videos inside, for files you can open.
- **Figma files.** The original images used in the file.

Files go to **Movies › Syphon**, in a folder per site. Change that in **Syphon › Settings › General**.

## What Syphon can't get

- **Protected video** (Netflix, Disney+, most paid streaming). Syphon shows these as **Protected** and won't record them.
- **Pages you can't open yourself.** If a page needs you to sign in, sign in in Syphon's page window first (the pane on the right), then click **Analyze** again.
- **Live streams** that never end. Recording stops when the video ends.

Only save what you have the right to use.

## Common problems

**Recording doesn't start, or asks for Screen Recording.**
Syphon needs permission to record its own player window. Go to **System Settings › Privacy & Security › Screen & System Audio Recording** and turn on **Syphon**. If macOS asks, choose **Quit & Reopen**. If it's already on and recording still fails, use **Settings › Troubleshooting › Reset Permission…**, then allow it again.

**"Couldn't get the download tools."**
The first time it needs them, Syphon downloads two tools, yt-dlp and ffmpeg. That needs an internet connection. Click **Retry** in the banner, or wait and try again later. Until then, Syphon can still save direct files and record.

**A site that used to work stopped working.**
Sites change often. Go to **Syphon › Settings › Troubleshooting** and click **Update Download Tools**, then try again. Syphon also does this by itself once a day.

**A page shows nothing, or the wrong account.**
Look at the page in Syphon's page window. If it asks you to sign in or accept cookies, do that, then click **Analyze** again. To sign out of everything, use **Settings › Troubleshooting › Clear Website Data…**.

**Syphon quit unexpectedly.**
The next time you open it, Syphon offers to send the crash report. Please do: it's how crashes get fixed.

## Reporting a problem

- When a download fails, click **Report this** next to the error.
- For anything else, use **Help › Report a Problem…**.

Either way, Syphon opens an email with the details filled in: what failed, the Syphon and macOS versions, and a recent log. You see everything before it's sent, and you can remove anything you don't want to share. If you don't use the Mail app, Syphon copies the report so you can paste it into any email.
