# The Pond Keeper

A living 3D scene. Mochi the otter keeps a small boathouse on a pond, and his day follows the real time and weather in Los Angeles.

Live at **https://irinagames.github.io/Pond-Keeper/**

- **Real sky.** The sun and moon rise and set with the real ones over Los Angeles, and the moon shows its actual phase. The window shows only a slice of sky, so their positions are folded into it: east at the left edge, west at the right.
- **A day that follows the sun.** Mochi wakes before the real sunrise and lights the lanterns at the real sunset. In between he fishes, has tea, gardens, rows, swims, draws, naps and sweeps. The routine changes from day to day, and on some days friends come over.
- **Real weather.** On the web, the page reads current conditions from NOAA's downtown Los Angeles station (KCQT). Rain brings out a straw hat; a thunderstorm sends Mochi indoors.
- **Glow and motion.** Paper lanterns and a lit window at night, reflections and mist on the water, petals drifting off a blossom tree, swaying grass, fireflies. The aurora on clear nights is a storybook touch, not real Los Angeles sky.
- **Peek at another hour.** A button on the card lets you slide through the day and see another day's routine.

Everything is in one file, `index.html`. There is no build step and nothing to install. The page loads three.js (r128) from public CDNs, so it needs a connection and a browser with WebGL.

## How it is served

GitHub Pages serves the `main` branch from `/ (root)`. A push to `main` goes live after about a minute.

## Notes

- The same page also runs as a Claude artifact, where it reads weather through the AccuWeather connector instead of NOAA.
- If the weather service does not answer, the page says so on the card and shows a clear sky. The clock, sun, moon and routine keep working.
- The earlier flat, illustrated version is in this repository's history (first commit).
