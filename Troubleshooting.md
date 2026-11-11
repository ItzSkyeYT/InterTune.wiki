<!-- wiki title: Troubleshooting -->
# Troubleshooting

Common problems and what to check, in the order worth checking them. To find a setting named here, type its name into **Search settings** at the top of Settings. If it is not in your copy of the app at all, your version is probably older. `Settings > About` shows which version you have, and `Settings > Updates > Check for updates` tells you if there is a newer one. A lot of the YouTube playback errors people run into are fixed in newer builds, so that is worth doing first.

## No sound at all

Check the phone before you blame the app.

1. **Turn the volume up while a song is playing.** Android keeps separate volumes for media, calls and notifications. The volume keys usually only move the media one while something is actually playing, so pressing them on the home screen can leave media sitting at zero.
2. **Check where the sound is going.** If your phone is still connected to headphones, a speaker or a car, Android sends the music there and the phone itself stays silent. Turn Bluetooth off and try again.
3. **Check the app's own volume.** On the now playing screen, tap the three dots button. A volume slider sits at the top of the menu that opens, above the grid of buttons. It is separate from the phone's volume and it is saved between sessions, so if it was ever dragged to the far left it stays there.

If that has not done it:

- The same three dots menu has **Equalizer**, which hands you over to whatever equalizer your phone provides. A preamp or a band pulled all the way down in there silences InterTune without silencing anything else.
- If you turned on **Enable offload** in `Settings > Advanced`, turn it off. It is off by default and only appears after you turn on **Enable developer settings**, so this only applies if you went looking for it. On some phones it makes playback stop partway through a track, or go quiet when the track changes. If you want to keep it on, try turning off **Gapless offload** just underneath it first, which is the usual culprit on Pixels.
- If that happens only while `Settings > Battery use` is on **Saver**, pick **Balanced** there. Saver hands songs to the same low-power audio path, and it also comes on by itself while the phone's battery saver is on. More in [Audio offload](Audio-offload).

### Everything plays, but quietly

**Audio normalization** in `Settings > Player and audio` is on by default. It turns loud songs down so that nothing jumps out at you, and it can only turn songs down, never up. That means the whole library sits a little below what your phone can do. Turn your phone volume up, or turn the setting off.

If only *some* songs are much quieter than the rest, the app does not know how loud those songs really are, so it plays them cautiously low. `Settings > Player and audio > Fix song volumes` tells you how many songs are in that state and looks up the missing values for you. It needs an internet connection, and it is greyed out when there is nothing left to do. Local files are never adjusted, because there is nothing to look up.

## Search, a radio or Home will not load

Since 0.12.8 the app says why, on the screen, with the button that fixes it:

- **Your YouTube sign-in expired**: YouTube no longer accepts the sign-in InterTune keeps. **Sign in again** brings search, radios and mixes back.
- **YouTube can't be reached**: this connection is not getting through to YouTube. Tap **Retry**, or look at **Proxy settings**. With a VPN, make sure its split tunnelling includes InterTune, or try another network.

The Account page says the same when it is empty.

## A song will not play

You will usually see one of these:

- "Error occurred. Playback stopped"
- "Error occurred. Playing next", if you turned skipping on
- "Too many errors. Playback stopped", when several songs fail one after another. The app gives up on purpose at that point rather than racing through the rest of your queue.
- "Skipped a song not available on YouTube: …", with the song's name. Since 0.12.9 a song YouTube no longer plays is skipped with this note and the music goes on, whether or not skipping is turned on.
- "Wait to reconnect", which means the app thinks the network dropped and is waiting rather than giving up
- "YouTube wants a sign-in to play from this network" when you are signed out, or "YouTube has temporarily stopped serving music to this internet connection" when you are signed in. VPNs and shared connections often get this, and it can clear by itself. **Log in** (when signed out) and **Proxy settings** sit beside **Retry**, but the first thing to try is no VPN, or other Wi-Fi or mobile data.
- "What came back for this song is not audio". Something on the connection, like a VPN or an ad blocker, is answering in YouTube's place.

Things to try:

- **Try a different song.** If nothing plays, the problem is not that song.
- **If it is a local file**, it may have been moved, renamed or deleted since the last scan. Check with a file manager, then rescan (see below).
- **Check your connection.** With no network the app waits and retries instead of skipping.
- **Some songs simply cannot be played.** Tracks that have been taken off YouTube Music, private videos, and some age restricted or region locked songs will fail every time. Before calling a song gone, InterTune also asks YouTube Music's web player, which still plays some of them. Logging in under `Settings > Account and sync > Login` can help with content that needs an account.
- **Sharing a link into InterTune** only works for songs that exist on YouTube Music. A plain YouTube video gives you "Failed to play song. Only content accessible on YouTube Music can be played".
- **Turn on `Settings > Player and audio > Auto skip to next song when error occurs`** so a song that fails for another reason does not stop the queue either.
- **Give the app a song cache.** `Settings > Storage and downloads > Song Cache > Maximum song cache size`. A new install starts at 256 MB, but an install updated from an older version keeps what it had, which is off unless you picked a size. Keeping recently played songs on the phone smooths over patchy connections and some YouTube errors.

If you specifically get "Sign in to confirm you're not a bot" and you are signed in, set `Settings > Player and audio > Use my account to play` to **Only when a song is refused**. YouTube refuses some songs to anonymous requests, and this lets your account ask for those.

## Downloads are not showing up

- **Check `Download on Wi-Fi only` in `Settings > Storage and downloads`.** If it is on and you are on mobile data, the download waits quietly instead of starting. You get "Queued. Will download when Wi-Fi is available" when you ask for it, and it starts on its own once you are back on Wi-Fi. `Settings > Battery use` on **Saver** holds downloads for Wi-Fi in the same way, even with that switch off.
- **Look in the right place.** Go to the Songs tab of your library and pick the **Downloaded** filter.
- **Not in your external download folder yet?** Every download is made inside the app first. With an external download folder set, new downloads move into it once all the downloads under way have finished. Songs you downloaded before you set the folder stay inside the app until you run `Settings > Storage and downloads > Advanced > Migrate downloads to external storage…`.
- **Files you copied in by hand are not picked up straight away.** If you added, changed or removed files in your external download folder or an extra import folder with a file manager, run `Settings > Storage and downloads > Advanced > Rescan download folders…`. The automatic scan does eventually pick them up, but only when you open the app and at most about once every eleven hours. That row is greyed out until you have set an external download folder or an extra import folder.
- **Imported files must be named correctly.** InterTune reads the song id out of square brackets in the file name, for example `some song name [uwbf82ha].mka`. It takes whatever sits between the last `[` and the last `]`.
- **The song must already exist in the app.** Importing links a file to a song the app already knows about, so if the song has never been played or added to a playlist there is nothing to link it to. Search for the songs, add them to a playlist, play that playlist once, then rescan.
- **`Clear all downloads` only removes internal downloads.** Anything in your external download folder or an extra import folder has to go by hand, either from the song's menu or with a file manager. That is deliberate, so nobody wipes a whole folder by accident.

There is more detail on the three kinds of download folder in [Downloading songs](https://github.com/ItzSkyeYT/InterTune/wiki/Downloading-Songs).

## Local files are missing after a scan

- **Grant storage permission.** If your library shows "Storage permissions is required for local media. Click to grant permission.", tap it and allow access. Without it the scanner cannot see anything. Tapping the banner also hides it, so if it disappeared and you did not actually grant anything, close and reopen the app to get it back.
- **`Enable local media` must be on** in `Settings > Local media`.
- **Check the folders.** `Settings > Local media > Configure scan locations…`. Make sure the folder is in the include list and is not sitting inside an excluded one. Subfolders are always included.
- **A scan folder cannot hold or sit inside a download folder or an extra import folder.** The app refuses it and says which folder is in the way, for example "This folder holds one of your extra import folders (…), so it cannot be a scan folder".
- **No folder picker?** Some phones have no app to pick a folder with. InterTune says "No file picker here. Install a file manager app." and carries on, where it used to close.
- **Hidden folders are skipped.** Anything whose name starts with a dot is ignored, and any folder holding a `.nomedia` file is skipped along with everything inside it.
- **The file has to look like audio to Android.** A handful of extra extensions are accepted on top of that: `dsf`, `dff`, `xm`, `mod`, `tta`, `ape` and `wv`, plus `opus` on Android 9 and older. Playlist files such as `.m3u` are not songs and are skipped.
- **Changed the tags and still seeing the old ones?** An ordinary scan does not reload information for songs the app already has. Tick "Rescan the entire library and reload all songs' metadata" and scan again. On a big library this takes a while.
- **Two songs merged into one, or one song appearing twice?** That is the matching rules. `Settings > Local media > Additional scanner settings > Configure scanner sensitivity` decides what counts as the same song, and "Match title and artists" is the default. Turn on **Strict file names** if you keep the same song in more than one format. Then rescan with the rescan box ticked.
- **`Scan automatically` is not instant.** It runs when you open the app, and at most about once every eleven hours. If you just copied music over, run the scan yourself with the **Scan** button in `Settings > Local media`.

More on scanning is in [Local media](https://github.com/ItzSkyeYT/InterTune/wiki/Local-Media).

## The app looks wrong after an update

- **Close it fully and open it again.** Some settings only apply on a fresh start, and the app tells you so with "An app restart is required for changes to take effect".
- **Dark all of a sudden, or spatial audio stopped?** That is **Saver**, in `Settings > Battery use`. It also comes on by itself while the phone's battery saver is on, unless **Follow the phone's battery saver** is off. Nothing you set is changed: leave Saver and it all comes back. More in [Battery use](Battery-use).
- **A button gone from the player?** `Settings > Look and feel > Pinned buttons` picks which of share, lyrics, the sleep timer and like stay on it, and **Reset to default** brings back the ones you started with.
- **Check the appearance settings.** They all live in `Settings > Look and feel`: **Player background style**, **Liquid glass**, **Group the player buttons** (greyed out until Liquid glass is on) and **Glass intensity** (hidden until Liquid glass is on, which catches people out).
- **Blurry, wrong sized or missing album art**: `Settings > Storage and downloads > Image Cache > Clear image cache`. It will be downloaded again.
- **Using Android's high contrast mode?** Turn off **Enable dynamic theme** in `Settings > Look and feel`, which reveals **High contrast mode compatibility**, then turn that on.
- **Your library looks empty.** InterTune has its own app id, so Android treats it as a different app from OuterTune and installs it next to it rather than updating it. If you have just moved across, that is a fresh install, not lost data. Take a **Backup** in the old app under `Settings > Backup and restore`, then **Restore** it in the new one. The app closes and reopens itself when the restore finishes.

## Links open in the other InterTune app

With two InterTune apps on the phone, like InterTune and InterTune Preview, YouTube Music and intertune.app links open in one of them. In the app that should not take them, turn off `Settings > Library and content > Open links in InterTune`. **Android's link settings**, under that switch, show which app Android picks.

## Reporting a bug

From inside the app, `Settings > About > Report a problem` shows the last thing that went wrong, as the app noted it, with what led up to it and what the connection, battery and playback were like. A failed backup, import, export, song recognition or cast shows up there too, with what went wrong. Since 0.12.8 you do not need GitHub to send it:

- **Send to InterTune** sends the report for you. With **Anonymous**, no account is needed: add what happened and, if you like, how to reach you (only the InterTune team sees that), and you get a link to follow it on GitHub. Some reports go on GitHub only once someone has looked at them. With **GitHub account** it opens the bug form on GitHub instead, where you sign in and get the replies.
- **Share as a file** shares the report as a file named with the day and time, which fits in a Discord message without Nitro.
- **Copy** puts it on your clipboard.

Nothing leaves the phone unless you send it. After a crash, the next start offers the same, and says when a newer version is out, since it may already fix the crash. You can also report at **https://github.com/ItzSkyeYT/InterTune/issues**. For questions rather than bugs, `Settings > About > Help and support (Via GitHub)` opens the discussions page instead.

Please do not report InterTune bugs to OuterTune. Upstream did not build this app and cannot fix it. If you can reproduce exactly the same thing on plain OuterTune, then it is genuinely their bug and belongs on [their tracker](https://github.com/OuterTune/OuterTune/issues) instead.

A report is much easier to act on with these in it:

- **The version.** `Settings > About` shows it under the app name, like `0.10.2 (79) | core`. Include the last part. There is a core build and a full build, and the full one has extra audio decoders the core one does not. (`Settings > Updates > Installed version` shows the same version and build number without that last part.)
- **Your phone and Android version.** `Settings > About` has a **Device information** section that lists all of it, and an **Application information** section next to it. Both open when you tap them.
- **What you did, what you expected, and what actually happened.** Step by step is best, so someone else can follow it.
- **Whether the song is from YouTube Music or a local file**, and whether you are logged in.
- **If it is one particular song**, open its menu, tap **Details**, then tap the value under **Media id** to copy it and paste it into the report.
- **Any message the app showed you**, word for word. When playback fails, a second and more technical message starting with `plr:` also pops up. That one is the useful one, so copy it if you can.
- **A screenshot or a short screen recording** if the problem is something you can see.
- **A screenshot of Signal path** if the problem is how a song sounds. It is in the player's three dots menu, and it shows the song's format and every setting changing its sound.

This is a personal fork maintained by one person in their spare time. Issues may be answered slowly, or not at all.
