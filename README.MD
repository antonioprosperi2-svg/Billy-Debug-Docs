# Billy-Debug-Docs
![family](https://beeenginejs.com/wp-content/uploads/2026/12/bee-ecosystem-og.png)

This repository stores the custom HTML documentation and story pages for **Billy Debug**, published on [beeenginejs.com](https://beeenginejs.com) as WordPress content of the custom post type `billydebug`.

Each page is a self-contained HTML snippet meant to be pasted into a GeneratePress **Custom HTML** block. The snippets include their own scoped CSS and a small vanilla script. They do not include `<!DOCTYPE>`, `<html>`, `<head>`, or `<body>` tags.

Billy Debug is a 2D platform game born from a typo: the author meant to write BeeLadybug and typed `billydebug`. Billy is the symbolic child of BeeEngine JS and BeeLadybug. The game itself lives in a separate repository.

- Game repository: [https://github.com/antonioprosperi2-svg/Billy-Debug](https://github.com/antonioprosperi2-svg/Billy-Debug)
- Playable build: [https://antonioprosperi2-svg.github.io/Billy-Debug/](https://antonioprosperi2-svg.github.io/Billy-Debug/)

## Folder structure

```text
Billy-Debug-Docs/
├── README.MD
├── billy-debug-home.html    Opening documentation and story page
└── src/
    ├── index.html           Ready: Italian guide to the game index.html entry point
    ├── style.html           Ready: Italian guide to the game style.css layout and mobile UI
    ├── mainjs.html          Ready: Italian guide to the game main.js boot, loading, and scenes
    ├── title.html           Ready: Italian guide to the game title.js title screen, Play, and mute
    ├── level.html           Level play, camera, HUD, collisions
    ├── billy.html           Billy character, spritesheet, animations, hitbox
    ├── circuit-platform.html Platforms, solid tiles, and circuit mechanics
    └── livell1json.html     Tiled JSON map and BeeTilemapLoader
```

`billy-debug-home.html` is the welcome page: a fixed top navigation bar, origin story, interactive RPG-style intro, and a grouped map of the current game files. The map follows Billy Debug 0.1.46: page and style, boot, scenes, character and world, then data and loading.

`src/index.html` is ready: it documents the game `index.html` entry point on version 0.1.46, including favicon, import map plugins, title-screen controls, and the `src/main.js` bootstrap. `src/style.html` is ready: it documents `src/style.css`. `src/mainjs.html` is ready: it documents `src/main.js` on version 0.1.46, including BeeEngine boot, shared asset loading, phone viewport variables, and the title, map, and level-clear scenes. `src/title.html` is ready: it documents `src/title.js` on version 0.1.46, including the title screen drawing, Play routing, mute, title music, and hidden phone controls.

Ready guides include a file chip row and previous/next buttons so readers can move between published pages without returning to the home map. Empty `href=""` attributes are placeholders for the WordPress URLs, to be filled after each page is published. Each new guide records the game version it describes. A page is updated when that source file changes, not on every version bump.

The other files in `src/` are reserved for the remaining guides and will be written one by one. New modules that do not yet have a reserved HTML file are listed on the home map as coming soon. A new guide file is added only when that page is written.

## How to publish

1. Open the matching `billydebug` post on beeenginejs.com.
2. Paste the full contents of the HTML file into one Custom HTML block.
3. The snippet hides the GeneratePress site header and entry title on `single-billydebug` pages, then pins its own fixed top bar to the viewport. The theme footer can stay.
4. After publishing, paste the live URL into the empty `href=""` links on the home page and on the neighbouring guides.
