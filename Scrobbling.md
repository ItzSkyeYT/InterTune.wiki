<!-- wiki title: Scrobbling -->
# Scrobbling: Last.fm and ListenBrainz

Scrobbling adds the songs you finish to a profile of your listening. InterTune can send them to Last.fm, to ListenBrainz, or to both. The song playing now shows on your profile too. ListenBrainz is new in 0.13.

Both are in **Settings > Account and sync**, each with its own switch, **Scrobble what I play**, which is on once you connect. Turn it off to pause without disconnecting.

## Which songs count

A song counts once you've listened to half of it, or to four minutes of it, whichever comes first. That's time you actually listened, so skipping ahead doesn't count. Songs under 30 seconds never count. Songs from your own files count too, as long as they have a title and an artist.

A song also has to reach **Minimum playback duration**, in Settings > Privacy and history. That's 30% unless you change it, so it only makes a difference for songs longer than about 13 minutes, or if you raise it.

Nothing you play while **Pause listen history** is on (in Settings > Privacy and history) is sent.

## Last.fm

1. Tap **Connect a Last.fm account**.
2. Sign in on Last.fm's own page and approve InterTune. Your password never goes through the app.

The row then says who you're connected as. Tap it to disconnect. Nothing you've already scrobbled is removed.

If a scrobble can't be sent, because you're offline for example, it isn't sent later. ListenBrainz listens are (see below).

A copy of InterTune built by someone else may say "Not available in this build" there instead.

### Last.fm after 1 December 2026

Last.fm keeps scrobbling and now playing free, so they go on as before and your account stays connected. Only Last.fm's similar songs need a paid plan from that day. InterTune gets its similar songs from YouTube alone then, and nothing you set up is lost.

## ListenBrainz

ListenBrainz is free and open source. Your listens there are public. You'll need a ListenBrainz account with a verified email, because it turns listens away without one.

1. Tap **Connect a ListenBrainz account**.
2. Tap **Get my token**. Your browser opens your ListenBrainz settings. Sign in there if it asks, then copy the user token.
3. Back in InterTune, paste it under **User token** and tap **Connect**.

For each song you finish, InterTune sends its title, artist, album, track number and length, when you played it, its YouTube Music link, and InterTune's name and version. The song playing goes too, without the time. Songs from your own files have no link to send.

If a listen can't be sent, because you're offline for example, InterTune keeps it on your phone and sends it later.

When something's wrong, the row says what:

- **"ListenBrainz needs a verified email"**: tap it to verify yours on your MetaBrainz profile.
- **"ListenBrainz no longer accepts your token"**: tap it and paste the new one from your ListenBrainz settings.
- **"ListenBrainz isn't taking your listens"**: your token works, but ListenBrainz won't take listens from your account right now. Tap it to open your ListenBrainz settings.

In all three cases, the listens waiting on your phone go out once it's sorted.

## Other services

For LibreFM or GNU FM, use a separate scrobbler app that watches whatever is playing on your phone. [Pano Scrobbler](https://play.google.com/store/apps/details?id=com.arn.scrobble) is one option.

---

Scrobbling is InterTune's own. Upstream [OuterTune](https://github.com/OuterTune/OuterTune) does not have it, so report problems with it at [InterTune's issues](https://github.com/ItzSkyeYT/InterTune/issues).
