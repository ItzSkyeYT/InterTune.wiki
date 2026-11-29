<!-- wiki title: Listen together -->
# Listen together

With Listen together, your friends hear what you play at the same time, each on their own phone. One person starts a room, and the others join with a link, a code or a QR code. Each phone plays the songs from YouTube Music itself, so no music goes from one phone to another. It's new in 0.13.

Everyone in the room needs InterTune 0.13 and Android 8 or newer, and a connection. Nobody needs an account.

## Starting a room

Tap **Listen together** on Home, beside Account, or in the player's three dots menu. Then tap **Start a room**. The first time, InterTune asks for **Your name in rooms**, which is what the others see. You can change it in Settings > Listen together.

The room's sheet has three ways to invite people:

- **Share** sends a link. Tap it, and InterTune asks if you want to join. Without InterTune, it opens a page on intertune.app that shows the code.
- **Copy** copies the code.
- The QR code button shows a QR code. A friend can scan it with their phone's camera, or with **Scan a QR code** in InterTune.

**How rooms work** is a short tour. It opens by itself in your first room, then shows you what each part of the room's sheet does. You can open it again from the room's sheet or in Settings > Listen together.

On Android 13 and newer, starting or joining your first room may be when Android asks whether InterTune can send notifications.

## Joining a room

Tap the link you were sent. Or open **Listen together**, type or paste the code, and tap **Join**. If your friend is next to you, tap **Scan a QR code** and point your phone at theirs. InterTune only asks for the camera then, and you can take it back in Android's settings once you've scanned the code.

If you're hosting a room, joining another one closes yours for everyone. To keep it going, tap **Leave** in yours first and hand it on.

## Who controls the music

The host starts in control: they pick what plays and can change the queue. Everyone else is a guest, and guests listen, like in a Spotify jam:

- Their skip, shuffle, repeat and seek buttons are shown off.
- Their play button is **Mute**. It only mutes their own phone, which stays in step with the room. **Unmute** brings the sound back.
- Tapping a song asks whether to leave the room to play it.

If the host turns on **Let everyone control the music**, everyone can play, pause, skip, seek and change the queue for the whole room. It's on the room's sheet and in Settings > Listen together, and it's remembered for every room you make.

On the room's sheet, the star is the host and the ring is whoever is picking the music. The host can tap someone to give them control or to remove them from the room. **Choose the music** takes control back. Everyone is told who has control.

## Adding songs

Anyone in the room can add songs. Open a song's menu: **Play next** puts it right after the song playing, for everyone, and **Add to queue** puts it at the end of the room's queue. Guests can add up to 30 songs at a time, and songs that are only on their own phone can't be added.

Whoever is in control can tap a song to play it now, and the songs everyone added still play after it. Starting a whole album, playlist or radio switches the room to it, and the added songs that haven't played yet go right after its first song.

What other people play in a room never changes your own recommendations.

## Songs from your own files

When the person in control plays a song from their own files, the others hear it from YouTube Music. That can be a slightly different version, and the room says so. If it isn't on YouTube Music, the others don't hear it, and the room says that too. A file downloaded from YouTube plays for everyone as that exact song. Your file itself never leaves your phone.

## Leaving or closing a room

When a guest taps **Leave**, the others keep listening. When the host taps it, InterTune asks:

- **Hand it to** someone, named there, and the room goes on with them as the host. It's whoever is in control, or else whoever has been there longest.
- **Close the room**, and everyone leaves. The code stops working, so nobody can join any more.

If there's nobody to hand it to, the host can only close it.

## If it's out of step

The room's sheet shows how far apart your phone and the room are. Three settings in Settings > Listen together can help:

- **Sound delay on this phone**: Bluetooth headphones and speakers play late. Set how late, and your phone makes up for it in rooms.
- **Allowed gap**: how far apart the phones can be before they're nudged back. Lower keeps them tighter, higher corrects less often.
- **Catch-up speed**: how much a phone speeds up or slows down to catch up. Higher is quicker, but easier to hear.

If your connection is too slow to keep up, your phone jumps to where the room is, or the room tells you it can't keep up and you hear it a bit behind.

## Casting in a room

A guest who [casts](Casting-and-AirPlay) to a TV or speaker leaves the room's music while the cast lasts, and is back with the room when it ends.

## Who can hear what's in a room

Rooms talk through public relays, servers that pass messages along. Every message is encrypted with the room code, so only people who have the code can read it. Share it only with people you want in the room, because anyone with the code can join. The host sees who joins and can remove them.

In the link, the code comes after a `#`. That keeps it out of intertune.app's logs and out of chat apps' link previews.

If you clear your name, the others see your phone's model, never the name your phone has in Android's settings.

## If it doesn't work

- **"Nobody answered in this room. It may be closed, or the code may be wrong."** Check the code, and ask the host if the room is still open.
- **"Connecting to the relays"** doesn't go away: try other Wi-Fi or mobile data.
- **"This song isn't available to you. You'll hear the host's next one."** YouTube doesn't play that song for you.
- **"The host is away"**: the host's phone stopped answering. If it doesn't come back, the room ends.
- **Listen together isn't there**: it needs Android 8 or newer.

Still stuck? Open `Settings > About > Report a problem` while you're in the room. The report then says how the room went.

---

Listen together is InterTune's own. Upstream [OuterTune](https://github.com/OuterTune/OuterTune) does not have it, so report problems with it at [InterTune's issues](https://github.com/ItzSkyeYT/InterTune/issues).
