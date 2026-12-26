# Queens' Truce

One queen in every row, column and colored region, and no two may touch. Every board has exactly one answer.

**Live site:** https://vadym-rogynskyi.github.io/queens-truce/

![Screenshot of Queens' Truce](cover.jpg)

## What it does

- Boards generated and proven unique in your browser
- Five sizes from 5 to 9
- Automatic crosses, mistakes shown on request
- Hints that explain the reasoning
- Timer and best times

## How it is built

Plain HTML, CSS and JavaScript with no framework, no build step and no tracking. Fonts are open source and hosted in this repository. To run it locally, serve the folder (for example `python3 -m http.server`) and open `index.html`.

| File | Purpose |
| --- | --- |
| `index.html` | Page structure and text |
| `style.css` | Layout, type and color |
| `app.js` | All the behaviour specific to this site |
| `kit.js` | Small helper functions |

Built by Vadym Rogynskyi with Claude.
