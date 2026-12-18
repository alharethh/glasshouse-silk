# Silk

[![Downloads](https://img.shields.io/github/downloads/alharethh/glasshouse-silk/total?label=downloads&color=2ea043)](https://github.com/alharethh/glasshouse-silk/releases)

A home screen for LG TVs, for [Glasshouse](https://github.com/rorygallagher2024/glasshouse).

**[▶ Try it live in your browser](https://alharethh.github.io/glasshouse-silk/)** — the real thing, with example apps. Arrow keys move, Enter opens, Esc goes back.

| | | |
|---|---|---|
| ![Silk on YouTube](docs/still-1.jpg) | ![Silk on Spotify](docs/still-2.jpg) | ![Silk opening Spotify](docs/still-3.jpg) |
| On YouTube | On Spotify | Opening Spotify |

Folds of dark silk, lit in the colours of the app you're on. Move to another app and a wave of its colour runs through the cloth; open one and its logo comes forward while the silk dims.

It shows the apps on your own TV, in the order you set in Glasshouse, and works out each logo and its colours by itself, so there is nothing to set up. Most app icons are a logo on a coloured square: Silk takes the square away and keeps the logo, in the app's own colour.

## Try it first

[Open it in your browser](https://alharethh.github.io/glasshouse-silk/), or open `index.html` from the repo. It shows well-known streaming apps as an example. Arrow keys move, Enter opens, Esc goes back. On a TV, it shows only the apps that TV has.

## Install

In Glasshouse's dashboard, **Home → Custom → Community launchers**, or upload the release's `silk.zip` under **Home → Custom → Upload a launcher** (this needs **Install app from a URL or file** switched on, on the Apps tab).

## Using it

| | |
|---|---|
| Left / Right | move between apps |
| OK | open |
| Down | inputs, and LG's own Home |
| Home | back to the first app |

Left alone for a minute, the apps fade away, which is kind to OLED screens. The clock moves a few pixels every two minutes for the same reason.

## What it uses

- **Glasshouse's `window.Glasshouse` calls**, for the apps, inputs and opening them.
- **The TV's own app launcher (`PalmServiceBridge`)**, only to open an app without LG's loading screen, so the logo stays on screen until the app is ready. Where the TV refuses, it opens the app through Glasshouse instead.
- **WebGL**, to draw the silk live. A TV without it gets the clock and the logos on black. Where the TV can't keep up, it draws the silk smaller rather than slower.

Nothing is downloaded and nothing is sent anywhere: it is one HTML file, with its font inside. ES5 throughout, for the older TVs' browsers.

Made on an LG C1 (webOS 6). From the same author: [Dots](https://github.com/alharethh/glasshouse-dots).

## Credits

- Font: [Outfit](https://github.com/Outfitio/Outfit-Fonts), SIL Open Font Licence 1.1.
- Example logos, shown only in a computer's browser: [Simple Icons](https://simpleicons.org) (CC0) and Wikimedia Commons (public domain). App names and logos are trademarks of their owners, who have no part in Silk.
