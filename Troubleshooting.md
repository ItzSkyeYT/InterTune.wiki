<!-- wiki title: Troubleshooting -->
# Troubleshooting

Common problems and what to check, in the order worth checking them. To find a setting named here, type its name into **Search settings** at the top of Settings. If it is not in your copy of the app at all, your version is probably older. `Settings > About` shows which version you have, and `Settings > Updates > Check for updates` tells you if there is a newer one. A lot of the YouTube playback errors people run into are fixed in newer builds, so that is worth doing first.

## No sound at all

Check the phone before you blame the app.

1. **Turn the volume up while a song is playing.** Android keeps separate volumes for media, calls and notifications. The volume keys usually only move the media one while something is actually playing, so pressing them on the home screen can leave media sitting at zero.
2. **Check where the sound is going.** If your phone is still connected to headphones, a speaker or a car, Android sends the music there and the phone itself stays silent. Turn Bluetooth off and try again.
3. **Check the app's own volume.** On the now playing screen, tap the three dots button. A volume slider sits at the top of the menu that opens, above the grid of buttons. It is separate from the phone's volume and it is saved between sessions, so if it was ever dragged to the far left it stays there.

If that has not done it:

- If your phone or another app has an equalizer, check it. A preamp or a band pulled all the way down in there can silence InterTune without silencing anything else. InterTune's own equalizer is in `Settings > Player and audio > Equalizer`, and **Reset** there makes it flat again. (**Equalizer** in the player's three dots menu opens it too. In older versions it opened the phone's.)
- If you're a guest in a [room](Listen-together), the play button is a mute. Tap **Unmute**.
- If you're [casting](Casting-and-AirPlay), the music plays on the TV or speaker. To get it back on your phone, tap the cast button and pick your phone.
- If you turned on **Enable offload** in `Settings > Advanced`, turn it off. It is off by default and only appears after you turn on **Enable developer settings**, so this only applies if you went looking for it. On some phones it makes playback stop partway through a track, or go quiet when the track changes. If you want to keep it on, try turning off **Gapless offload** just underneath it first, which is the usual culprit on Pixels.
- If that happens only while `Settings > Battery use` is on **Saver**, pick **Balanced** there. Saver hands songs to the same low-power audio path, and it also comes on by itself while the phone's battery saver is on. More in [Audio offload](Audio-offload).

### Everything plays, but quietly

**Audio normalization** in `Settings > Player and audio` is on by default. It turns loud songs down so that nothing jumps out at you, and it can only turn songs down, never up. That means the whole library sits a little below what your phone can do. Turn your phone volume up, or turn the setting off.

If only *some* songs are much quieter than the rest, the app does not know how loud those songs really are, so it plays them cautiously low. `Settings > Player and audio > Fix song volumes` tells you how many songs are in that state and looks up the missing values for you. It needs an internet connection, and it is greyed out when there is nothing left to do. Local files are never adjusted, because there is nothing to look up.

## Search, a radio or Home will not load

Since 0.12.8 the app says why, on the screen, with the button that fixes it:

- **Your YouTube sign-in expired**: YouTube no longer accepts the sign-in InterTune keeps. **Sign in again** brings search, radios and mixes back.
- **YouTube can't be reached**: this connection is not getting through to YouTube. The connection may just be weak, and since 0.13 InterTune waits and tries again before it says so. Tap **Retry**, or look at **Proxy settings**. If you use a VPN, make sure its split tunnelling includes InterTune, or try another network. On Home this is one small line with **Retry**, and it doesn't show while a song on your phone plays.

The Account page says the same when it is empty.

If YouTube Music refuses a radio, since 0.13 InterTune tries other ways to get one, then picks songs from your own listening, marked "Picked by InterTune" in the queue.

## A song will not play

You will usually see one of these:

- "Error occurred. Playback stopped"
- "Couldn't play it. Playing the next song.", if you turned skipping on
- "Too many errors. Playback stopped", when several songs fail one after another. The app gives up on purpose at that point rather than racing through the rest of your queue.
- "Skipped a song not available on YouTube", with the song's name. Since 0.12.9 a song YouTube no longer plays is skipped with this note and the music goes on, whether or not skipping is turned on.
- "YouTube no longer has this song, or not where you are.", when there is no next song to go on with. Play it again and InterTune asks YouTube for it again.
- A song you chose not to play or one by an artist you blocked, which is skipped on purpose. See [Music library](Music-library#blocking-an-artist).
- "This song is marked as downloaded, but its file is missing or incomplete on this phone. Download it again when you're online."
- "Wait to reconnect", which means the app thinks the network dropped and is waiting rather than giving up
- "YouTube wants a sign-in to play from this network" when you are signed out, or "YouTube has stopped serving music to this connection for now" when you are signed in. VPNs and shared connections often get this, and it can clear by itself. **Log in** (when signed out) and **Proxy settings** are there too, but the first thing to try is no VPN, or other Wi-Fi or mobile data.
- "What came back for this song is not audio". Something on the connection, like a VPN or an ad blocker, is answering in YouTube's place.
- "Permission denied" on songs from your phone: InterTune can't read them. See [Songs on your phone](#songs-on-your-phone-do-not-play).

When the error is on the player's screen, **Retry** is under it, and since 0.13 so is **Report**, which opens **Report a problem** with that error.

Things to try:

- **Try a different song.** If nothing plays, the problem is not that song.
- **If it is a local file**, it may have been moved, renamed or deleted since the last scan. Check with a file manager, then rescan (see below).
- **Check your connection.** With no network the app waits and retries instead of skipping.
- **Some songs simply cannot be played.** Tracks that have been taken off YouTube Music, private videos, and some age restricted or region locked songs will fail every time. Before calling a song gone, InterTune also asks YouTube Music's web player, which still plays some of them. Logging in under `Settings > Account and sync > Login` can help with content that needs an account.
- **Sharing a link into InterTune** works for songs, albums, artists, playlists and videos, and since 0.13 for Shorts and lives too, or with a link in the middle of other text. A video YouTube Music doesn't have can't play: "InterTune can't play this video. It isn't a song on YouTube Music."
- **Turn on `Settings > Player and audio > Auto skip to next song when error occurs`** so a song that fails for another reason does not stop the queue either.
- **Give the app a song cache.** `Settings > Storage and downloads > Song Cache > Maximum song cache size`. A new install starts at 256 MB, but an install updated from an older version keeps what it had, which is off unless you picked a size. Keeping recently played songs on the phone smooths over patchy connections and some YouTube errors.

If you specifically get "Sign in to confirm you're not a bot" and you are signed in, set `Settings > Player and audio > Use my account to play` to **Only when a song is refused**. YouTube refuses some songs to anonymous requests, and this lets your account ask for those.

## Downloads are not showing up

- **Check `Download on Wi-Fi only` in `Settings > Storage and downloads`.** If it is on and you are on mobile data, the download waits quietly instead of starting. You get "Queued. Will download when Wi-Fi is available" when you ask for it, and it starts on its own once you are back on Wi-Fi. `Settings > Battery use` on **Saver** holds downloads for Wi-Fi in the same way, even with that switch off.
- **Look in the right place.** Go to the Songs tab of your library and pick the **Downloaded** filter.
- **Not in your folder?** `Settings > Storage and downloads > Where downloads go` says where they go. If it's **Inside the app**, only InterTune can play them: pick **In a folder** for files other apps can play. Every download is made inside the app first, then moves to your folder once all the downloads under way have finished, and a song that's playing moves after it stops playing. Songs you downloaded before you picked the folder stay inside the app until you tap **Move** on that row.
- **"InterTune can't open this folder any more"?** Tap **Choose it again** on that row and pick the folder. New downloads stay inside the app until you do.
- **Not the format you picked?** **File format** counts for songs saved to a folder after you picked it. Songs kept inside the app are never converted.
- **No progress to see?** Android needs to allow InterTune's notifications. See [Notifications](#no-download-progress-or-sleep-timer-countdown).
- **Files you copied in by hand are not picked up straight away.** If you added, changed or removed files in your download folder or an extra import folder with a file manager, run `Settings > Storage and downloads > Advanced > Rescan download folders…`. The automatic scan does eventually pick them up, but only when you open the app and at most about once every eleven hours. That row is greyed out until you have a download folder or an extra import folder.
- **InterTune must be able to tell which song a file is.** It looks for the song's YouTube link in the tags, or for its id in square brackets in the name. What each type of file needs is in [Downloading songs](Downloading-Songs#importing-files-from-yt-dlp-or-anywhere-else).
- **The song must already exist in the app.** Importing links a file to a song the app already knows about, so if the song has never been played or added to a playlist there is nothing to link it to. Search for the songs, add them to a playlist, play that playlist once, then rescan.
- **`Clear all downloads` only removes the downloads kept inside the app.** Songs in your download folder go from their menu, or with a file manager. Files in an extra import folder can only be removed with a file manager. That is deliberate, so nobody wipes a whole folder by accident.

There is more detail in [Downloading songs](Downloading-Songs).

## No download progress or sleep timer countdown

On Android 13 and newer, the download progress and the sleep timer's countdown only show if InterTune is allowed to send notifications. Since 0.13 it asks once, the first time you start a sleep timer, a download or a room. If you said no, allow them in Android's settings, under Apps > InterTune > Notifications. Downloads and the sleep timer work either way.

## Songs on your phone do not play

If your own songs aren't found, or don't play and say "Permission denied", InterTune usually isn't allowed to read the music on your phone. Open Android's settings, then Apps > InterTune > Permissions, and allow **Music and audio** (**Files and media** or **Storage** on Android 12 and older). Then play the song again, or scan again if it isn't in your library. If it's already allowed, a `.nomedia` file in the song's folder can cause it too.

On Android 10, songs on the phone couldn't be found or played before 0.13. Update, then scan again.

## Local files are missing after a scan

- **Grant storage permission.** If your library shows "Storage permission is required for local media. Click to grant permission.", tap it and allow access. If nothing happens, allow it in [Android's settings](#songs-on-your-phone-do-not-play). Without it the scanner cannot see anything. Tapping the banner also hides it, so if it disappeared and you did not actually grant anything, close and reopen the app to get it back.
- **`Enable local media` must be on** in `Settings > Local media`.
- **Check the folders.** `Settings > Local media > Configure scan locations…`. Make sure the folder is in the include list and is not sitting inside an excluded one. Subfolders are always included.
- **A scan folder cannot hold or sit inside a download folder or an extra import folder.** The app refuses it and says which folder is in the way, for example "This folder holds one of your extra import folders (…), so it cannot be a scan folder".
- **Read what the scan says.** Since 0.13, a scan that finds nothing says why: a folder it can't open, a `.nomedia` file, or a folder that has no music. "Some songs can't be read from where their folder was picked" means you should remove the folder and add it again from the phone's storage, not from a shortcut like Downloads.
- **No folder picker?** Some phones have no app to pick a folder with. InterTune says "No file picker here. Install a file manager app." and carries on, where it used to close.
- **Hidden folders are skipped.** Anything whose name starts with a dot is ignored, and any folder holding a `.nomedia` file is skipped along with everything inside it.
- **The file has to look like audio to Android.** A handful of extra extensions are accepted on top of that: `dsf`, `dff`, `xm`, `mod`, `tta`, `ape` and `wv`, plus `opus` on Android 9 and older. Playlist files such as `.m3u` are not songs and are skipped.
- **Changed the tags and still seeing the old ones?** An ordinary scan does not reload information for songs the app already has. Tick "Rescan the entire library and reload all songs' metadata" and scan again. On a big library this takes a while.
- **Two songs merged into one, or one song appearing twice?** That is the matching rules. `Settings > Local media > Additional scanner settings > Configure scanner sensitivity` decides what counts as the same song, and "Match title and artists" is the default. Turn on **Strict file names** if you keep the same song in more than one format. Then rescan with the rescan box ticked.
- **`Scan automatically` is not instant.** It runs when you open the app, and at most about once every eleven hours. If you just copied music over, run the scan yourself with the **Scan** button in `Settings > Local media`.

More on scanning is in [Local media](Local-Media).

## The app looks wrong after an update

- **Close it fully and open it again.** Some settings only apply on a fresh start, and the app tells you so with "An app restart is required for changes to take effect".
- **Dark all of a sudden, or spatial audio stopped?** That is **Saver**, in `Settings > Battery use`. It also comes on by itself while the phone's battery saver is on, unless **Follow the phone's battery saver** is off. Nothing you set is changed: leave Saver and it all comes back. More in [Battery use](Battery-use).
- **A button gone from the player?** `Settings > Look and feel > Pinned buttons` picks which buttons stay on it, and where. A greyed out button can't do anything for the song playing: tap it to see why. **Reset to default** brings back the ones a new install has. The pill that said where the music plays is now `Settings > Look and feel > Output button`, off unless you turn it on.
- **An entry gone from a three dots menu?** `Settings > Look and feel > Three-dot menus > Show all` brings back everything you hid. "Advanced" in the player's menu is now **Tempo and Pitch**.
- **Nothing moves any more?** Check **Animations** at the top of `Settings > Look and feel`, and Android's own setting that removes animations.
- **Check the appearance settings.** They all live in `Settings > Look and feel`: **Player background style**, **Liquid glass** and **Glass intensity** (hidden until Liquid glass is on, which catches people out). "Group the player buttons" is gone since 0.13: with Liquid glass on, they always share one bar.
- **Blurry, wrong sized or missing album art**: `Settings > Storage and downloads > Image Cache > Clear image cache`. It will be downloaded again.
- **Using Android's high contrast mode?** Turn off **Enable dynamic theme** in `Settings > Look and feel`, which reveals **High contrast mode compatibility**, then turn that on.
- **Your library looks empty.** InterTune has its own app id, so Android treats it as a different app from OuterTune and installs it next to it rather than updating it. If you have just moved across, that is a fresh install, not lost data. Take a **Backup** in the old app under `Settings > Backup and restore`, then **Restore** it in the new one. The app closes and reopens itself when the restore finishes.

## Links open in the other InterTune app

With two InterTune apps on the phone, like InterTune and InterTune Preview, YouTube Music and intertune.app links open in one of them. In the app that should not take them, turn off `Settings > Library and content > Open links in InterTune`. **Android's link settings**, under that switch, show which app Android picks.

## Reporting a bug

From inside the app, `Settings > About > Report a problem` shows the last thing that went wrong, as the app noted it, with what led up to it and what the connection, battery and playback were like. Since 0.13 it opens on the latest session where something went wrong, and adds the settings that matter there and what you did just before. What you did never names a song, a search or a person, but the report can name the songs that were playing, so read it before you send it. A failed backup, import, export, song recognition or cast shows up there too, with what went wrong. Since 0.12.8 you do not need GitHub to send it:

- **Send to InterTune** sends the report for you. With **Anonymous**, no account is needed: add what happened and, if you like, how to reach you (only the InterTune team sees that), and you get a link to follow it on GitHub. Some reports go on GitHub only once someone has looked at them. With **GitHub account** it opens the bug form on GitHub instead, where you sign in and get the replies.
- **Share as a file** shares the report as a file named with the day and time, which fits in a Discord message without Nitro.
- **Copy** puts it on your clipboard.

Nothing leaves the phone unless you send it. After a crash, the next start offers the same, and says when a newer version is out, since it may already fix the crash. You can also report at **https://github.com/ItzSkyeYT/InterTune/issues**. For questions rather than bugs, `Settings > About > Help and support (Via GitHub)` opens the discussions page instead.

Please do not report InterTune bugs to OuterTune. Upstream did not build this app and cannot fix it. If you can reproduce exactly the same thing on plain OuterTune, then it is genuinely their bug and belongs on [their tracker](https://github.com/OuterTune/OuterTune/issues) instead.

A report is much easier to act on with these in it:

- **The version.** `Settings > About` shows it under the app name, like `0.13 (104) | core`. Include the last part. Every release is `core`, and `full` means someone built it with extra audio decoders. (`Settings > Updates > Installed version` shows the same version and build number without that last part.)
- **Your phone and Android version.** `Settings > About` has a **Device information** section that lists all of it, and an **Application information** section next to it. Both open when you tap them.
- **What you did, what you expected, and what actually happened.** Step by step is best, so someone else can follow it.
- **Whether the song is from YouTube Music or a local file**, and whether you are logged in.
- **If it is one particular song**, open its menu, tap **Details**, then tap the value under **Media id** to copy it and paste it into the report.
- **Any message the app showed you**, word for word. When playback fails, a second and more technical message starting with `plr:` also pops up. That one is the useful one, so copy it if you can.
- **A screenshot or a short screen recording** if the problem is something you can see.
- **A screenshot of Signal path** if the problem is how a song sounds. It is in the player's three dots menu, and it shows the song's format and every setting changing its sound.

This is a personal fork maintained by one person in their spare time. Issues may be answered slowly, or not at all.
