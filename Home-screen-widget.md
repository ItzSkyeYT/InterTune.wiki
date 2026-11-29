<!-- wiki title: Home screen widget -->
# Home screen widget

InterTune has a widget for your home screen. It shows what is playing with its buttons, and it can also show a list of songs to start one from, such as Quick picks. It keeps working while the app is closed. Every widget you add has its own settings, so two widgets side by side can look completely different.

## From InterTune's settings

Since 0.13, **Settings > Widgets** shows each widget on your home screen with its style and main choices. A change there shows on the widget straight away, and **All options** opens all of that widget's settings. **Add** beside **Now playing** or **What's playing?** asks your home screen to add it. Some home screens don't take widgets from apps: add them from the home screen's own list instead, as below.

## Adding it

Long press an empty spot on your home screen, open the list of widgets and find InterTune. The music widget is called "Now playing". The other one, "What's playing?", is a single button that names the song playing around you: see [Song recognition](Song-recognition).

Drop it on the home screen and its settings open, with a preview of the widget at the top. Tap **Done** to keep it. If you leave without tapping Done, the widget is not added.

To change a widget later, use **Settings > Widgets**, or long press it and use your home screen's option to edit or set up the widget. What that option is called depends on the phone.

## Styles

The first setting, **Style**, picks how the widget is drawn.

- **Cover**, the style a new widget starts with: the cover beside or above the song, on a background taken from the cover's colours.
- **Full cover**: the cover fills the whole widget, with the song's name over it and the buttons on one pane of glass.
- **Shelf**: what is playing along the top, and under it a list of covers to tap. It can also show the list alone. While its list is empty, it shows what's playing. Since 0.12.7 it comes in three looks, picked under **Look**: **Big cover**, **Crate** and **Records**.

Each style is laid out for every size, so the widget changes shape when you resize it rather than just shrinking. At one cell it is the cover with a play button. On a tablet or the inside screen of a foldable, a wide **Cover** or **Full cover** shows Up next beside what is playing. **Shelf** fits more rows of covers as it grows taller.

## The other settings

- **What this widget shows**, **Which list** and **How many rows** are for Shelf only. A Shelf holds **What's playing, and a list**, or **A list** on its own. The list is **Quick picks**, **Forgotten favorites**, **Keep listening** or **Recently played**, with as many rows as you pick, or **As many as fit**.
- **Background**, for Cover and Shelf: **From the artwork**, **Follow the system**, **Dark**, **Light** or **None**, and **Background opacity** for how solid it is. Cover starts on From the artwork, Shelf on Follow the system. Full cover is always drawn on its cover.
- **Buttons**: **Previous, play and next**, **Play and pause only** or **None**.
- **Text size**: **Small**, **Normal** or **Large**.
- **Show**: **Artwork** (Cover only), **Artist names**, **The list's heading** (Shelf only) and **Rounded corners**.

**Reset** puts every setting back to how a new widget starts.

## The heart

With **Previous, play and next** picked, a heart sits before previous wherever the widget has room for one. Tap it to like the song playing, the same like as the heart on the player, and tap it again to take the like back. The heart is on to begin with, and **Like button, where there is room**, under Buttons, turns it off. On a row wide enough, a shuffle button also comes after next.

## With the app closed

The widget keeps working while InterTune is closed. Play picks up your queue where it stopped. Previous and next open the app instead, and so does play when there is no queue to pick up. Tapping the song that's playing opens the app. Since 0.13, tapping a song in the list plays it without opening the app, unless you're a guest in a [room](Listen-together): then the app opens and asks first whether to leave the room.

If you force stop InterTune, the widget goes empty until you open the app again. Android does that to the widget of any app that has been force stopped.

---

The widget is InterTune's own. Upstream [OuterTune](https://github.com/OuterTune/OuterTune) does not have one, so report problems with it at [InterTune's issues](https://github.com/ItzSkyeYT/InterTune/issues), and say which style and size it was.
