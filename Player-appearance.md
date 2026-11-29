<!-- wiki title: Player appearance -->
# Player appearance

These settings change how the now playing screen and the player controls look. They live in **Settings > Look and feel**, in the second box under the "Theme" heading, unless it says otherwise.

## Player background style

**Settings > Look and feel > Player background style**

This sets what is drawn behind the cover art on the now playing screen.

- **Follow theme** puts nothing behind the player. You get the app's normal background colour.
- **Gradient** takes two colours out of the cover art and fades from one to the other down the screen, with the lighter one at the top. A black and white cover gives a light grey.
- **Blur** shows the cover art itself, blurred and stretched to fill the screen.
- **Living blur** is the blur that moves with the music. Once it is picked, a sample appears under it. Tap **Edit** on the sample to set its colours, intensity and smoothing on the whole screen, with the music playing. The eye hides the controls so you can see the background, and **Reset** puts everything back.

**Blur** only appears in the list on Android 12 or newer, because the blur it uses does not work on older versions. On Android 11 and older you get **Follow theme**, **Gradient** and **Living blur**.

The starting choice is **Blur** on Android 12 and newer, and **Gradient** below that.

A few things can change the picture without changing your setting:

- On a tablet, **Blur** is drawn as **Gradient** instead. The blurred image is made from a very small copy of the cover, 100 pixels across, and stretching that over a big screen looks blocky. A phone turned sideways keeps its Blur since 0.13.
- While [Battery use](Battery-use) is on **Saver**, **Living blur** is drawn as **Blur**, or as **Gradient** on Android 11 and older. A line under the row says so, and leaving Saver brings Living blur back.
- With animations turned off, in Android's settings or with [Animations](#animations), **Living blur** stands still, in the player and in its sample. A line under the sample says so.

One more thing you may notice. When you open the lyrics, an extra dim layer goes over the background so the words stay readable. That happens with every style except **Follow theme**.

## Liquid glass

**Settings > Look and feel > Liquid glass**

Off unless you turn it on. It does two separate things.

The first is panels. The navigation bar at the bottom and the mini player become floating rounded panels that you can partly see through, and whatever is behind them bends a little at the edges. The row of play, skip and shuffle buttons on the now playing screen gets that same bending at the edges, around one rounded bar. (Before 0.13, a "Group the player buttons" switch could turn that bar off. It's gone, and the buttons always share the bar.)

The second is colour on the now playing screen. Normally a flat dark (or light) wash is painted over the background to keep text readable. Liquid glass fades that wash away and draws the artwork or the gradient at about half strength over the app's own background colour instead. The result is less flat and closer to the album's own colours.

The bending needs a graphics feature that arrived in Android 13. On Android 12 and older you get the colours, and since 0.13 the tabs and the mini player float as a dock too, without the glass. The text under the switch tells you which one you are getting:

- Android 13 or newer: "Floating glass panels for the navigation bar, mini player and controls, with richer colours behind the player."
- Android 12 or older: "Richer artwork colours behind the now playing screen, and the tabs and mini player float as a dock. The glass itself needs Android 13 or newer"

A few more cases where you will see less than you expect:

- If **Player background style** is set to **Follow theme**, there is no artwork or gradient behind the player, so the colour half has nothing to change. The panels still work.
- On a large screen where the app puts a rail of tabs down the side instead of a bar along the bottom, the navigation bar and mini player panels are switched off. Nothing ever scrolls underneath them there, so there would be nothing to see through. A phone turned sideways has that rail too, but its mini player and its search bar keep their glass.
- While [Battery use](Battery-use) is on **Saver**, the panels stay where they are but are drawn as still frosted panes, without the live blur of what is behind them. A line under the switch says so.

## Glass intensity

**Settings > Look and feel > Glass intensity**

A slider from 0% to 100%, starting at 100%. It only shows while **Liquid glass** is on, and it controls both halves of it at once. Drag it up for more glass and down for less, and watch the sample above it on Android 13 or newer.

At 0% the now playing background looks exactly as it does with **Liquid glass** switched off, and the navigation bar and mini player panels go nearly solid. The slider will not go fully clear even at 100%, on purpose: past a point, text behind a panel starts colliding with the text on it.

If you are coming from v0.10.1-intertune.2, this slider used to work the other way round, and there were two glass switches rather than one. It was flipped because people were dragging it down looking for more glass and getting less.

## Player buttons

**Settings > Look and feel > Player buttons**

Two layouts for the buttons around the play controls, each shown as a picture. **Classic**, the one you start with, has a row of round buttons beside the song's title. **Connected** has two places instead. On screen it says: "Connected puts cast, share and like by the title, and lyrics and the menu in a row under the controls."

Repeat and shuffle stand on a lit box when they are on. The plain icon means off.

## Pinned buttons

**Settings > Look and feel > Pinned buttons**

Picks which buttons stay on the player, and where. They can be **Share**, **Lyrics**, **Sleep timer**, **Like** and **Cast** and, since 0.13, almost any entry of the player's three dots menu: **Start radio**, **Add to queue**, **Add to playlist**, **Remove from playlist**, **Download**, **Add to library**, **View artist**, **View album**, **Open file location**, **Details**, **Equalizer**, **Tempo and Pitch**, **Signal path**, **Recentre** and, from Android 8, **Listen together**. Since 0.13 each place on the player is drawn as a box, and the buttons that aren't on the player are under **Not shown**.

A button that can't do anything for the song playing is greyed out, and a tap on it says why. **Download**, for example, doesn't work for a file that's already on your phone.

Hold a button and drag it into a box, from one box to another, or back to **Not shown**. Or tap it and pick **Put by the title**, **Put under the controls** or **Remove**. TalkBack has the same moves. A place that's full says **Full** and won't take another button.

The boxes depend on **Player buttons** above:

- **Classic** has one row, **By the title**. It holds up to three buttons, or two while **Queue button** is on, because the queue button takes a place there. A new install starts with cast and like.
- **Connected** has two. **By the title** holds up to two, and a new install starts with cast, share and like. **Under the controls** holds up to three, and a new install starts with lyrics. A button can only be in one place.

Cast doesn't count towards how many fit. If you installed InterTune before 0.13, the update keeps your buttons and adds cast. If you hadn't changed them, the sleep timer stays where it was too, where a new install only has it in the menu.

The three dots button moves the same way, between **By the title** and **Under the controls**, but it's always on the player. In Classic, only the three dots can go under the controls.

**Reset to default** brings back the buttons a new install has for your layout. It doesn't move the three dots.

Share, lyrics and the sleep timer are also in the player's three dots menu, and cast is there when it isn't pinned. Like is not, so with like unpinned, use the heart at the top of a song's menu in a list or in the queue, or the heart on the [home screen widget](Home-screen-widget).

## Output button

**Settings > Look and feel > Output button**

Off unless you turn it on. It shows where the music plays, such as this phone, your headphones or a TV, under the player's controls. Tap it to [cast](Casting-and-AirPlay). Before 0.13 it was always there. Now the cast button is one of the [pinned buttons](#pinned-buttons).

## Back from the queue closes the player

**Settings > Look and feel > Back from the queue closes the player**

Off by default. Normally, Back with the queue open closes the queue and leaves you on the player. Turn this on and Back closes the whole player instead. The player then opens on the queue if that is where you left it, after a restart too.

## Animations

**Settings > Look and feel > Animations**, at the top of the page

Turn it off and screens change at once and backgrounds stand still, which is easier on older phones. If animations are off in Android's settings, they're off in InterTune too, and this switch is greyed out.

## Vibration

**Settings > Look and feel > Vibration**, at the bottom of the page

How strongly buttons, the seek bar and the queue vibrate: off, or five steps from faint to strong. It starts on strong. On Android 10 and older, the steps feel the same.

## Three-dot menus

Hold any entry in a three dots menu to choose what that menu shows. Tap an entry to move it under **Hidden**, or tap it there to bring it back, then tap **Done**. The menus of songs share one choice, and the player's menu has its own. A menu with hidden entries says how many there are at its end, with **Edit** beside it.

**Settings > Look and feel > Three-dot menus** has **Show all**, which brings everything back in every menu.

---

Liquid glass, the intensity slider, Living blur, Connected, the pinned buttons, Animations, Vibration, the menu choices and Back from the queue are InterTune's own. Upstream [OuterTune](https://github.com/OuterTune/OuterTune) does not have them, so do not report problems with them there. If something here is wrong or missing, open an issue at [InterTune](https://github.com/ItzSkyeYT/InterTune/issues).
