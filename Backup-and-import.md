<!-- wiki title: Backup and import -->
# Backup and import

InterTune can save your library and settings to a file, restore them on another phone, and bring your music in from other apps. All of it is in **Settings > Backup and restore**.

## Making a backup

Tap **Backup**, tick what goes in the file, and choose where to save it:

- **Library**: songs, playlists, history and stats
- **Settings**: how the app looks and plays
- **Playlist photos**: covers you picked from your phone
- **Your sign-ins**: YouTube Music, Last.fm and, since 0.13, ListenBrainz. They stay out unless you tick them, because anyone with the file could use those accounts.

**Back up automatically** saves a backup to a folder on a schedule, from every 6 hours to every year. It never has your sign-ins in it. **How many to keep** deletes the older ones, and **Back up now** makes one straight away.

## Restoring a backup

Tap **Restore** and pick the file. It replaces the library, playlists, history and settings on the phone, the app restarts, and this can't be undone, so InterTune asks first. It keeps the sign-ins already on the phone when the backup doesn't have its own.

Backups from OuterTune and InnerTune work too, though a few details of an InnerTune one may come across wrong. Backups from other forks don't. For Metrolist, see below.

The songs you downloaded and the music on your phone are not in a backup. On a new phone or a new install, your download and scan folders may stop working: choose them again in Settings > Storage and downloads and Settings > Local media.

## Import from Metrolist

Since 0.13, **Import from Metrolist** adds a whole Metrolist library to yours.

1. In Metrolist, make a backup under its Settings, Backup and restore.
2. In InterTune, tap **Import from Metrolist** and pick that file.
3. InterTune shows what's in it: songs, likes, playlists and plays. Tap **Import**.

It brings your songs, likes, playlists, plays and the lyrics you edited. Nothing you have in InterTune is removed, and importing the same backup twice adds nothing the second time. Downloads, and songs from files on your phone or computer, don't come with it.

It takes backups from Metrolist's Android app and from its new app. If InterTune says the backup comes from an older Metrolist, update Metrolist and make a new one.

## Import from another app

**Import from another app** brings your playlists over from Spotify, Apple Music, Deezer, Tidal, Amazon Music, SoundCloud, Qobuz, or any CSV file with song titles.

1. Pick the app your music is in now. InterTune opens the website that exports your playlists to a file: Exportify for Spotify, TuneMyMusic for the others. If you already have a file, pick **Another app, or a file I have**.
2. Export your playlists there as a CSV file. Exportify is free with no limit, and your liked songs are in its list too. TuneMyMusic is free up to 500 songs. For Apple Music, the Music app on a computer can export everything instead: File, Library, Export Library.
3. Come back to InterTune, tap **Choose a file** and pick the file.

InterTune looks up each song on YouTube Music. Songs it's sure about go straight in. Go through the others, pick the right version, or tap **Skip**. A TuneMyMusic file has no song lengths, so each match waits for one tap from you. Then tap **Create playlists**. If it stops halfway, **Continue** carries on from there.

Everything comes in as playlists. InterTune's recommendations only learn from what you play here.

## Playlists as files

**Export playlists as M3U** saves every playlist in your library as a file that other music players can open. To save only one playlist, use **Export as M3U file** in its menu. To bring an M3U file in, tap the three dots next to the playlist count on the Playlists screen and pick **Import playlist**.

---

Something on this page wrong or missing? Open an issue at [github.com/ItzSkyeYT/InterTune/issues](https://github.com/ItzSkyeYT/InterTune/issues).
