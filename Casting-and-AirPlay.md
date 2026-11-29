<!-- wiki title: Casting and AirPlay -->
# Casting and AirPlay

InterTune can play on a TV or a speaker on your Wi-Fi. Your phone sends the music and stays awake while it casts. It's the remote too: you pick songs, skip and change the volume on it as usual.

## What it can cast to

- A Chromecast or Google TV
- An AirPlay speaker, since 0.13
- A DLNA TV or speaker. Since 0.13 that includes speakers that only take uncompressed audio, like a Zeppelin Wireless.
- An FCast receiver, which needs FCast's Receiver app on the TV

HomePods, newer Apple TVs and Macs aren't in the list yet, because they don't play what InterTune sends. AirPlay speakers that ask for a password or a pairing code don't work either.

## Starting a cast

1. Connect your phone to the same Wi-Fi as the TV or speaker.
2. Tap the cast button on the player. It's by the song's title, and you can move it or take it off like the other [pinned buttons](Player-appearance#pinned-buttons). On a tablet it's at the top right of the player. If it isn't pinned, **Cast** is in the player's three dots menu.
3. Pick the TV or speaker in the list. Its row is its volume while it plays: slide along it to change it.

To come back to your phone, open the list again and pick **This phone**, or your headphones if they're connected. The music carries on from the same place. If nothing plays for 10 minutes, the cast ends by itself.

While you cast, the mini player's cover has a small badge. Turn on [Output button](Player-appearance#output-button) if you'd like the name of the TV or speaker under the player's controls too.

On a public Wi-Fi, others on it can reach the songs you cast.

## The sound while you cast

The equalizer and **Audio normalization** are heard where your phone makes the sound itself: on AirPlay speakers, and on speakers that only take uncompressed audio. Other TVs and speakers get the song as it is. Spatial audio and Skip silence don't work while casting.

**Signal path**, in the player's three dots menu, names the TV or speaker and says which of your settings it doesn't use. More on [Playback and audio quality](Playback-and-audio-quality#signal-path).

On an AirPlay speaker, a pause or a skip takes about two seconds to be heard, because the sound is sent ahead.

## If a TV or speaker isn't in the list

- Check that it's on, and on the same Wi-Fi as your phone. Guest networks often keep devices apart.
- Add it yourself with **Add by address**, at the bottom of the list: `192.168.1.20` for FCast, `chromecast 192.168.1.21` for a Chromecast, or the address of a DLNA device's description.
- It may be one of the devices InterTune can't cast to yet, listed above.

## If a cast stops

When InterTune loses the TV or speaker, it says why and pauses on your phone, so nothing suddenly plays out loud. Press play to carry on there, or cast again. A failed cast shows up in `Settings > About > Report a problem`.

In a [room](Listen-together), a guest who casts leaves the room's music while the cast lasts, and is back with the room when it ends.

---

Casting is InterTune's own. Upstream [OuterTune](https://github.com/OuterTune/OuterTune) does not have it, so report problems with it at [InterTune's issues](https://github.com/ItzSkyeYT/InterTune/issues), and say which TV or speaker it was.
