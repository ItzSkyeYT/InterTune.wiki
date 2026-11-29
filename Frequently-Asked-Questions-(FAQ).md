<!-- wiki title: Frequently Asked Questions (FAQ) -->

# FAQ

### Q: Is InterTune safe?

InterTune is open source, so anyone can read every line of it on GitHub. F-Droid builds it from that code itself and checks it's the same app as ours, and there are no ads and no tracking.

Get it from [GitHub](https://github.com/ItzSkyeYT/InterTune/releases), [F-Droid](https://f-droid.org/packages/dev.skye.intertune/), Obtainium, the Orion Store or OpenAPK: other copies, including apps with the same name on the Play Store, aren't ours. [Why InterTune is not on the Play Store](Why-InterTune-is-not-on-the-Play-Store).

### Q: Songs stop partway through with "Source error (2004): Response code: 403"

This is the bug InterTune exists to fix, so on InterTune it should not happen.

What is going on: YouTube serves audio to different kinds of "client". A client is just what sort of app YouTube thinks is asking, like a phone, a TV or a games console. In August 2026 YouTube started demanding an extra security token from the two clients OuterTune asks as. A client that owes that token and does not send one gets about 1 MB of audio, and then the server refuses everything after it. The limit is on how much data, not how much time, so the better your audio quality the sooner the song cuts out. It works out at somewhere between half a minute and a minute of music.

InterTune adds another client, an Apple Vision Pro headset. YouTube does not demand the token from that one, so it hands over the whole track. InterTune tries it before falling back to the iPhone client that gets cut off. Downloads go through the same code, so they are fixed too. If YouTube refuses every one of those for a song, InterTune can still play it over SABR, the way YouTube's own apps stream.

Upstream OuterTune still has this. They stopped supporting YouTube Music in February 2026 and marked the error Won't Fix. Their tracking issue is [OuterTune#735](https://github.com/OuterTune/OuterTune/issues/735), which is on upstream's own tracker, not this fork's.

If you are on InterTune and still see this, please report it at [InterTune issues](https://github.com/ItzSkyeYT/InterTune/issues) and say which song it was and what Settings > Player and audio > Audio quality is set to. InterTune is made in spare time, so a reply may take a while.

### Q: I get "Sign in to confirm you're not a bot"

That check is satisfied by a visitor id, which is a token YouTube hands out to signed out visitors. InterTune asks for one the first time it needs it and then saves it. You do not need to be signed in for this to work.

If you see the bot message, check your connection and restart the app.

Behind a VPN, or on a shared connection, the player may say "YouTube wants a sign-in to play from this network", with **Log in** and **Proxy settings** beside **Retry**. Try without the VPN or on other Wi-Fi first.

If it keeps happening and you are signed in, set Settings > Player and audio > **Use my account to play** to **Only when a song is refused**. YouTube refuses some songs to anonymous requests, and this lets your account ask for those.

### Q: Age restricted songs, and songs only my account can play, still will not play

Sign in, and check Settings > Player and audio > **Use my account to play**. YouTube refuses some songs to anyone who is not signed in, age restricted ones among them.

- **Only when a song is refused**, the default, asks for a song with your account once the anonymous ways have failed. A song every other way calls unavailable is asked of your account too, before InterTune gives up on it.
- **Always** asks with your account first, for every song.
- **Never** keeps every request anonymous, so those songs fail.

Your account still has to be one YouTube lets play the song, so an age restricted song needs an account YouTube treats as an adult's. Signed out, InterTune does not try to get past an age check at all.

### Q: Can InterTune play lossless or hi-res audio?

No, because YouTube Music has none: no lossless, hi-res or Dolby Atmos. InterTune can get the best version YouTube offers. Your own FLAC and WAV files play exactly as they are. More on [Sound quality and lossless](Sound-quality-and-lossless).

### Q: Why can't I modify my synced playlist when I am logged in?

Check Settings > Account and sync > Sync mode.

- "View and change the account's YouTube Music library (read and write)" lets you change synced playlists. This is the default.
- "View the account's YouTube Music library (read only)" blocks all changes to synced playlists.
- "Off" only stops the sync that runs by itself. What you can change stays as it was before.

If you are already on read and write and still cannot edit it, the playlist itself is probably not editable. Some YouTube Music playlists cannot be changed by you at all, for example the ones YouTube builds for you.

For more about the different kinds of playlist, see [Music library](Music-library#playlist-types).

### Q: How do I scrobble music to Last.fm, ListenBrainz, LibreFM or GNU FM?

Last.fm is built in, and since 0.13 ListenBrainz is too. Connect either one, or both, in Settings > Account and sync. [Scrobbling](Scrobbling) has the steps and says what is sent.

For LibreFM or GNU FM, use a separate scrobbler app that watches whatever is playing on your phone. [Pano Scrobbler](https://play.google.com/store/apps/details?id=com.arn.scrobble) is one option.

### Q: Why is InterTune not showing in Android Auto?

Android Auto hides apps that did not come from the Play Store until you turn on a hidden setting.

1. Open Android Auto's settings and tap the version number at the bottom several times. That turns on its developer settings.
2. Open the three dots menu at the top right and tap "Developer settings".
3. Turn on "Unknown sources".

### Q: Can I install InterTune on top of OuterTune?

No. InterTune is a separate app with its own name and its own signing key, so Android treats it as unrelated to OuterTune. It installs next to OuterTune rather than replacing it, and it cannot update an existing OuterTune install.

To bring your data across, make a backup in OuterTune at Settings > Backup and restore, then restore that file in InterTune at the same place. InterTune is built on OuterTune 0.10.1, so a backup made by a much newer OuterTune may be turned away with "Could not restore incompatible database".

### Q: Does a backup keep my sign-ins?

Only if you tick them. Since 0.12.8, **Backup** in `Settings > Backup and restore` asks what goes in the file: **Library** (songs, playlists, history and stats), **Settings** (how the app looks and plays), **Playlist photos** (the covers you picked from your phone) and **Your sign-ins** (YouTube Music, Last.fm and, since 0.13, ListenBrainz). The sign-ins stay out unless you tick them, because anyone with the file could use those accounts. Restoring a backup without sign-ins keeps the ones already on the phone.

### Q: Which link does Share send?

The first time you share a song or an album, InterTune asks "Which link?":

- **YouTube Music link**, which opens in YouTube Music or in InterTune.
- **A page for any music app**, a page on intertune.app where whoever opens it picks their own app: Spotify, Apple Music, Deezer and others.

Since 0.12.7, a song shared as InterTune's page shows its name and cover in chat apps.

Your pick is kept for later shares. Change it any time at Settings > Library and content > **Links you share**. If you back out of the question, nothing is shared and the next share asks again.

Someone who has InterTune and taps a page link in a chat goes straight to the song in the app, on its album. Everyone else gets the page.

Making the page link sends nothing anywhere. The song's name and artists travel inside the link, and the page looks the song up from the phone or computer of whoever opens it.

### Q: Where does the name InterTune come from?

It is the intersection of the two apps it comes from: InnerTune ∩ OuterTune. InnerTune, by Zion Huang, came first. OuterTune, by Michael Zh and Davide Garberi, was built on it, and InterTune is built on OuterTune.

### Q: Who makes InterTune?

Mel Boro (ItzSkyeYT on GitHub), with help from the people who [send code](https://github.com/ItzSkyeYT/InterTune#contributors), translate it and report what breaks.

### Q: Is there an iPhone or computer version?

No. InterTune is an Android app, for Android 7.0 or later. There is no iPhone, iPad or computer version.

### Q: Is InterTune free?

Yes: free, with no ads and nothing to buy. If you want to give something back, you can donate on InterTune's Ko-fi at [ko-fi.com/intertune](https://ko-fi.com/intertune), by card or PayPal, or through [GitHub Sponsors](https://github.com/sponsors/ItzSkyeYT). Prefer crypto? Message the owner of [InterTune's Discord](https://discord.gg/68jmqhMjXk). Donors who agree are thanked in the app and in the [README](https://github.com/ItzSkyeYT/InterTune#donors).

### Q: How can I help?

- Translate it into your language on [Weblate](https://hosted.weblate.org/engage/intertune/).
- Report what breaks on [GitHub](https://github.com/ItzSkyeYT/InterTune/issues), or on [Discord](https://discord.gg/68jmqhMjXk).
- Share ideas in #feature-requests on Discord, after a look at the [Roadmap](https://github.com/ItzSkyeYT/InterTune#roadmap).
- Star [InterTune on GitHub](https://github.com/ItzSkyeYT/InterTune): it helps people find the real one.

### Q: Do I need to sign in?

No, everything works without an account. Signing in is optional, and there is a small chance that YouTube restricts or closes an account used with InterTune.

### Q: Does Last.fm still work after 1 December 2026?

Yes. Scrobbling and now playing stay free, and your account stays connected. Only Last.fm's similar songs need a paid plan from that day, so similar songs come from YouTube alone.

### Q: How do I listen with friends?

With [Listen together](Listen-together), since 0.13. Tap **Listen together** on Home or in the player's three dots menu, tap **Start a room**, and share its link, code or QR code. Everyone needs InterTune 0.13 and Android 8 or newer.

### Q: Can I cast to a TV, a speaker or AirPlay?

Yes: to Chromecasts and Google TV, DLNA TVs and speakers, FCast receivers, and since 0.13 AirPlay speakers. HomePods, newer Apple TVs and Macs aren't in the list yet, because they don't play what InterTune sends. [Casting and AirPlay](Casting-and-AirPlay) has more.

### Q: Can I download songs as MP3, or to a folder?

Yes, since 0.13 as MP3, M4A, FLAC or WAV, with the title, artist and cover inside. Only WAV can't hold a cover. First set Settings > Storage and downloads > **Where downloads go** to **In a folder**, then pick a **File format**. More on [Downloading songs](Downloading-Songs).

For songs you've already downloaded, use **Export to folder** in their menu.

### Q: How do I block an artist, or stop a song from coming back?

**Block artist** and **Don't play this song** are in a song's menu, since 0.13. What each one does, and how to undo it, is on [Music library](Music-library#blocking-an-artist).

### Q: What is InterTune Recap, and when does it come out?

It's your year in music, worked out on your phone without uploading your listening. It opens from 2 December. Opening it is counted only if **Count this install** is on. More on [InterTune Recap](InterTune-Recap).

### Q: Why can't I see the download progress or the sleep timer's countdown?

They are notifications, and Android 13 and newer only show them if you allow InterTune to send notifications. [Troubleshooting](Troubleshooting#no-download-progress-or-sleep-timer-countdown) says where to allow them.

### Q: Why are the songs on my phone missing, or not playing?

InterTune needs Android's permission to read your music. Allow **Music and audio** (**Files and media** or **Storage** on Android 12 and older) in Android's settings for InterTune, under Permissions, then scan again in Settings > Local media. More on [Local media](Local-Media#allowing-access-to-your-music).

### Q: How do I change the app's language?

Settings > Library and content > **App language**, since 0.13. It switches the whole app straight away. Languages still mostly in English say "Partly translated", and anyone can help with them on [Weblate](https://hosted.weblate.org/engage/intertune/). **YouTube Music language**, under it, is the language YouTube's own titles come in.

### Q: Can I bring my music from Metrolist, Spotify or another app?

Yes. Settings > Backup and restore has **Import from Metrolist**, for a whole Metrolist library since 0.13, and **Import from another app**, for playlists from Spotify, Apple Music and others. [Backup and import](Backup-and-import) has the steps.
