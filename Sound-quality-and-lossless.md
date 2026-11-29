<!-- wiki title: Sound quality and lossless -->
# Sound quality and lossless

InterTune plays what YouTube Music sends, and YouTube Music has no lossless, hi-res or Dolby Atmos audio. That is the ceiling, not a setting you are missing.

What a song from YouTube can be:

- Without Premium: Opus at about 160 kbps for most songs. Opus is more efficient than the AAC most apps use, so it sounds close to AAC at 256 kbps.
- With Premium: YouTube Music's own app can play 256 kbps. InterTune does not use that yet: it cannot be tested without a Premium account.

To always get the best version YouTube has, set **Settings > Player and audio > Audio quality** to **High** or **Highest available**. **Auto** already does that on Wi-Fi and saves data on mobile data. What each choice does is on [Playback and audio quality](Playback-and-audio-quality).

To see what the song playing actually gets, open the player's three dots button > **Signal path**: the first row shows its format and bitrate.

For lossless, play your own files: FLAC and WAV on your phone play exactly as they are. ALAC needs the full build's FFmpeg decoders, and that build isn't published (see [Local media](Local-Media)).

Saving your downloads as FLAC or WAV doesn't make them lossless: [File format](Downloading-Songs#file-format) says what each choice does.

The equalizer, spatial audio and the other effects change how a song sounds. They cannot add detail the stream does not have.
