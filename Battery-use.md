<!-- wiki title: Battery use -->
# Battery use

Battery use decides how much InterTune does while you listen. The less it does, the longer the battery lasts. There are three choices, **Full**, **Balanced** and **Saver**, and everyone starts on **Balanced**, including people who updated from an older version.

## Where it is

It has its own row in the Settings list, just under Storage and downloads: Settings > Battery use. Tap the row at the top of that page to pick one of the three.

## Full

On screen: "Everything as you set it." InterTune works the way it did before Battery use existed.

## Balanced

On screen: "Your library syncs every two hours instead of every half hour, and the playing bars move more calmly." In more detail:

- The automatic sync with your YouTube Music account waits two hours after the last one, instead of half an hour. **Trigger manual sync**, in Settings > Account and sync, still syncs straight away.
- The little moving bars that mark the song playing in a list move in steps, thirty a second, instead of at the full speed of the screen. On a paused song they stop once they are down.
- The rows InterTune builds on Home itself (Quick picks when its source is Best recommendations, and Discover something new) are built again less often: never within three hours, and after that once ten songs have started or a day has gone by. Pull down on Home to build them again whenever you like.

## Saver

On screen: "Sound effects off except the equalizer, a black theme, fewer frames a second and, on Auto, Low quality on mobile data. Syncs and downloads wait for Wi-Fi." Saver does everything Balanced does, and also:

- **Sound effects are off.** That means **Spatial audio**, **Fade between tracks** and **Quieter as you walk away**. The volume slider in the player's three dots menu stops at 100%. The **Equalizer** is not one of them: it stays on as you set it.
- **Songs go to the phone's low-power audio path.** It is called offload, and Saver uses it whenever nothing needs InterTune's own sound processing, so not while the equalizer is on. It also waits while USB headphones or another digital cable are plugged in, where that path can go silent once the screen is off. [Audio offload](Audio-offload) says what that is, and what it can break on some phones.
- **Songs stream at Low quality on mobile data when Audio quality is on Auto.** **High** and **Highest available** stay as you chose them.
- **Downloads wait for Wi-Fi.** Saver acts as if **Download on Wi-Fi only** were on. The library sync waits for Wi-Fi too, and for six hours after the last one.
- **The app turns dark, in pure black.** That happens even if you picked the light theme, because on an OLED screen black uses the least power.
- **The screen draws fewer frames a second.** On Android 14 and older, it is held to its slowest speed that is still 30 frames a second or more: 60 on most phones, and 30 on screens that can go that low. On Android 15 and newer, that's only while nothing moves. Scrolling runs at the screen's full speed since 0.13.
- **Liquid glass is drawn still.** Its panels keep their places, as frosted panes that no longer blur what scrolls behind them.
- **Living blur is drawn as Blur.** On Android 11 and older, which have no Blur, it is drawn as **Gradient**.
- **Word-by-word lyrics light whole lines.** Only when you pick Saver yourself, not when it comes on with the phone's battery saver.
- **The playing bars stand still.**
- **Home's own rows wait for you.** They are only built again when you pull down on Home.
- **A song cache, if you never chose one.** If **Maximum song cache size** is off because no size was ever picked, Saver keeps 512 MB of the songs you play, so playing one again does not stream it again. This starts the next time the app opens.

## Nothing you set is changed

Battery use never rewrites a setting. It only changes what the app does while it is on, so leaving Saver gives back every effect, quality and style exactly as you set them.

While Saver holds a setting, the row says so. **Dark theme**, **Pure black**, **Spatial audio**, **Fade between tracks** and **Quieter as you walk away** are greyed out, with this line under them: Set by "Battery use" while it is on "Saver". So is **Download on Wi-Fi only**, if you had it off. **Audio quality** (on Auto), **Player background style**, **Liquid glass** and **Maximum song cache size** get a line of their own whenever Saver changes what they do.

## Follow the phone's battery saver

**Settings > Battery use > Follow the phone's battery saver**. On by default.

While Android's own battery saver is on, InterTune runs on Saver, whatever you picked, and a line on the Battery use page says so. The first two times that happens, a short note says what pauses, with a button to Battery use. When the phone's battery saver goes off, your own pick comes back. Turn this switch off to keep your pick even while the phone saves battery.

So if the app suddenly turned dark, or spatial audio stopped working, check whether the phone's battery saver is on.

---

Battery use is InterTune's own. Upstream [OuterTune](https://github.com/OuterTune/OuterTune) does not have it, so report problems with it at [InterTune's issues](https://github.com/ItzSkyeYT/InterTune/issues).
