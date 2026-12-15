# The Pond Keeper

A living 3D scene. Mochi the otter keeps a small boathouse on a pond, and his day follows the real time and weather in Los Angeles.

Live at **https://irinagames.github.io/Pond-Keeper/**

- **Real sky.** The sun and moon rise and set with the real ones over Los Angeles, and the moon shows its actual phase. The window shows only a slice of sky, so their positions are folded into it: east at the left edge, west at the right.
- **A day that follows the sun.** Mochi wakes before the real sunrise and lights the lanterns at the real sunset. In between he fishes, has tea, gardens, rows, swims, draws, naps and sweeps. The routine changes from day to day, and on some days friends come over.
- **Real weather.** On the web, the page reads current conditions from NOAA's downtown Los Angeles station (KCQT), and from Open-Meteo if NOAA has nothing usable. The card names the source. Rain brings out a straw hat; a thunderstorm sends Mochi indoors.
- **Glow and motion.** Paper lanterns and a lit window at night, reflections and mist on the water, petals drifting off a blossom tree, swaying grass, fireflies. The aurora on clear nights is a storybook touch, not real Los Angeles sky.
- **Sound, if you switch it on.** Water lapping and splashes, frogs and night insects after dark, a soft flute by day, rain and thunder when the weather calls for it. The frogs, insects and splashes are short recordings in `sfx/`, made with [elevenlabs.io](https://elevenlabs.io); the lapping, flute, rain, wind and thunder are synthesised in the browser. It starts off, and the speaker button turns it on.
- **Peek at another hour.** The slider in the corner moves through the day; "Another day" shows a different day's routine and "Back to now" lets go. The card folds down to one line so the whole scene is in view.

The page is one file, `index.html`, plus eight short sound clips in `sfx/` that load only when sound is switched on. There is no build step and nothing to install. The page loads three.js (r128) from public CDNs, so it needs a connection and a browser with WebGL.

## How it is served

GitHub Pages serves the `main` branch from `/ (root)`. A push to `main` goes live after about a minute.

## Notes

- The same page also runs as a Claude artifact, where it reads weather through the AccuWeather connector instead of NOAA.
- If neither weather service answers, the card says what each one did (could not be reached, answered with an error, had no current reading) and the sky is shown clear. The clock, sun, moon and routine keep working.
- The clips in `sfx/` were generated with ElevenLabs sound effects on its free plan, which asks for the elevenlabs.io credit and does not cover commercial use. They are stored exactly as generated, with ElevenLabs' signed content credentials inside each file.
- If a clip fails to load, that sound is simply left out; the rest of the sound carries on.
- The earlier flat, illustrated version is in this repository's history (first commit).
