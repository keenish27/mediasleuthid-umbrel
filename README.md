# MediaSleuthID for Umbrel

MediaSleuthID works out which episode or movie each ripped video file is, and shows why. You approve each match, and only
then is the file moved to your library under its proper name. Moves can be undone.

This is a community app store with that one app. It needs umbrelOS 2.1 or later. It is an early version: try it with
copies of a few videos first.

| | |
|---|---|
| ![Five files on the Review page, each with its episode, how sure the app is, and why](mediasleuth-id/1.jpg) | ![The old name of each file beside its new name](mediasleuth-id/2.jpg) |
| **Review:** each match, and why | **New names:** checked before anything moves |
| ![Two swapped episodes on the Fix names page](mediasleuth-id/3.jpg) | ![History, with a button to undo each rename](mediasleuth-id/4.jpg) |
| **Fix names:** for a library you already have | **History:** where you undo a move or rename |

The shows in these pictures are made up.

## What it does on your computer

The work is done on your own Umbrel, and your videos never leave it. The app looks up titles on TMDB. It gets
subtitles for TV shows from Subvault, which gets the show's TheTVDB number, season and episode, never file names. If you add
a key, OpenSubtitles is the backup, and the source for movies. The app doesn't convert or change your videos. For each file it may:

- **read the subtitles in the file**, which is light work;
- **read the text on screen** in the first 5 minutes, or up to 10 if the writer and director aren't named by then. That keeps the
  processor busy for a short while;
- **listen to what is said**, up to 2 hours of it, if the file has no subtitles it can read and the other clues didn't
  settle it. This is the heaviest part by far. You can turn it off in the app's Settings, under Matching.

It works on one file at a time, and only after you press Match.

## Hardware

| | |
|---|---|
| Processor | 64-bit Intel or AMD, or 64-bit ARM such as a Raspberry Pi 4 or 5. Matching uses 2 cores at most, and gives way to other apps when the computer is busy |
| Memory | Under 100 MB while idle, often up to 1 GB while listening, and never more than 2 GB. We suggest a computer with at least 4 GB |
| Space | About 1.7 GB for the app |

**On a Raspberry Pi or another small computer** the results should be the same, but slower. Listening can take minutes for
each file on a fast computer, and much longer on a small one, so a whole season may need a night. Other apps may
feel slower meanwhile, and the computer gets warm, so good cooling helps. The ARM version passes the same tests as the
Intel one, but hasn't been tried on a real Raspberry Pi yet. If you try it, please
[say how it went](https://github.com/keenish27/mediasleuthid-umbrel/issues).

## Install

1. In Umbrel, open the **App Store**. Press the button with three dots, then **Community App Stores**.
2. Paste `https://github.com/keenish27/mediasleuthid-umbrel` and press **Add**, then **Open**.
3. Press **MediaSleuthID**, then **Install**.
4. Before you open the app, go to Umbrel's **Settings**, **App settings**, **MediaSleuthID**.
   - Under **Storage**, **Access to your folders**, choose one folder that holds both your new videos and your library.
   - Under **Advanced**, **Environment variables**, set `TZ` to your time zone, such as `America/New_York`.
   - Press **Apply and restart**.
5. Open the app. Your browser warns once on each device, because Umbrel signs its own certificate. Continue only if the
   address is your own Umbrel's.
6. Create the app's login. If you aren't signed in to Umbrel, it asks for its own password
   first, this once, so that nobody else can create the login.
7. Use the suggested Input and Finished, which the app makes inside your folder, or choose others there. Then enter a
   free [TMDB](https://www.themoviedb.org/settings/api) key. A free
   [OpenSubtitles](https://www.opensubtitles.com/en/consumers) key is optional. It helps most with movies, cartoons and
   older shows.

## Good to know

- Your keys are saved encrypted on your Umbrel. Backups don't hold what unlocks them, so after you restore one, you enter
  the keys again.
- If Firefox on an iPhone or iPad won't connect, use Safari or the Umbrel app.
- If the drive with your videos was away, connect it and restart the app.
- Forgot the app's password? In **App settings**, **MediaSleuthID**, **Advanced**, press **Open terminal** and run
  `reset-password`.

This product uses the TMDB API but is not endorsed or certified by TMDB.
