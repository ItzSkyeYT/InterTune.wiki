<!-- wiki title: Downloading Songs -->
# Downloading songs

InterTune can save songs to your phone so they still play when you have no connection. This page covers where those files end up, the format and quality they are saved in, and how to bring in files you got somewhere else.

To download a song, open its menu and tap **Download**. While it is working the menu says **Downloading**, and once it is done the same entry turns into **Remove download**. A notification counts the songs as they download. Tap it to open Downloaded songs. Once the songs you asked for are there, the app says where they went, for example "3 songs saved to Music/InterTune".

On Android 13 and newer, the first download may be when Android asks whether InterTune can send notifications. Downloads work without them, you just don't see how far they are.

Each download keeps its cover in the app's own storage, so the cover shows in your lists and in the player with no connection. Songs downloaded before 0.12.6 get theirs the next time the app is online.

The settings for all of this are in Settings > Storage and downloads, under the "Downloaded songs" heading. The names on this page are the ones in 0.13.

## Where downloads go

Settings > Storage and downloads > **Where downloads go** shows where your downloads are and how many there are. Tap it and pick one of two:

- **Inside the app**, which is where you start. Only InterTune can play these songs. They are in the app's private storage, so a file manager can't see them (only a rooted phone can).
- **In a folder**. Android asks you for the folder, on your phone's storage or an SD card. Songs go there as ordinary files that other apps and cars can play, named "Artist - Title", with their title, artist and cover inside. Pick an empty folder and use it for nothing else, because InterTune may change or delete files in it.

Every download is made inside the app first. With a folder set, it moves there once the downloads under way are finished. A song that's playing moves after it stops playing.

When you pick a folder and some downloads are still inside the app, InterTune asks "Move your downloads here?". **Move** moves them, with a notification while they move. With **Not now** they stay inside the app, and **Where downloads go** keeps a **Move** button until they have moved.

If InterTune can't open the folder any more, the row says so and new downloads stay inside the app. Tap **Choose it again** and pick the folder. That can happen when an SD card is out, or after restoring a backup on another phone.

If you go back to **Inside the app**, the songs already in your folder still play offline. InterTune keeps reading that folder as an [extra import folder](#extra-import-folders).

Songs that went to a folder before 0.13 are `.mka` files named like `Song title [id].mka`. They stay as they are and still play.

InterTune won't accept a download folder that is a local media scan folder, or is inside one: "This folder is part of a scan folder, so it cannot be the download folder". Pick a different one.

## File format

Settings > Storage and downloads > **File format** sets what songs are saved as when they go into your folder. Songs kept inside the app are never converted.

- **Original**, which is what you start with, keeps the audio exactly as YouTube sent it: an `.opus` or `.m4a` file.
- **MP3**, **M4A (AAC)**, **FLAC** and **WAV** are converted on your phone after the download. A notification shows how far it is, and it keeps going when you leave the app. A song that can't be converted is saved as it came, and a notification says so.

With MP3 or M4A, **Bitrate** appears under it. **Auto** follows what YouTube sent for each song, or you can pick 128, 192, 256 or 320 kbps. Converting can't add quality YouTube didn't send, so a higher number only makes a bigger file, and FLAC or WAV doesn't make a song lossless. With M4A, songs YouTube already sent as AAC are kept as they are. WAV files can't hold a cover.

A change counts for the songs saved after it. Files already in your folder stay as they are. To get one in another format, use [Export to folder](#export-to-folder).

## Download quality

Settings > Storage and downloads > **Download quality** lets downloads have a different quality from what you stream. **Same as playback**, which is what you start with, uses [Audio quality](Playback-and-audio-quality#audio-quality). You can also pick **Highest available**, **High** or **Low**. Better quality takes more space. Songs you already downloaded stay as they are: to change one, remove its download and download it again.

## Downloading your liked songs

- **Automatically download your liked songs** downloads each song you like. It can be off, on, or **Wi-Fi only**, and it's off until you change it. Turning it on also starts downloading the liked songs you don't have yet.
- **Remove the download with the like** takes that download away when you unlike the song. Songs you downloaded yourself stay.
- **Download all liked songs now** downloads every liked song you don't have yet, including the ones you deleted by hand. Tap it again to stop.

The last two need the first one to be on.

## Export to folder

**Export to folder** makes copies of songs from YouTube Music, in the format you choose. It's in a song's menu once InterTune has the whole song on your phone, because you downloaded it or it was kept while it played. Songs from your own files don't have it. For several songs at once, long press one, tick the others, then open the three dots in the bar at the bottom.

Pick the **File format**, the **Bitrate** if it's MP3 or M4A, and the **Folder**, then tap **Export**. Songs that aren't on the phone are left out and named at the end, and nothing is downloaded for them. Your download settings don't change.

## Download on Wi-Fi only

Settings > Storage and downloads > **Download on Wi-Fi only** holds downloads back until you are on a connection Android treats as unmetered. A Wi-Fi network you have marked as metered does not count, and an unmetered ethernet or hotspot connection does.

If you ask for a download while this is on and you are on mobile data, the song is queued instead of failing, and InterTune tells you "Queued. Will download when Wi-Fi is available". It starts on its own once you are back on Wi-Fi. Turning the switch on or off applies straight away, including to downloads that are already queued or running, so nothing is lost by changing your mind part way through.

While [Battery use](Battery-use) is on **Saver**, downloads wait for Wi-Fi even with this switch off. The switch then shows as on and greyed out, with a line under it saying Battery use set it. Leave Saver and it is back to how you set it.

## Clearing downloads

**Clear all downloads** only removes the downloads kept inside the app. Songs in your download folder and in extra import folders stay. This is on purpose, so one tap cannot wipe a folder of files. To remove a song from your download folder, use **Remove download** in its menu, which deletes its file.

**Tap to calculate download size** shows how much space your folder and your extra import folders take. It can take a moment on a large library.

## Extra copies in your folder

A bug in older versions could leave more than one copy of a song in the download folder. If that happened to you, a card at the top of Downloaded songs says how many copies there are and how much space they take. **Remove** takes them away and keeps one file of each song. **Not now** asks again a week later. Nothing is deleted until you tap **Remove**.

## Extra import folders

These are folders InterTune only reads songs from. Set them under Settings > Storage and downloads > Advanced > **Configure extra import locations…**. InterTune never adds, changes or deletes files there. If you tap **Remove download** on a song in one of them, it says "This file is in an extra import folder, only read: delete it there."

An extra import folder can't be a local media scan folder, sit inside one or hold one.

## Rescanning download folders

InterTune does not notice changes you make to the download folder or the extra import folders with a file manager straight away. If you add, remove, rename or move files there, use Settings > Storage and downloads > Advanced > **Rescan download folders…** to bring the app up to date. It's greyed out until you have a download folder or an extra import folder.

There is also an automatic pass. With Settings > Local media > **Scan automatically** switched on (it is on by default), InterTune refreshes the download folders when you open the app, though not more often than about once every 11 hours. The manual rescan is there for when you do not want to wait.

## Importing files from yt-dlp or anywhere else

You can hand InterTune files you downloaded elsewhere, as long as it can tell which YouTube song each one is:

- For `.opus`, `.m4a`, `.mp3`, `.flac` and `.wav` files, it looks for the song's YouTube link in the file's tags, where yt-dlp can keep it. If there isn't one, put the song's YouTube id in square brackets right before the extension, for example `my song [dQw4w9WgXcQ].opus`. The id has 11 characters.
- For any other type, such as `.mka` or `.webm`, it reads the last pair of square brackets in the name.

To import:

1. Copy the files into your download folder, or into a folder you have added under **Configure extra import locations…**. Subfolders are included, so you can keep them organised.
2. Run **Rescan download folders…**, in Settings > Storage and downloads > Advanced.

This system links files to songs InterTune already knows about. If what you actually want is to add a whole folder of music to your library, you want the local media scanner instead. See [Local media](Local-Media).

### If a file does not show up as downloaded

- **The song is not in the app's database yet.** Importing only attaches a file to a song InterTune has already seen, so a file on its own does nothing. Search for the song and add it to the queue, then rescan. For a lot of files at once it is quicker to put every song in a playlist, add the whole playlist to the queue, and then rescan.
- **The id is wrong or missing.** Check the tags or the name against the list above. It has to be the right id for that song.
- **The file is in the wrong place.** It has to sit in the download folder or in a folder you added as an extra import location. Nothing else is looked at.
- **The folder is not on your phone's own storage.** InterTune needs a folder on internal storage, an SD card or a USB drive. A folder handed over by another app, such as a cloud drive, does not work.
- **InterTune cannot play the file.** The app has to be able to decode what is inside, so stick to normal audio files.
- **The song is one of your local media songs.** Local songs are already tracked by the local media scanner and are skipped here.

## Hiding the folder from other apps

Other music apps can find the songs in your download folder, usually through Android's shared media index. If you don't want that, put an empty file named `.nomedia` in the folder. It keeps the folder out of that index, which hides it from apps that do not deliberately look inside `.nomedia` folders. InterTune still finds its own songs there, so downloads keep working normally.

InterTune does not create that file for you. Make it yourself with a file manager.

---

Something on this page wrong or missing? Open an issue at [github.com/ItzSkyeYT/InterTune/issues](https://github.com/ItzSkyeYT/InterTune/issues).
