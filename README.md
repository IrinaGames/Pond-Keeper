# The Pond Keeper

A living illustrated scene. Mochi the otter keeps a small boathouse on a pond, and his day follows the real time and weather in Los Angeles.

- **Real sky.** The sun and moon sit where they are over Los Angeles, and the moon shows its actual phase.
- **A day that follows the sun.** Mochi wakes before the real sunrise and lights the lanterns at the real sunset. In between he fishes, has tea, gardens, rows, swims, draws, naps and sweeps. The routine changes from day to day, and on some days friends come over.
- **Real weather.** On the web, the page reads current conditions from NOAA's downtown Los Angeles station (KCQT). Rain brings out a paper umbrella and a straw hat; a thunderstorm sends Mochi indoors.
- **Peek at another hour.** A button on the card lets you slide through the day and see another day's routine.

Everything is in one file, `index.html`. There is no build step and nothing to install.

## Putting it online with GitHub Pages

1. **Settings → General → Danger Zone → Change repository visibility → Public.** GitHub Pages needs a public repository on a free account.
2. **Settings → Pages → Build and deployment.** Set Source to "Deploy from a branch", Branch to `main`, folder to `/ (root)`, then Save.
3. After about a minute the site is live at `https://irinagames.github.io/Pond-Keeper/`.

## Notes

- The same page also runs as a Claude artifact, where it reads weather through the AccuWeather connector instead of NOAA.
- If the weather service does not answer, the page says so on the card and shows a clear sky. The clock, sun, moon and routine keep working.
