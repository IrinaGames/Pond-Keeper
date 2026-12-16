# The Pond Keeper

A living 3D scene. Mochi the otter keeps a small boathouse on a pond, and his day follows the real time, weather and seasons in Los Angeles.

Live at **https://irinagames.github.io/Pond-Keeper/**

- **Real sky.** The sun and moon rise and set with the real ones over Los Angeles, and the moon shows its actual phase. The window shows only a slice of sky, so their positions are folded into it: east at the left edge, west at the right.
- **A day that follows the sun.** Mochi wakes before the real sunrise and lights the lanterns at the real sunset. In between he fishes, has tea, gardens, rows, swims, draws, naps and sweeps. The routine changes from day to day, and on some days friends come over.
- **Real seasons.** The season comes from where the sun stands in the year, so it turns on the real equinoxes and solstices. The blossom tree is pink in spring, green in summer, amber in autumn and thinly white in winter; the other leafy trees turn in autumn; flowers, lotus and fireflies come and go. The hills follow Los Angeles: green after the winter rain, gold by summer. For about ten days either side of a turn the garden changes a leaf and a tree at a time.
- **Sky events.** Meteor showers arrive on their real nights (Quadrantids, Lyrids, Eta Aquariids, Perseids, Orionids, Leonids, Geminids, Ursids), a full moon carries its almanac name, a supermoon is named and drawn a little larger, and the card marks the day of each equinox and solstice.
- **Real weather.** On the web, the page reads current conditions from NOAA's downtown Los Angeles station (KCQT), and from Open-Meteo if NOAA has nothing usable. The card names the source. Rain brings out a straw hat; a thunderstorm sends Mochi indoors.
- **Wind advisories.** On the web, the page also asks the National Weather Service whether a Wind Advisory or High Wind Warning is in force for downtown Los Angeles. When one is, or when the measured wind is strong enough, the trees bend, the lanterns swing, leaves fly, the pond chops up, and Mochi stays off the water and holds on to his hat.
- **Holidays, lightly.** A string of lights and a few quiet fireworks at midnight for the New Year; a cake, balloons, pennants and party hats on Mochi's birthday (6 January); pennants and fireworks at nine on the Fourth of July; carved pumpkins that glow in the week up to Halloween, with bats on the night; a pie and plain pumpkins at Thanksgiving; a menorah in the window for the eight nights of Chanukah, with the right number of candles each night, lit from nightfall; a wreath and lights from 18 December through Christmas. Friends always come for the birthday tea and Thanksgiving supper. Chanukah's dates are worked out from the Hebrew calendar, so they are right every year.
- **Say hello.** Click or tap Mochi and he stops what he is doing, looks over and waves. A visiting friend waves back too.
- **Glow and motion.** Paper lanterns and a lit window at night, reflections and mist on the water, petals or leaves drifting off the blossom tree, swaying grass and trees, fireflies. The aurora on clear nights is a storybook touch, not real Los Angeles sky.
- **Sound, if you switch it on.** Water lapping and splashes, frogs and night insects after dark, a soft flute by day; rain on the roof and the pond when it rains, thunder when the weather service reports a thunderstorm, and wind in a gale. The frogs, insects and splashes are short recordings in `sfx/`, made with [elevenlabs.io](https://elevenlabs.io); everything else is synthesised in the browser. It starts off, and the speaker button turns it on.
- **Peek ahead.** The slider in the corner moves through the day. Once it is moved, a row of buttons appears: "Another day" shows a different day's routine, "Another season" shows the same hour in each season, "Try weather" steps through rain, a thunderstorm, a wind advisory and a meteor shower, "Try a holiday" steps through the holidays, and "Back to now" lets go of all of it. The card folds down to one line so the whole scene is in view.

The page is one file, `index.html`, plus eight short sound clips in `sfx/` that load only when sound is switched on. There is no build step and nothing to install. The page loads three.js (r128) from public CDNs, so it needs a connection and a browser with WebGL.

## How it is served

GitHub Pages serves the `main` branch from `/ (root)`. A push to `main` goes live after about a minute.

## Notes

- The same page also runs as a Claude artifact, where it reads weather through the AccuWeather connector instead of NOAA. A page inside Claude cannot ask the National Weather Service for alerts, so there the wind animation follows the measured wind only.
- If neither weather service answers, the card says what each one did (could not be reached, answered with an error, had no current reading) and the sky is shown clear. The clock, sun, moon, seasons and routine keep working.
- Thunder is only heard in a reported thunderstorm, not in ordinary rain.
- Meteor shower dates come from the sun's position at each shower's usual peak, so they land on the right night each year, but a shower's strength varies from year to year and the page does not know about that. Eclipses and planets are not shown.
- The clips in `sfx/` were generated with ElevenLabs sound effects on its free plan, which asks for the elevenlabs.io credit and does not cover commercial use. They are stored exactly as generated, with ElevenLabs' signed content credentials inside each file.
- If a clip fails to load, that sound is simply left out; the rest of the sound carries on.
- The earlier flat, illustrated version is in this repository's history (first commit).
