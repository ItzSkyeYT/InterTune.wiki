<!-- wiki title: Local media -->
# Local media

InterTune plays music files that are already on your phone or SD card, not just YouTube Music. It does not find them on its own. You tell it which folders your music is in, under **Settings > Local media**, it looks through those folders, and it adds what it finds to your library.

## Turning local media on and off

**Settings > Local media > Enable local media**. This is on when you install the app. Turning it off hides your local files and the Folders tab, and the scanner settings vanish from that screen. It does not touch the files themselves, and the app asks first: "Turn off local media? Your library stays as it is."

## Allowing access to your music

InterTune needs Android's permission to read the music on your phone. Android asks the first time you open Folders or the local scanner, and when you turn local media on. If you said no, songs on your phone aren't found and don't play.

To allow it later, open Android's settings for InterTune (Apps > InterTune > Permissions) and allow **Music and audio**. On Android 12 and older it's called **Files and media** or **Storage**. You can also tap **Scan** in **Settings > Local media**, or the red bar in the Folders tab and the library ("Storage permission is required for local media. Click to grant permission."), and Android asks again unless you told it not to. The Scan button then reads "The local media scanner requires storage permissions to function". Once you've allowed it, tap the button again to scan.

## The Folders tab

This is the screen for your local files. Out of the box the app has four tabs, Home, Songs, Folders and Library, so Folders is already there. If you do not want it, open **Settings > Look and feel > Arrange tabs** and tap **Folders** in the list, so the coloured bar beside it goes away. To change the order of the tabs, drag them by their handles. Tap OK to keep it.

Three controls sit in the row at the top of the Folders screen:

- **Local scanner**, which opens the Local media settings screen described below.
- A magnifying glass, which searches inside the folder you are currently in.
- An icon on the right that switches the view between a flat list of every folder and a tree that keeps the folder structure exactly as it is on disk. It is the same switch as **Settings > Library and content > Advanced > Flatten subfolders**. Flat is the default.

Under them is the sort. Songs and folders each have their own: folders by name, or by the date their songs were added, modified or released.

## Removing a song or a folder

- **Remove from library** takes a song on your phone out of the library, and out of Liked songs if you liked it. The file stays, and scans leave it out from then on. **Undo** brings it back.
- **Exclude folder**, in the menu of a folder in the Folders tab, takes out every song in it, and keeps their likes.
- **Open file location**, in a song's menu, shows the file's folder in your file manager.

Later on, you can bring back a song or a folder by taking it off **Excluded scan paths** and scanning again (see [Scan locations](#scan-locations)).

## Finding the scanner settings

**Settings > Local media**. There is also a **Local scanner** shortcut in the row of buttons at the top of the Home screen.

## Scan locations

Tap **Configure scan locations…**. If you have not chosen a folder yet, **Scan** opens it too.

Tap **Add new folder** and Android's own folder picker appears. Everything inside a folder you pick is included, subfolders and all.

The switch in the top right of the dialog flips it between two lists:

- **Scan paths**, the folders to look in.
- **Excluded scan paths**, the folders to skip.

You can exclude a folder that sits inside a folder you included. The other way round does not work, so you cannot include a folder that sits inside one you excluded.

A scan folder cannot be your download folder or one of your extra import folders, it cannot sit inside them, and it cannot hold them either. Pick one of those and the folder turns red in the list, its row says which folder is in the way, for example "This folder holds one of your extra import folders (…), so it cannot be a scan folder", and the OK button stops working. Downloads are handled separately, see [Downloading songs](Downloading-Songs).

Two things are skipped on purpose, and they are the usual reason music goes missing:

- Files and folders whose name starts with a dot.
- Any folder holding a file called `.nomedia`. That empty file is the standard way of telling Android apps to leave a folder alone, and InterTune respects it.

Anything Android recognises as audio is picked up, apart from `.m3u` playlist files. A handful of types Android does not recognise are added on top: `.dsf`, `.dff`, `.xm`, `.mod`, `.tta`, `.ape` and `.wv`.

## Scanning manually

Under **Manual scanner**, tap **Scan**. Your music keeps playing, and the button turns into a Cancel button so you can stop the scan. If it finds no music, or can't open a folder, a message says why. Two checkboxes sit underneath.

**Rescan the entire library and reload all songs' metadata.** Leave it unticked and the scan is quick: new files get added, but the title, artist and album of songs already in your library are left alone. Tick it and every song is read again from scratch, which is slower but picks up tags you have edited since. The tick is not remembered, it clears again when you leave the screen.

**Try to link local files' artists with ones on YouTube Music.** Off by default, and best left that way. It searches YouTube Music for each of your artists, so how well it works depends on their search and on how your files are tagged. Artists with similar names get mixed up, and artists who are not on YouTube Music will not be found at all. It can take a long time and use a lot of battery on a big library. Unlike the rescan tick, this one is remembered. To undo it, untick it first, then run a scan with the rescan box ticked.

## Scan automatically

**Scan automatically** is on by default. It looks for new songs, and for changes in your download folders, when you open the app. It runs at most once every 11 hours, and only once you have finished the first-run setup.

It behaves like a scan with the rescan box left unticked: songs already in your library keep their title, artist and album. To read those again, scan by hand with that box ticked.

If you left the YouTube artist linking box ticked, the automatic scan runs that slow job too.

## Additional scanner settings

These decide how the scanner tells one song from another, so it does not add the same song twice.

**Configure scanner sensitivity.** Three choices: "Match title", "Match title and artists" (the default), and "Match title, artists, albums".

**Strict file names.** Off by default. On screen: File types will count: "Song.ogg" and "Song.flac" become two songs. The scanner sensitivity still applies. It looks at the file name and its extension, not at the folder the file is in.

**Match file paths instead of metadata.** Off by default. This throws out all the matching above and goes purely by where the file sits on disk. Turning it on greys out the other two. It means the same song in two folders stays as two songs, but it also means moving files around will confuse the app.

**Metadata extractor.** This is the part that reads the tags out of your files. "Use integrated TagLib metadata extractor" is the default and is the safe choice. "(BETA) Use MediaStore system scanner and extractors" hands the job to Android, which is faster but gets some tags wrong. A third one, FFmpeg's, needs the "full" build, which isn't published (see below). Switching extractor does not re-read your existing songs, so follow it with a scan with the rescan box ticked.

### Common problems

- **Two different songs are showing up as one.** For example "Bad Habits" by Ed Sheeran and "Bad Habits" by Bring Me The Horizon and Ed Sheeran. This happens when the sensitivity is set to "Match title". Put it back to "Match title and artists", or go up to "Match title, artists, albums" if the two also share an artist.
- **You just added tags to files that had none, and now everything is duplicated.** Scan once on "Match title" so the app connects the new files to the old entries, then switch to "Match title and artists" and scan again. Doing it in that order keeps your play counts and playlists.
- **You keep two copies of a song in different folders and only one shows up.** If the two files have different names, turn on "Strict file names". If the names are the same as well, you need "Match file paths instead of metadata".
- **You restored a backup onto a fresh install and nothing gets scanned.** Folders chosen on the old install may not carry over to a new one. Remove your scan folders in **Settings > Local media** and add them back.

After changing any of these, scan again with the rescan box ticked, otherwise nothing is re-examined.

## Playing file types Android cannot handle

> [!WARNING]
>
> This is unfinished and experimental.

Android cannot play every audio format. ALAC is the usual example. A "full" build of InterTune has FFmpeg decoders that can cover some of the gap, but it isn't published: every release is the "core" build, so you would have to build the full one yourself. On a full build, choose a decoder under **Settings > Player and audio > Advanced > Audio decoder**:

- "System decoders only", the default.
- "Prioritize system decoders", which falls back to FFmpeg when Android cannot cope.
- "Prioritize FFmpeg decoders".

Restart the app afterwards. The app says as much: "An app restart is required for changes to take effect".

This setting is not shown at all on the "core" build, because that build does not include the FFmpeg libraries. **Settings > About** shows the version number followed by either "core" or "full".

If you want to build the app yourself, or with your own set of FFmpeg libraries, that work belongs to upstream OuterTune and lives in their [ffMetadataEx](https://github.com/OuterTune/ffMetadataEx) project, which InterTune pulls in as is.

---

Something not behaving as described here? Open an issue at [ItzSkyeYT/InterTune](https://github.com/ItzSkyeYT/InterTune/issues). This is a personal fork, so replies come on a hobby schedule.
