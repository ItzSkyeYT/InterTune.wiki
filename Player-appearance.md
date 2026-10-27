<!-- wiki title: Player appearance -->
# Player appearance

These settings change how the now playing screen and the player controls look. They live in **Settings > Look and feel**, in the second box under the "Theme" heading.

## Player background style

**Settings > Look and feel > Player background style**

This sets what is drawn behind the cover art on the now playing screen.

- **Follow theme** puts nothing behind the player. You get the app's normal background colour.
- **Gradient** takes two colours out of the cover art and fades from one to the other down the
  screen, with the lighter one at the top.
- **Blur** shows the cover art itself, blurred and stretched to fill the screen.
- **Living blur** is the blur that moves with the music: the background breathes with the song and glows round the cover on every beat. Once it is picked, its own settings appear under it: **Living blur colours**, **Living blur strength** and **Living blur smoothing**.

**Blur** only appears in the list on Android 12 or newer, because the blur it uses does not work on
older versions. On Android 11 and older you get **Follow theme**, **Gradient** and **Living blur**.

The starting choice is **Blur** on Android 12 and newer, and **Gradient** below that.

A few things can change the picture without changing your setting:

- On a wide screen, **Blur** is drawn as **Gradient** instead. That catches tablets, and it also
  catches an ordinary phone turned sideways. The blurred image is made from a very small copy of the
  cover, 100 pixels across, and stretching that over a wide screen looks blocky. Your setting is left
  alone, so turning the phone upright gets the blur back.
- With Android's Battery saver switched on, the app stops reading colours out of the artwork, so
  **Gradient** stops following what is playing.
- While [Battery use](Battery-use) is on **Saver**, **Living blur** is drawn as **Blur**, or as **Gradient** on Android 11 and older. A line under the row says so, and leaving Saver brings Living blur back.
- With animations turned off in Android's settings, **Living blur** stands still, in the player and in the preview above its settings. A line under the preview says so.

One more thing you may notice. When you open the lyrics, an extra dim layer goes over the background
so the words stay readable. That happens with **Gradient** and **Blur**, not with **Follow theme**.

## Liquid glass

**Settings > Look and feel > Liquid glass**

Off unless you turn it on. It does two separate things.

The first is panels. The navigation bar at the bottom and the mini player become floating rounded
panels that you can partly see through, and whatever is behind them bends a little at the edges. The
row of play, skip and shuffle buttons on the now playing screen gets that same bending at the edges,
around a rounded bar, as long as **Group the player buttons** below is left on.

The second is colour on the now playing screen. Normally a flat dark (or light) wash is painted over
the background to keep text readable. Liquid glass fades that wash away and draws the artwork or the
gradient at about half strength over the app's own background colour instead. The result is less
flat and closer to the album's own colours.

Only the second half works on Android 12 and older. The bending needs a graphics feature that
arrived in Android 13. The text under the switch tells you which half you are getting:

- Android 13 or newer: "Floating glass panels for the navigation bar, mini player and transport
  controls, and richer artwork colours behind the now playing screen"
- Android 12 or older: "Richer artwork colours behind the now playing screen. The floating glass
  panels need Android 13 or newer"

"Transport controls" there means the row of play, skip and shuffle buttons.

A few more cases where you will see less than you expect:

- If **Player background style** is set to **Follow theme**, there is no artwork or gradient behind
  the player, so the colour half has nothing to change. The panels still work.
- On a large screen where the app puts a rail of tabs down the side instead of a bar along the
  bottom, the navigation bar and mini player panels are switched off. Nothing ever scrolls
  underneath them there, so there would be nothing to see through.
- While [Battery use](Battery-use) is on **Saver**, the panels stay where they are but are drawn as still frosted panes, without the live blur of what is behind them. A line under the switch says so.

## Group the player buttons

**Settings > Look and feel > Group the player buttons**

It stays greyed out until **Liquid glass** is on, and it is on by default. On screen it says:
"Puts shuffle, skip, play and repeat together inside one glass bar. Turn it off to have the buttons
sit on their own over the artwork. Needs Liquid glass to be on."

Like the other panels, that bar needs Android 13 or newer before there is anything to see.

## Glass intensity

**Settings > Look and feel > Glass intensity**

A slider from 0% to 100%, starting at 100%. It also only shows while **Liquid glass** is on, and it
controls both halves of it at once. On screen it says: "Higher is more see-through and more strongly
refracted; lower is closer to plain solid surfaces". Refracted is the bending at the edges of a
panel, like looking through the rim of a drinking glass.

So drag it up for more glass and down for less. At 0% the now playing background looks exactly as it
does with **Liquid glass** switched off, and the navigation bar and mini player panels go nearly
solid. The slider will not go fully clear even at 100%, on purpose: past a point, text behind a
panel starts colliding with the text on it.

If you are coming from v0.10.1-intertune.2, this slider used to work the other way round, and there
were two glass switches rather than one. It was flipped because people were dragging it down looking
for more glass and getting less.

## Player buttons

**Settings > Look and feel > Player buttons**

Two layouts for the buttons around the play controls, each shown as a picture. **Classic**, the one you start with, has a row of round buttons beside the song's title. **Connected** has two places instead. On screen it says: "Connected puts share and like together by the title, with lyrics, the sleep timer and the menu in a row under the controls."

## Pinned buttons

**Settings > Look and feel > Pinned buttons**

Picks which of **Share**, **Lyrics**, **Sleep timer** and **Like** stay on the player, or none of them. On screen it says: "What stays on the player. Everything else is in its menu." Tap a button to pin it, and tap it again to put it back in the menu.

Where they go depends on **Player buttons** above:

- **Classic** has one row beside the title. It holds up to three, or two while **Queue button** is on, because the queue button takes a place there. You start with the sleep timer and like.
- **Connected** has two places. **By the title** holds up to two, and you start with share and like. **Under the controls** holds up to three, and you start with lyrics and the sleep timer. A button can only be in one place, so pinning it in one takes it out of the other.

When a place is full, the other buttons are greyed out until you take one off. A button you add goes further from the menu, so the ones already there do not move. **Reset to default** brings back the buttons your layout started with.

Share, lyrics and the sleep timer are also in the player's three dots menu. Like is not, so with like unpinned, use the heart at the top of a song's menu in a list, or the heart on the [home screen widget](Home-screen-widget).

## Back from the queue closes the player

**Settings > Look and feel > Back from the queue closes the player**

Off by default. Normally, Back with the queue open closes the queue and leaves you on the player. Turn this on and Back closes the whole player instead. On screen it says: "Back from the queue takes you straight to the screen under the player. The player then opens on the queue if that is where you left it." That holds after a restart too.

---

Liquid glass, the intensity slider, the grouped buttons, Living blur, Connected, the pinned buttons and Back from the queue are InterTune's own. Upstream [OuterTune](https://github.com/OuterTune/OuterTune) does not have them, so do not report problems with them there. If something here is wrong or missing, open an issue at [InterTune](https://github.com/ItzSkyeYT/InterTune/issues).
