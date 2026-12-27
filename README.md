# MediaSleuthID for Umbrel

MediaSleuthID works out which episode or movie each ripped video file is, and shows why. You approve each match, and only
then is the file moved to your library under its proper name. Moves can be undone.

This is a community app store with that one app. It needs umbrelOS 2.1 or later, on a computer with an Intel or AMD
processor. It is an early version: try it with copies of a few videos first.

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
6. Create the app's login. Umbrel may ask for its own password first, this once.
7. Use the suggested Input and Finished, which the app makes inside your folder, or choose others there. Then enter your
   keys: a free [TMDB](https://www.themoviedb.org/settings/api) key, and, for better matches, a free
   [OpenSubtitles](https://www.opensubtitles.com/en/consumers) key.

## Good to know

- Your keys are saved encrypted on your Umbrel. Backups don't hold what unlocks them, so after you restore one, you enter
  the keys again.
- If Firefox on an iPhone or iPad won't connect, use Safari or the Umbrel app.
- If the drive with your videos was away, connect it and restart the app.
- Forgot the app's password? In **App settings**, **MediaSleuthID**, **Advanced**, press **Open terminal** and run
  `reset-password`.

This product uses the TMDB API but is not endorsed or certified by TMDB.
