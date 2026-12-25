<div align="center">

# Cozy Castle

**Build a storybook kingdom in an autumn meadow, then walk in through the front gate.**

[![Play now](https://img.shields.io/badge/Play_now-A93C22?style=for-the-badge)](https://landonring.github.io/cozy-castle/play/)
[![Website](https://img.shields.io/badge/Website-59381F?style=for-the-badge)](https://landonring.github.io/cozy-castle/)

[![Website status](https://img.shields.io/website?url=https%3A%2F%2Flandonring.github.io%2Fcozy-castle%2F&label=site&up_color=6f7d2c)](https://landonring.github.io/cozy-castle/)
![Three.js r160](https://img.shields.io/badge/three.js-r160-3A2213?logo=threedotjs)
![No build step](https://img.shields.io/badge/build_step-none-F0B65C)
[![Last commit](https://img.shields.io/github/last-commit/landonring/cozy-castle?color=59381F)](https://github.com/landonring/cozy-castle/commits/main)
[![Stars](https://img.shields.io/github/stars/landonring/cozy-castle?color=F0B65C)](https://github.com/landonring/cozy-castle/stargazers)

<a href="https://landonring.github.io/cozy-castle/play/"><img src="images/castle-day.jpg" alt="A stone castle with red roofs on an autumn hill" width="100%"></a>

</div>

Cozy Castle is a relaxed castle builder that runs in your browser, drawn like an ink and watercolour picture book. There is no account to make and nothing to download.

## What you can do

- **Build** walls, towers, houses, gates and drawbridges, or start from ten castles and ten ready-made kingdoms
- **Drag out whole areas** of village, crop farm or cattle farm
- **Shape the land**, add rivers, and keep going, because the map never ends
- **Walk around in first person**, or play as anyone you meet
- **Go inside** castles, houses, barns, the forge, the windmill and the chapel
- **Talk to people**, who each have a name, a job and their own reasons to be happy
- **Save as many kingdoms as you like.** They stay in your own browser

## Photos

| | |
| --- | --- |
| ![A huge walled kingdom around a castle](images/kingdom.jpg) | ![The same kind of town at night with lit windows](images/kingdom-night.jpg) |
| ![The great hall with a red carpet and a throne](images/throne-room.jpg) | ![A scholar in the castle library](images/library.jpg) |
| ![Cows and calves grazing by a red barn](images/cattle-farm.jpg) | ![Guards standing outside a castle door](images/castle-door.jpg) |

## Controls

Building works by clicking and dragging. To explore on foot, press **Look**, then **Walk around**.

| Key | Action |
| --- | --- |
| <kbd>W</kbd> <kbd>A</kbd> <kbd>S</kbd> <kbd>D</kbd> | Walk |
| <kbd>Shift</kbd> | Run |
| Drag | Look around |
| <kbd>E</kbd> | Talk, or go through a door |
| <kbd>V</kbd> | Switch between first person and from behind |
| <kbd>Esc</kbd> | Stop walking |

Phones and tablets get an on-screen pad for walking.

## How it's made

The whole game is one file, [`play/index.html`](play/index.html), written in plain JavaScript with [Three.js](https://threejs.org). The castles, people, animals and textures are all made by the code, so there are no model files to load.

| Path | What it is |
| --- | --- |
| `play/index.html` | The game |
| `index.html` | The website |
| `images/` | Photos for the website and this page |

To run your own copy, download the project and open `play/index.html` in a browser. You need an internet connection, because Three.js and the fonts load from the web.
