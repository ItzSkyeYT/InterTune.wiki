<!-- wiki title: Music library -->
# Managing your music library

## Playlist types

InterTune has three kinds of playlist:

1. Local
2. Synced (you can edit these)
3. Remote (playlists you saved from YouTube Music but did not make)

The player queue is not a playlist. It is a queue.

Each kind has its own icon in the list:

<img src="https://raw.githubusercontent.com/ItzSkyeYT/InterTune/visionos-fix/assets/wiki/playlist_types.png" alt="The three playlist types shown side by side" width="400">

### Local playlists

A local playlist lives only inside InterTune. YouTube Music never sees it, and nothing you do to it touches your account. Everything works here: rename it, drag songs into a new order, add songs, remove songs. Dragging needs the sort set to "Custom order" and the padlock button next to the sort open, which it is until you tap it shut.

It is also the only kind of playlist that can hold [local files](Local-Media), meaning music already stored on your phone rather than streamed.

To make one, tap the three dots next to the playlist count on the Playlists screen and pick "Create playlist". If you are signed in and [Sync mode](#synced-playlists) is on read and write, that dialog has a "Sync Playlist" switch. Leave it off and you get a local playlist. You can't change that afterwards, as the dialog says ("Syncs with YouTube Music. You can't change this later, and local songs can't be added."), so decide before you tap done. Otherwise, every playlist you make is a local one.

### Synced playlists

A synced playlist is one of your own YouTube Music playlists, kept in step with your account. You can rename it, reorder it, and add or remove songs, and InterTune sends the change to YouTube Music as well.

You cannot put local files in one. When one of the songs you are adding is a file on your phone, the "Add to playlist" dialog says so near the top: "Adding files from this phone to a playlist synced with YouTube Music is not supported."

Deleting a synced playlist deletes it from your YouTube Music account too, not just from your phone.

Two settings control how syncing behaves.

**Settings > Account and sync > Sync mode** decides whether your account syncs by itself, and whether you are allowed to change these playlists at all.

- "View and change the account's YouTube Music library (read and write)" allows editing. This is the default.
- "View the account's YouTube Music library (read only)" shows them but blocks editing. With this on, "Add to playlist" only offers your local playlists, and it puts a red line at the bottom of the list reading "Playlists missing? Click here to enable sync read-write mode in settings". Tapping that line opens the Account and sync settings screen so you can switch it.
- "Off" stops the sync that runs by itself. It doesn't change what you can edit: that stays as it was before, read and write unless you had picked read only. "Trigger manual sync" still works.

Local playlists stay editable either way.

**Settings > Account and sync > Conflict resolution** decides what happens when your copy of a playlist and YouTube's copy disagree.

- "Keep all local content, add new remote content" keeps everything you already have and only pulls in what is new on YouTube. This is the default.
- "Overwrite local content with remote content" makes YouTube's copy win, so anything in your copy that is not on YouTube gets dropped.

A playlist that came from YouTube Music also has a sync button in its header. It refreshes that one playlist there and then, and replaces your copy of it with YouTube's. It is greyed out when you have no internet.

### Remote playlists

These are playlists you saved or liked but did not create, so somebody else owns them. You cannot reorder them or add and remove songs, and they cannot hold local files.

Whether one opens without internet depends on how you saved it. If you saved it from inside InterTune by tapping the heart, the track list is stored on your phone and it opens offline. If it arrived from your account during a sync, only the playlist itself is stored, so InterTune has to fetch the track list from YouTube Music each time you open it. Either way the songs stream from YouTube Music unless you downloaded them first.

To unsave one, tap the three dots next to it (in grid view, long press it instead) and tap the heart in the top row of the menu.

## Liked songs, Downloaded songs and Favorite artists

Above your playlists you may see three "Auto playlist" entries: "Liked songs", "Downloaded songs" and "Favorite artists". They are not really playlists. The first two are a live view of every song you have liked or downloaded, and the third is a mix of songs by the artists you liked, so there is nothing to edit or reorder. To hide all three, turn off Settings > Library and content > Advanced > Show playlists for liked and downloaded songs in library.

## Your library in your own order

Since 0.13 you can put your playlists, albums and artists in the order you want. Open the list and pick "Custom order" in its sort, then drag each one by its handle. It works on the Library page too, where all three are together, and it's the same order on both. The padlock button next to the sort locks it, so nothing moves by accident.

## A playlist's cover

Open one of your playlists and tap its cover, or tap the pencil and then "Change cover". A change shows straight away, and you can pick:

- "Automatic", which is the first song's cover
- "A photo", from your phone
- the cover of one of the playlist's songs

A playlist synced with YouTube Music can have your cover too. It stays on this phone, and YouTube Music keeps its own. "Automatic" gives you YouTube's back.

## Adding songs from a playlist's search

In a playlist you can edit, tap the magnifying glass. The button at the end of the search field switches between searching the playlist and searching YouTube Music. Each song found on YouTube Music has an add button, so one tap puts it in the playlist.

## Songs saved twice

When "Liked songs", your library's songs or a playlist you can edit has a song in it more than once, a round button with a number shows beside Play and Shuffle. Tap it, pick the copy to keep for each song, and the others are taken out. Nothing is deleted from your phone, and Undo brings them back.

## Removing several songs at once

In a playlist you are allowed to edit, long press a song to start selecting. Tick the others you want gone, then tap the three dots in the bar at the bottom of the screen and pick "Remove from playlist". On a synced playlist they are removed from YouTube Music too.

This one is specific to InterTune. [OuterTune](https://github.com/OuterTune/OuterTune), the upstream project InterTune is forked from, still makes you remove songs one at a time.

## Blocking an artist

Since 0.13, "Block artist" takes an artist's songs, albums and picture out of InterTune: out of search, Home, radios, your library and your playlists. If one of their songs still comes up, it's skipped. It's in a song's menu, and on the artist's page as a button. If the song has several artists, InterTune asks which one.

Settings > Library and content > **Blocked artists** lists everyone you blocked, with **Unblock**. You can also search for an artist there to block them. Once you unblock an artist, their songs and albums come back where they were.

"Never this artist (recommendations)", on a Quick picks card, is different: it only keeps an artist out of the recommendation rows.

## Keeping one song from playing

Since 0.13, "Don't play this song", in a song's menu or in the player's, keeps a song out of radios and autoplay, along with other uploads of the same song. It stays in your playlists and your queue, greyed out, and is skipped. It still plays when you tap it yourself.

To undo it, open the same song's menu and tap "Allow this song again", or go to Settings > Recommendations > **Exclusions** and tap **Lift**.

Neither of them changes anything in your YouTube account.
