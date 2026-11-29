<!-- wiki title: Playback and audio quality -->
# Playback and audio quality

Everything here is in Settings > Player and audio, unless it says otherwise.

## Audio quality

Settings > Player and audio > Audio quality. There are four choices.

- **Highest available**. Always the biggest version YouTube offers for that song, on any connection.
- **Auto**. This is what you get if you never touch the setting. On Wi-Fi it takes the best version of the song. On mobile data it takes a middle one, better than the smallest and still light on data. (To be exact, it goes by whether your phone counts the connection as one that costs data, so a Wi-Fi network you have marked as metered counts as mobile data here.) A song you first played on mobile data is fetched again at full quality once you play it on Wi-Fi.
- **High**. Always the best version, including on mobile data.
- **Low**. Always the smallest version, including on Wi-Fi.

None of them is lossless: YouTube Music has no lossless audio. More on [Sound quality and lossless](Sound-quality-and-lossless).

InterTune does not pick a bitrate of its own. It asks YouTube which versions of that song exist and takes the biggest, a middle one or the smallest from that list, so what you actually get depends on the song. Opus sounds better than AAC for the space it takes, so where two versions are close in size, Auto on Wi-Fi, High and Highest available take the Opus one, and Low leans that way too.

While [Battery use](Battery-use) is on **Saver**, Auto streams at Low on mobile data, and a line under the row says so. High and Highest available stay as you chose them.

This only affects songs streamed from YouTube. Files already on your phone play exactly as they are.

Downloads use the same setting, at the moment you download, unless you pick a [Download quality](Downloading-Songs#download-quality) of their own. On Auto that means a download started on mobile data is a middle one, not the best. Songs you already downloaded stay as they are. To change one, remove its download and download it again.

## Audio normalization

Settings > Player and audio > Audio normalization. On by default. It turns loud songs down so nothing suddenly blares out after a quiet track. It can only turn things down and never up, so everything ends up quieter, sometimes quite a lot quieter. Turn your device volume up to get that back.

Songs stored on your phone are left alone, because the app has no loudness figure for them. YouTube supplies that figure for its own songs.

## Skip silence

Settings > Player and audio > Skip silence, just under Audio normalization. Off by default. When it is on, the player skips over silent stretches instead of playing them, which helps with live recordings and with tracks that have minutes of nothing at the end.

It works by listening for quiet, not by understanding the song, so quiet intros and fade outs can get shortened too. If songs start sounding clipped, turn it back off.

## Varispeed, and Tempo and Pitch

**Tempo and Pitch**, in the player's three dots menu, changes a song's speed and pitch separately. It was called "Advanced" before 0.13. Between 90% and 110%, the speed moves 1% at a time.

Settings > Player and audio > **Varispeed**, off unless you turn it on, makes the pitch follow the speed, like a record player: faster sounds higher and slower sounds lower. Tempo and Pitch then only shows the speed. Turn it off and the song goes back to its own pitch, at whatever speed you set.

## Equalizer

Settings > Player and audio > **Equalizer**, or **Equalizer** in the player's three dots menu, has ten bands. Use one of the ready curves, move the bands yourself, or search for your headphones under **Your headphones** to use the curve AutoEq measured for them.

## Fix song volumes

Settings > Player and audio > Fix song volumes.

Normalization needs to know how loud a song is, and for some songs that number never arrived from YouTube. The app assumes those songs are loud and turns them down by a fixed amount, which is only a guess, so they can end up a bit louder or a bit quieter than the rest.

Tap **Fix song volumes** and the app looks the real numbers up. The line underneath tells you how many songs still need it, and the setting is greyed out when there is nothing to do. It needs an internet connection. It only looks at songs you have played or downloaded before, and it leaves files on your phone alone. Tap it again while it is running to stop it. If YouTube starts refusing the requests it stops on its own and tells you to try again later. The song playing right now is skipped on purpose and gets picked up the next time you run it.

## Signal path

This one is in the player, not in Settings: tap the three dots button on the now playing screen, then **Signal path**. It shows what happens to the song playing right now, from where it comes from to where you hear it, one row per step:

- where it comes from, YouTube or this phone, with its format and bitrate
- **Audio normalization**: off, not needed for this song, or how many dB it was turned down to match your other songs
- **Equalizer**, **Spatial audio** and **Speed and pitch**: off or normal, or what they are doing
- **Skip silence**, when it is on
- where it plays, such as the phone speaker or your headphones by name, and the phone's media volume

A green dot means untouched, an amber dot means a setting you chose is changing the sound, and a grey dot says where it plays. If a song sounds wrong, the amber rows are the settings to look at first.

While you [cast](Casting-and-AirPlay), it names the TV or speaker and shows its volume, and says which of your settings it doesn't use.

## The queue

- Swipe a song sideways and let go to take it out. **Undo**, in the bar that comes up, brings it back.
- To take out several, long press one, tick the others, then pick **Remove from queue** in the three dots of the bar at the bottom. You can undo that too.
- In a long queue, the song that's playing stays at the top or bottom of the list when you scroll away from it. Tap it to go back to its place.
- Any song's menu has a heart at the top.

## What plays after the last song

With Settings > Player and audio > **Auto load more songs** on, as it is by default, a radio keeps going, and since 0.13 an album carries on with a radio from its last song. A playlist, your liked songs or files on your phone still stop at their end.

If YouTube Music refuses a radio, InterTune asks for it in other ways first. If none of them work, it picks songs from your own listening, marked "Picked by InterTune" in the queue.

## Sleep timer

Open it from the player's three dots menu, or from its button on the player if you [pinned it](Player-appearance#pinned-buttons). Tap **Start** once you've picked when the music stops:

- **In**: after a number of minutes. Drag the slider for up to two hours, or tap the line above it to type a longer time.
- **At**: at a clock time.
- **End of**: at the end of the song, the album or the queue. This starts straight away, without **Start**.

**Let the song finish** waits for the end of the song that's playing when the time is up. **Fade out** turns the volume down bit by bit before the music stops. Set how long that takes in Settings > Player and audio > **Fade out before stopping**, where 0 means no fade. **Every night** starts the timer by itself each day at the time you pick, the same as **Sleep timer on a schedule** in those settings.

While the timer runs, a notification counts down, with +5 min, +15 min and Stop. On Android 13 and newer, that needs notifications: InterTune asks once, the first time you start a sleep timer, a download or a room. If you said no, allow them in Android's settings for InterTune. The timer works either way.

## Podcasts and videos in their own language

When YouTube dubs a podcast or a video into other languages, InterTune plays the language it was made in, since 0.13.

## Audio offload

Offload is a different way of playing sound, where a dedicated chip in your phone does the work instead of the main processor. It can save battery. It also breaks playback on a lot of phones.

Its switch is off, and it is hidden. Go to Settings > Advanced, scroll down to the Debug section, and turn on **Enable developer settings**. **Enable offload** then appears below it, along with **Gapless offload**, which stays greyed out until Enable offload is on. Gapless offload only takes effect after you close the app and open it again.

[Battery use](Battery-use) on **Saver** uses offload as well, without that switch.

Offload skips InterTune's own sound processing, so the app leaves it aside while something needs that processing: **Skip silence**, a speed or pitch other than normal, the **Equalizer**, **Spatial audio**, **Fade between tracks**, or a sleep timer that is counting down. Those keep working, and offload takes over again once they are off. Audio normalization is not affected and keeps working either way.

Read [Audio offload](Audio-offload) before you switch it on. That page lists what goes wrong and on which phones.

## Saving data

Two more settings worth knowing about, both in Settings > Storage and downloads.

**Download on Wi-Fi only**, under Downloaded songs, is off by default. Turn it on and downloads wait for Wi-Fi. Ask for one while on mobile data and a message tells you it has been queued, then it starts by itself once you are back on Wi-Fi. Turning the setting on halfway through a download is safe, anything in progress just pauses and carries on later. [Battery use](Battery-use) on **Saver** holds downloads for Wi-Fi in the same way.

**Maximum song cache size**, under Song Cache, keeps the songs you stream on the phone, so playing the same song again does not spend your data a second time. A new install starts at 256 MB. An install updated from an older version keeps what it had, which is Off unless you picked a size. Once that space is full, the songs you have not played for the longest are dropped first. There is an Unlimited option if you would rather not set a limit. Changing this needs an app restart.
