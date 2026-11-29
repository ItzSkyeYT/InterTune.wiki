<!-- wiki title: Lyrics -->
# Lyrics

InterTune shows lyrics over the now playing screen. Open them with the lyrics button on the player, if it is one of your [pinned buttons](Player-appearance#pinned-buttons), or with **Toggle lyrics** in the player's three dots menu. Synced lyrics, the ones with a time on each line, light up each line as it is sung.

Two buttons sit at the bottom right of the lyrics. The cross closes them, and the three dots open the lyrics' own menu.

## Lyrics timing

If a song's synced lyrics run ahead of the singing or behind it, open the lyrics' menu and tap **Lyrics timing**. It is only there for synced lyrics, and only for the song playing.

A bar takes the place of the buttons at the bottom, so the lines stay in sight while you listen:

- Drag the slider to move the lyrics up to 5 seconds earlier or later.
- Tap the minus or plus button to move them a tenth of a second at a time.
- The bar says where they stand, such as "0.4 s earlier", or "Original timing".
- **Reset** puts them back to their original timing, and the tick closes the bar.

The highlight follows each move straight away, so you can match it to the singing by ear. The move is kept for that song only, and it stays after the app is closed. If you swap the song's lyrics for others, with **Search** or **Refetch** in the same menu, or remove them with **Delete**, the new lyrics start from their own timing.

## Follow the song

**Settings > Lyrics > Advanced > Follow the song**. On by default.

On, the lyrics keep the line being sung in view, and glide back to it when you let go after scrolling. Off, each song's lyrics open on the line being sung, then stay wherever you scroll them, so you can read ahead or back. The line being sung lights up either way.

**Advanced** is folded away at the bottom of the Lyrics settings. Tap it to open it.

## Where lyrics come from

**Settings > Lyrics > Lyrics sources** lists the places InterTune asks for lyrics, in this order at first: **Better Lyrics**, **YouTube captions**, **LRCLIB**, **KuGou** and **YouTube Music**. Drag them to change the order, untick the ones you don't want, then tap OK. Lyrics with a time on each word or line come before plain text.

If a song's lyrics are wrong, open the lyrics' menu: **Search** looks for others to pick from, **Refetch** asks the sources again, and **Edit** lets you change them yourself.

## Word-by-word lyrics

**Settings > Lyrics > Advanced > Word-by-word lyrics** lights each word as it's sung. It was called "Karaoke style lyrics" before 0.13. It's off by default, and it needs lyrics with a time on each word, which not every song has.

Android's battery saver doesn't stop it since 0.13. If you pick **Saver** yourself in [Battery use](Battery-use), whole lines light up instead, and a line under the setting says so.

## Share lyrics

Long-press a line in the lyrics, pick the lines you want, and share them as a picture or a video. A picture takes up to 5 lines. A video takes up to ten minutes of the song (one minute before 0.12.7), with the song playing under the words, and the screen stays on while it is made. With Living blur on, the video's background moves with the music, as it does in the player. With word-by-word lyrics on, the video lights each word too, if the song has word times. Since 0.12.8, **Save** keeps the picture or the video on the phone instead, in Pictures/InterTune or Movies/InterTune: it sits between **Cancel** and **Share**. If a video cannot be made, the window says which step stopped, and the failure shows in **Report a problem**.

---

Lyrics timing, Follow the song and Share lyrics are InterTune's own. Upstream [OuterTune](https://github.com/OuterTune/OuterTune) does not have them, so report problems with them at [InterTune's issues](https://github.com/ItzSkyeYT/InterTune/issues), and say which song it was.
