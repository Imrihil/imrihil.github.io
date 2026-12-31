# Projects by Mateusz Ledzianowski

[Wersja polska](README_PL.md)

A single-file home page (`index.html`, plain HTML + CSS + JS, no build step)
presenting my projects as a full-screen panel of tiles:

- [Game of Thrones Leagues](https://tmleague.github.io/) — no AI
- [Kingdom Legacy](https://imrihil.github.io/KingdomLegacy/) — no AI
- [The Witcher: Old World Fight](https://imrihil.github.io/TWOW/) — AI
- [Keyword Fighting](https://imrihil.github.io/KeywordFighting/) — no AI
- [Clash of Cultures](https://imrihil.github.io/ClashOfCultures/) — AI

The badge next to each tile's title says whether the project was created
with AI assistance (**AI**), or is mostly hand-written with any AI fragments clearly marked in the code (**no AI**). Each tile also has a permanent one-line subtitle saying what the project does. Tiles have a minimum
size of 340×310 px (`--tile-min-w` / `--tile-min-h` in the stylesheet):
when the window is too narrow for two columns they stack in one column, and
when it is too short the panel scrolls instead of squeezing the tiles.

A collapsible footer explains what the page is, what the AI / no AI badges
mean, and discloses that this page itself was prepared by AI. It starts
expanded on the first visit, so visitors read the badge explanation first;
the collapsed/expanded state is then remembered in the browser
(`localStorage`), so returning visitors see it as they left it.

Hovering a tile (or tapping it on a touch screen) sticks its title to the top
of the tile and reveals a scrollable description, with "Open project" and
repository buttons pinned below it. Only the "Open project" button opens the project (in a new tab); clicking a tile never does. When the tiles do not fit the screen they scroll sideways at full panel height, while descriptions scroll vertically inside them. The
interface language is switched with the PL/EN buttons in the top bar; the
choice is remembered in the browser, and on first launch the language is
taken from the browser language.

## Publishing

This repository is a GitHub *user site* (`imrihil.github.io`), so GitHub
Pages serves `index.html` from the root of the default branch at
<https://imrihil.github.io/>. Just commit the files and, if needed, enable
Pages under *Settings → Pages → Deploy from a branch* (default branch,
`/ (root)`).

## Editing

- **Projects** live in the `PROJECTS` list at the top of the script in
  `index.html`. Append an entry to add a tile: theme class, SVG motif,
  `ai: true/false`, project URL (`null` while there is no published version — the tile then shows only the repository button), repository URL, title and description per
  language.
- **Languages** live in the `I18N` object. Add a pack with the same keys
  plus translations in `PROJECTS` — the PL/EN switcher builds itself from
  the packs.
- **Tile backgrounds** are the `.theme-*` classes in the stylesheet, with
  hand-drawn SVG motifs defined at the top of `<body>`.
