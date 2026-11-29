<!-- wiki title: Song recognition -->
# Song recognition

InterTune can name a song that is playing. Shazam recognises it, and InterTune then finds it on YouTube Music so you can play it or add it to a playlist. You do not need an account for this. It can listen to the room through the microphone or, on Android 10 and later, to the sound your own phone is playing, such as a short video.

## Where to start it

- **In the app.** Tap the sound bars button next to the settings gear, in the search bar at the top. It opens the "What's playing?" screen.
- **In Quick Settings.** InterTune has three tiles, listed below. Add the ones you want from the edit mode of your Quick Settings panel.
- **On the home screen.** The "What's playing?" widget is one button that opens the screen, already listening. It sits in the widget list next to the [music widget](Home-screen-widget).

The three tiles:

- **Song around you** opens the What's playing? screen, already listening through the microphone.
- **Song on this device** names the song your phone is playing, without leaving the video or app it is in. See below.
- **What's playing?** asks which of the two, then starts it. On Android 9 and older it goes straight to listening around you.

## Around you, or on this device

Under the big button on the What's playing? screen, two buttons pick what it listens to: **Around you**, through the microphone, or **On this device**, the sound your phone itself is playing. On this device needs Android 10 or later. It works with headphones in, and in a loud room where the microphone would hear nothing useful.

Android only lets an app hear other apps through screen recording, so for On this device it asks you first. InterTune takes the sound alone, never the picture, and only for that one listen. It leaves out its own music, and some apps do not allow their sound to be recorded at all.

Under those, two cards pick when it stops. **Listen once** names one song, then stops. **Keep listening** keeps going until you stop it, even with the screen off, and lists every song it hears.

If you refuse the microphone, your music keeps playing, and a line under the button opens Android's settings so you can allow it.

## With no connection

Since 0.13, song recognition works offline. With no connection, InterTune keeps what it heard, as the fingerprint your phone makes of it and never the sound. Once you're back online, it names the songs, sends you one notification, and adds them to **What you have heard** at the time you heard them. Until then, that list says "Waiting for a connection".

## What you have heard

The clock button at the top of the What's playing? screen opens **What you have heard**, every song it has named. Each one has its cover and its menu, like a song in any other list.

## Song on this device

This Quick Settings tile is for a song in a video or in another app, when you do not want to leave it. It needs Android 10 or later.

1. Tap **Song on this device** while the song plays. The first time, InterTune asks for the microphone permission, which Android wants for the phone's own sound too, and on Android 13 and later for notifications, which is how the song reaches you.
2. The first time only, a short note explains why Android is about to ask to record the screen. Tap **Continue**.
3. Android asks whether InterTune may start recording or casting. Allow it. The video stays where it is, and a notification shows while InterTune listens. It stops recording as soon as it has the song.
4. Another notification gives you the song: its name, the artist and "tap to open in InterTune". Tap it to find the song in InterTune, to play it or add it to a playlist.

If the notification says "No song found on this device", try again while the song is playing. If it says no sound came through from the device, InterTune heard silence: it leaves its own songs out, and some apps block recording.

## Settings

The rest is in Settings > Song recognition:

- **Keep listening**: the big button keeps going until you stop it, instead of naming one song and finishing.
- **Pause my music while listening**: only when the sound is coming from the phone itself.
- **Add matches to the playlist**: while you listen from a playlist, a song it is sure about is added without asking. Songs it is unsure about are never added.
- **Keep the screen on while listening**. Listening carries on with the screen off either way.
- **How long to listen**.
- **Clear** empties **What you have heard** and stops any listening. Songs you saved as a playlist stay.

---

Song recognition is InterTune's own. Upstream [OuterTune](https://github.com/OuterTune/OuterTune) does not have it, so report problems with it at [InterTune's issues](https://github.com/ItzSkyeYT/InterTune/issues).
