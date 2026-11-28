# Koncentrator

Koncentrator is an ambient sound player app for drowning out background noise, to maintain focus while reading or studying.

Click on a sound tile to play it, and choose it again to stop. Only one sound plays at a time and loops continuously.

Web browsers and operating systems that support media controls can show the current sound and provide play, pause, and stop actions.

Koncentrator is a progressive web app. It can be installed on devices using browsers that support progressive web apps, for offline use.

Live version here: [Koncentrator](https://dclnbrght.github.io/koncentrator/)

![koncentrator](docs/koncentrator-screenshot.webp)

## Configure audio tiles

Edit [`src/config.json`](src/config.json).

Each entry defines a sound tile:

| Property | Description |
| --- | --- |
| `key` | Unique identifier used to store listening totals |
| `title` | Tile label |
| `category` | Category heading used to group the tile |
| `audio` | Audio file path, relative to `src/` |
| `image` | Tile artwork path, relative to `src/` |
| `accent` | Tile accent color |
| `crossfadeSeconds` | Crossfade duration at each loop boundary, in seconds; use `0` for a seamless loop |

For example, `0.5` crossfades the last half-second of a sound into its next loop. Use `0`; it uses the native loop for a zero-crossfade boundary.

The actual fade is limited to one quarter of the clip duration when necessary.
