# LycheeLab

LycheeLab is a static website with progressive web application features.
The project was created as part of the IU Web Programming course using
semantic HTML, custom CSS, and vanilla JavaScript.

## Contents

- [Pages](#pages)
- [Project structure](#project-structure)
- [Dependencies](#dependencies)
- [Development](#development)
- [Features](#features)
- [Responsive design](#responsive-design)
- [HTML, CSS, and JavaScript](#html-css-and-javascript)
- [Accessibility](#accessibility)
- [Refactoring](#refactoring)
- [Git workflow](#git-workflow)
- [Testing](#testing)
- [Browser support](#browser-support)
- [Acknowledgements](#acknowledgements)

## Pages

The site consists of 10 linked pages in German. The site header links the
overview and both games, a game navigation in the header links the pages of the
current game, and the footer links the legal pages:

- `index.html`: overview with a card, preview image, and links for each game
- Minesweeper (`pages/minesweeper/`): game, instructions, settings, and
  statistics
- 2048 (`pages/2048/`): game, instructions, and statistics
- `pages/impressum.html` and `pages/datenschutz.html`: legal notice and privacy
  policy

## Project structure

```text
index.html               overview page
manifest.webmanifest     web app manifest
sw.js                    service worker for offline use
components/              header and footer, inserted into every page
pages/                   legal pages and one folder per game, each with a
                         subnavigation.html for the game navigation
css/style.css            shared styles, color scheme, header, footer, buttons
css/minesweeper.css      Minesweeper pages
css/2048.css             2048 pages
js/theme.js              color scheme, runs before the stylesheets
js/components.js         <lycheelab-include> custom element and navigation
js/pwa.js                service worker registration
js/minesweeper/          game, mine placement, difficulties, saved games,
                         settings, and statistics
js/2048/                 game and statistics
assets/icons/            SVG icons, used as CSS masks
assets/images/           logo, game previews, and app icons
assets/vendor/           vendored Panzoom build and license
tests/                   browser checks in headless Chrome
```

## Dependencies

- `@panzoom/panzoom` 4.6.2 (MIT), from
  [the official repository](https://github.com/timmywil/panzoom), is added for the Minesweeper board viewport.
  Its ESM build and MIT license are included in `assets/vendor`, so static hosting does not require `node_modules`.
  The vendored build includes a local pinch-zoom synchronization patch; reapply it when updating Panzoom.
  Install the pinned dependency with `npm ci` when updating the vendored build.
- `prettier` 3.9.10 (MIT) is a pinned development dependency for code
  formatting only; it is not part of the published site.

## Development

- Install the pinned tools with `npm ci`.
- Format HTML, CSS, and JavaScript with `npm run format`; check the formatting
  with `npm run format:check`. The settings are in `.prettierrc.json`
  (120 characters, single quotes, no trailing commas); indentation and line
  endings come from `.editorconfig`.
- `.gitattributes` checks out text files with LF line endings on every
  platform, so the format check also passes on Windows.
- `node_modules`, `assets/vendor`, `package-lock.json`, and Markdown files are
  not formatted.
- Browser checks in headless Chrome for responsive layout, keyboard focus,
  contrast, the game boards, the color scheme script and its sync between tabs,
  full storage, reduced motion, and offline use are in `tests/`, as well as a
  visual comparison with the last commit for refactorings; see
  [tests/README.md](tests/README.md) for requirements, usage, and known results.
- When a served file is added, renamed, or removed, update the list in `sw.js`
  and raise its `cacheName` version, so old copies are deleted;
  `node tests/offline-check.mjs` reports files missing from the list. The three
  `theme-color` values in the page heads repeat the light, dark, and OLED
  `--color-background` from `css/style.css` and must be changed together with
  it.

## Features

### Color scheme

- A "Farbschema" select in the site header offers System, Hell (light),
  Dunkel (dark), and OLED. Below 768 px it is part of the menu.
- System is the default and follows the operating system setting through
  `prefers-color-scheme`, also when it changes while the page is open.
- The choice is stored in `localStorage` under `lycheelab-theme`. If storage is
  unavailable, full, or holds an unknown value, System applies; a choice that
  cannot be saved only applies to the current page.
- `js/theme.js` is loaded without `defer` before the stylesheets on every page,
  so the stored choice is applied before the first paint and the page does not
  flash in the wrong scheme.
- A change in one tab is applied to other open tabs of the site without a
  reload, including their select. Removing the stored value, for example with
  `localStorage.clear()`, switches open tabs back to System.
- Every color is a CSS custom property in `css/style.css`, `css/minesweeper.css`,
  or `css/2048.css` defined with `light-dark()`; `color-scheme` on the root
  element selects the value, and `data-theme` overrides the system setting.
  Native controls, scrollbars, and dialogs follow the scheme as well.
- OLED uses the dark values with a black page background and black surfaces,
  which are separated by their borders instead of shadows. Revealed
  Minesweeper cells and empty 2048 fields are black as well, and the edge
  strips of the Minesweeper board are light instead of dark, so they stay
  visible on black. Text keeps the muted white of Dunkel instead of pure white.
  System never selects OLED, because the operating system only reports light
  or dark.
- Right after the update that added OLED, a browser that still has the previous
  `js/theme.js` in its cache shows the OLED option for one page load, but
  choosing it has no effect and logs an error until the next page load. The
  `cacheName` in `sw.js` was raised, so the old cache is replaced.
- Icons are SVG files used as CSS masks filled with the current text color, so
  they follow the scheme. The two-colored flag stacks two masks: the pole
  follows the text color and the cloth uses its own flag color.
- Buttons share a lab-flask design based on the site-mascot: green-rimmed glass
  pills with a gloss, an orange glow on hover,
  and a filled orange "potion" with bubbles and a thicker rim for the selected
  Minesweeper mode, so the selection is not shown by color alone. Transitions
  only run without `prefers-reduced-motion: reduce`.
- Both game boards have their own dark palette. In Minesweeper, raised cells
  stay mid gray and revealed cells turn dark with light numbers; in 2048, low
  tiles are dark with light text and high tiles are bright with dark text.

### Minesweeper

- Overview, game, settings, and statistics pages
- Four preset difficulty levels:
  - Beginner: 9 × 9 cells and 10 mines
  - Intermediate: 16 × 16 cells and 40 mines
  - Expert: 30 × 16 cells and 99 mines
  - Maximum: 100 × 100 cells and 2,000 mines
- Custom difficulties in the settings: 5 to 100 rows and columns and at most
  33 % mines, keeping the 3 × 3 start area free. Preset sizes are shown
  read-only; custom values are validated with a message per field
- Rule switches in the settings: extra lives, Check, and less-guess placement.
  All three are on by default. Each combination of size, mines, and rules is a
  separate difficulty with its own saved game and statistics. Disabled extra
  lives end the game on the first mine, and disabled Check removes the Check
  mode, its charges, and the `P` shortcut.
- Less-guess placement avoids two small guess situations: two adjacent cells
  sharing one mine, and a 2 × 2 block with two mines, where the surrounding
  numbers cannot tell the possible layouts apart. A cell that would complete
  such a situation is skipped and only receives a mine when no other free cell
  is left. Larger guess situations are intentionally not handled, so the
  placement does not guarantee a game without guessing. The placement logic in
  `js/minesweeper/mine-placement.js` has no DOM access and was checked with
  Node scripts
- Random mine placement and display of adjacent mine counts
- Automatic revealing of connected empty areas
- Four input modes: Reveal, Flag, Mark with a question mark, and limited Check
- Mode switching through buttons or the `A`, `F`, `M`, and `P` keyboard shortcuts
  (`P` only with Check enabled); the selected mode is stored locally. If no
  Check charges are left, the game starts in Reveal mode instead
- With extra lives enabled, the game starts with three extra lives; revealing a
  mine consumes one, and another mine hit at zero lives ends the game
- Safe reveals grant a reward for each difficulty-specific threshold:
  `ceil(1.5 * (fields / mines)^4)`, capped at 9,999 fields
  (Beginner: 6,458; Intermediate: 2,517; Expert: 829; Maximum: 938 fields).
  The settings page shows the threshold for the selected difficulty while
  extra lives or Check are enabled. The reward depends on the enabled rules:
  - Both: an extra life up to three; at full lives, three Check charges instead
  - Extra lives only: an extra life up to three; at full lives, the reward is lost
  - Check only: three Check charges
  - Neither: no rewards and no reward progress
- Check mode starts with three charges and uses one to flag a mine or reveal a
  safe cell; on the first move it reveals without using a charge. Marked
  question cells can be checked, while flags must be removed first
- After a win, Score, extra lives, Check charges, and reward progress carry into
  the next round. Restarting resets the active difficulty's series; a loss ends
  it. Each difficulty has its own saved board and series, so changing difficulty
  preserves the previous save and resumes it when selected again
- Saved boards store one character per cell, so a 100 × 100 save takes about
  10,000 characters instead of about 900,000; invalid saved cells start a new
  game. If `localStorage` is full, the game keeps running and reports that it
  could not be saved
- Right-click in Check mode toggles a question mark
- Mouse Left and Right clicks, Space key, and arrow key controls
- The first move of a game always reveals a cell, regardless of the selected
  mode or mouse button
- The game header shows remaining mines, series Score, and extra lives; the
  mode controls show remaining Check charges
- The board supports mouse-wheel zoom, mouse dragging, touch dragging, and
  pinch zoom; separate controls provide zoom in, zoom out, and centering. The
  centering control and loading a saved game move the view to the unrevealed,
  unmarked cell next to a revealed cell that is closest to the last used cell;
  without such a cell, the view is reset
- The game is always in immersive mode below 768 px, where the website header
  and footer are hidden. Only the site menu button stays visible in the top
  right corner; opening the menu also shows the footer with Impressum and
  Datenschutz above the game, so the board keeps its size. From 768 px a
  labeled "Vollbild" button hides header and footer and becomes "Vollbild
  beenden" while they are hidden. This is a CSS layout mode, not the browser
  Fullscreen API
- Pan/zoom operates on the board viewport; keyboard cell navigation remains
  independent of the visual zoom level
- A frame in a contrasting color marks the real board edge on a dotted
  surface, and inner shadows on the viewport edges show where the board
  continues beyond the visible area
- Visible focus state for board cells
- Status messages for starting a game, revealing cells, winning, and losing;
  the win message includes the playing time
- A win opens a modal `<dialog>` with the playing time, the Score, and the
  options "Nächste Runde" and "Spielfeld anschauen" (also Escape); focus then
  returns to the header button. A short pop-in animation only plays without
  `prefers-reduced-motion: reduce`, and reloading a won game does not reopen
  the dialog
- Playing time runs from the first move until the round ends, pauses while
  the page is hidden, and is saved with the game so a reload continues it
- After a game ends, correct flags are highlighted and wrong flags are crossed
  out; a win flags every remaining mine automatically, so all flags show as
  correct and the remaining mine count is 0
- Winning streak and game statistics stored using `localStorage`
- Statistics are grouped by difficulty, including custom sizes and rule
  combinations; cards list presets by size first, then custom difficulties,
  and unknown keys are skipped. They contain games won, success rate,
  cleared mines, wrong flags, best, average, and slowest winning time, current
  streak, longest winning streak, and the highest Score achieved within a
  series. A win counts every
  mine as cleared; a lost or aborted round counts its correct flags as cleared
  mines and its wrong flags separately, both only when the round ends. Times
  cover won games
- No account, application backend, or tracking required
- Serve the static files over HTTP; loading the header and footer and the local
  Panzoom ESM import are not supported by a plain `file://` launch

### 2048

- Classic 4 × 4 board with randomly placed 2 and 4 tiles
- Arrow-key controls for moving tiles in all four directions
- Swipe controls for touch devices
- Matching tiles merge into a tile with double the value
- Score, best score, and game status are displayed during play
- One-step undo function for the latest valid move
- The game can be continued after reaching the 2048 tile
- A game ends when no valid move remains
- Statistics include started games, valid and invalid moves, undos, wins,
  losses, highest tile, and total score
- Best score and statistics are stored locally using `localStorage`

### Installation and offline use

- A web app manifest (`manifest.webmanifest`) lets browsers that support it
  install LycheeLab as an app that opens without the browser interface
  (`display: standalone`), starting at the overview page
- App icons in 192 and 512 px, a "maskable" 512 px icon whose logo stays
  inside the area that Android may cut to a circle, and a 180 px Apple touch
  icon with a solid background, because iOS fills transparency with black. They
  were scaled down from the 1254 px original with `System.Drawing` and
  compressed with pngquant 2.17.0, which was run once with `npx` and is not a
  project dependency; together they shrank from 562 KB to 142 KB without a
  visible difference
- The color of the browser bar (`theme-color`) follows the color scheme: two
  values for the light and the dark system setting and a black one that only
  applies when OLED is chosen; `js/theme.js` switches to the value of the
  choice in the "Farbschema" select
- A service worker (`sw.js`, registered by `js/pwa.js`) stores all files of the
  site in the browser's cache during the first visit, so LycheeLab and both
  games work offline afterwards:
  - Pages and the header, footer, and game navigation are loaded from the
    network first, so they are always current online; without a connection,
    the cached copy is used
  - Stylesheets, scripts, and images come from the cache at once and are
    updated in the background. After a new version is published, they are
    therefore one page load behind
  - Without service worker support, the site works as before, only not offline

## Responsive design

The pages are designed for widths from 360 to 1920 px. The styles are written
mobile first: the base rules apply to small screens, and media queries add the
wider layout.

- Main breakpoint at 768 px (`@media (min-width: 768px)` in `css/style.css`):
  - Below: the site navigation, the game navigation, and the "Farbschema"
    select are in a menu that opens below the header with a menu button
  - From 768 px: the menu button is hidden, and the navigation, game
    navigation, and select are shown side by side in the header, separated by
    vertical lines
  - `js/components.js` follows the same breakpoint with
    `matchMedia('(max-width: 767px)')` and closes an open menu when the width
    crosses it
- Additional breakpoints on the Minesweeper game page (`css/minesweeper.css`):
  - Below 768 px: immersive mode (see Minesweeper); the mode buttons only show
    their icons, their labels stay available to screen readers as visually
    hidden text, and the mode, zoom, and restart buttons are 48 × 48 px
  - Up to 480 px: the zoom and mode buttons shrink to 44 × 44 px so they fit
    in one row, and the status message is limited to two lines (`2lh`) and
    scrolls instead of pushing the board down
  - Up to 40rem height: smaller vertical spacing for phones in landscape
- Layouts that adapt without breakpoints:
  - The game cards on the overview and the statistics cards use CSS Grid with
    `repeat(auto-fit, minmax(…, 1fr))`, so they show one column on phones and
    several columns side by side on wider screens
  - The game header, game controls, and footer use Flexbox with `flex-wrap`,
    so their items wrap into new lines when space runs out
  - The content is limited to `72rem` and centered on wide screens
  - `clamp()` and `min()` scale the padding of the game panel and the images
    with the viewport
- Mobile details:
  - `100svh` instead of `100vh`, so the page height does not jump when the
    mobile browser bar appears or disappears
  - `env(safe-area-inset-*)` keeps the Minesweeper game page and the menu
    button in immersive mode clear of notches and rounded display corners
  - The glow on hover only applies with `@media (hover: hover)`, so it does not
    stick after a tap on touch screens
  - The Minesweeper board can be panned and zoomed with Panzoom, so boards up
    to 100 × 100 cells stay usable on small screens

## HTML, CSS, and JavaScript

No CSS framework, preprocessor, or JavaScript framework is used. Panzoom is the
only library (see Dependencies).

### HTML

- Every page has `lang="de"`, a viewport meta tag, a descriptive `<title>`, a
  favicon, and the web app manifest
- Landmarks: `<header>`, `<main>`, and `<footer>` on every page; `<nav>`
  elements with their own `aria-label` for the main navigation, the links on
  each game card, and the legal links in the footer, and a game navigation with
  `role="navigation"` inside the main navigation
- `<section>` elements labeled by their heading with `aria-labelledby`; the
  game panels have their own `<header>` and `<footer>` for status and controls
- `<dialog>` opened with `showModal()` and a `<form method="dialog">` for the
  restart confirmation and the win message
- Minesweeper settings form with `<fieldset>`, `<legend>`, `<label>`, number
  inputs, and checkboxes; `novalidate` replaces the browser bubbles with an
  error message below each invalid field
- Description lists (`<dl>`) for the game header values, the statistics, and
  the keyboard controls; `<kbd>` for keys in the instructions; `<output>` for
  the zoom level
- The custom element `<lycheelab-include>` inserts the shared header and footer
  (see Refactoring)

### CSS

- 82 custom properties: shared colors, spacing, and the content width in
  `:root`, and component variables such as `--cell-size` and the cell colors of
  the Minesweeper board or `--button-glow` for the buttons
- `light-dark()` with `color-scheme` and `[data-theme]` selectors for the
  light, dark, and OLED schemes (see Color scheme)
- Native CSS nesting with `&` to group the rules of a component
- CSS Grid for the card layouts, the game boards, and the game header below
  768 px; Flexbox for the header, navigation, footer, and controls; `gap`
  instead of margins between items; `aspect-ratio` keeps the 2048 board square
- Selectors: `:where()` keeps the shared button style easy to override,
  `:is()` and `:not()` with selector lists, `:has()` for the footer in
  immersive mode, `:focus-visible` for the keyboard focus, and attribute
  selectors that style ARIA states such as `[aria-expanded='true']`,
  `[aria-pressed='true']`, and `[aria-current='page']`, so the look always
  matches the announced state
- Icons as SVG `mask-image` filled with `currentColor`; buttons drawn with
  layered linear and radial gradients
- Transitions, the individual `scale` property, and a `@keyframes` animation
  for the win dialog, all limited to `prefers-reduced-motion: no-preference`
  except the menu icon (see Open findings)
- Modern units and functions: `clamp()`, `min()`, `calc()`, `svh`, `dvh`, `lh`,
  and `env()`; `font-variant-numeric: tabular-nums` keeps changing numbers from
  shifting; `::backdrop` darkens the page behind dialogs; `accent-color` colors
  the checkboxes

### JavaScript

- Vanilla JavaScript in classic scripts loaded with `defer`; only Panzoom is
  loaded as an ES module with a dynamic `import()` when the Minesweeper board
  is created
- Browser APIs: `localStorage` for settings, saved games, and statistics; the
  `storage` event and a `CustomEvent` to sync the color scheme;
  `matchMedia()` for the breakpoint, the system color scheme, and reduced
  motion; `fetch()` and Custom Elements for the header and footer; Pointer
  Events for mouse and touch input; `visibilitychange` to pause the
  playing time; Service Worker and Cache API for offline use
- The game logic is split into files with one task each, for example mine
  placement without DOM access in `js/minesweeper/mine-placement.js`
- Comments explain decisions that are not obvious from the code, for example
  why unreadable statistics are not overwritten or why focus stays on the menu
  button

## Accessibility

The site aims at WCAG 2.2 level AA and follows the patterns of the WAI-ARIA
Authoring Practices. Results and known gaps are listed under Testing.

- Structure:
  - `lang="de"` on every page, one `<h1>` per page, landmarks, and labeled
    sections (see HTML)
  - A skip link "Zum Hauptinhalt springen" is the first Tab stop on every page
    and moves the focus to `<main>`
  - Images have an `alt` text; decorative icons are hidden with
    `aria-hidden="true"`
- Navigation:
  - The menu button below 768 px follows the disclosure pattern:
    `aria-expanded`, `aria-controls`, and a label that changes between "Menü
    öffnen" and "Menü schließen"; Escape closes the menu
  - The link of the current page is marked with `aria-current="page"` and shown
    in bold
- Keyboard:
  - All functions can be used without a mouse, including both games, the zoom
    controls, and the dialogs; the keys are listed on the instruction pages
  - The Minesweeper board uses a roving `tabindex`: only one cell is in the Tab
    order, and the arrow keys move between the cells, so a 100 × 100 board does
    not need 10,000 Tab presses
  - Game shortcuts are ignored while a form field or a dialog has the focus
  - `:focus-visible` shows an outline of 0.2rem in a contrasting color
- Screen reader information:
  - Game status, settings messages, and the zoom level are live regions
    (`role="status"` or `<output>` with `aria-live="polite"`)
  - Minesweeper cells are buttons whose `aria-label` contains the coordinate
    and the state, for example "Unaufgedecktes Feld …"; 2048 tiles have a label
    with their value
  - The mode buttons are toggle buttons with `aria-pressed`; the Check button
    announces its remaining charges; icon-only buttons have an `aria-label`
    and a `title`; "3/3" extra lives are read as "3 von 3"
  - Form fields in the settings have a `<label>`, help texts linked with
    `aria-describedby`, and `aria-invalid` with an error message below the
    field; after an invalid submission, the focus moves to the first invalid
    field
  - Dialogs use the native modal `<dialog>` element, which keeps the focus
    inside and closes with Escape
- Visual design:
  - Text, control borders, and icons meet the contrast ratios of WCAG 1.4.3
    and 1.4.11 in all three color schemes (see the contrast audit under
    Testing)
  - Information is not shown by color alone: the selected mode has a thicker
    rim and bubbles, wrong flags are crossed out, and numbers stay readable
    without color
  - Touch targets: below 768 px, the Minesweeper game buttons are 44 to 48 px
    in size; the "Farbschema" select, the settings fields, and the dialog
    buttons are at least 44 px high. Board cells are at least 2rem and can be
    enlarged with the zoom
  - Animations and transitions respect `prefers-reduced-motion`, with one
    exception (see Open findings)
  - Browser zoom up to 300 % was tested (see Responsive layout under Testing)

## Refactoring

Larger refactorings were made in separate commits (`refactor`, `perf`, or
`style` for formatting and CSS nesting) that do not change the behavior, so
each step can be reviewed and reverted on its own:

- Minesweeper data model: the cells moved from a flat array to a 2D array
  addressed by row and column; difficulties became a configuration of size,
  mines, and rule switches with one key per combination
  (`js/minesweeper/difficulty.js`), which enabled custom sizes and rule
  combinations; statistics and saved games share storage helpers in
  `js/minesweeper/run-state.js`
- Saved boards: one character per cell instead of an object per cell, so a
  100 × 100 save needs about 10,000 instead of about 900,000 characters
- Shared JavaScript: marking the current page with `aria-current` and the rule
  for when global shortcuts are ignored (form fields, open dialogs) each moved
  into one function in `js/components.js` used by both games; the page scripts
  are loaded the same way with `defer` in every document head, except
  `js/theme.js`, which runs before the stylesheets on purpose
- CSS organization: Minesweeper layout rules moved from `css/style.css` to
  `css/minesweeper.css`, duplicate board rules were merged, the site header
  rules were restructured, and related selectors were grouped with native CSS
  nesting
- Colors: all hard-coded colors became CSS custom properties, which later
  allowed the dark scheme with `light-dark()` without duplicating rules
- Icons: images and background images became CSS masks filled with the current
  text color, so they follow the color scheme; the flag uses two mask layers
- Code formatting: Prettier was introduced and the existing code formatted
  once in a separate commit, so later commits contain no formatting noise
- Browser checks: the shared setup of the test scripts (local server, headless
  Chrome, output) moved into `tests/browser-check.mjs`, which removed about 290
  repeated lines
- Header and footer: every page loaded them through a `<component path="…">`
  placeholder, which is not a valid HTML element. They now use the custom
  element `<lycheelab-include src="…">` defined in `js/components.js`. It
  fetches the file and replaces itself with the content, without a shadow
  root, so the header and footer stay direct children of `<body>` and the page
  stylesheets and layout rules still apply. `window.lycheelabComponentsLoaded`
  waits until every placeholder has loaded or failed. A failed request, for
  example a 404, now leaves the empty placeholder and logs an error instead of
  inserting the error page; a missing subnavigation stays hidden without
  hiding the header. The visual regression check found no visible change

Before a refactoring is committed,
[the visual regression check](tests/visual-regression-check.mjs) compares it
with the last commit (see Testing).

## Git workflow

- The project started with the GitHub Classroom repository in September 2026
  and has over 300 commits, made regularly over all three phases
- Commit messages follow
  [Conventional Commits](https://www.conventionalcommits.org/):
  `type(scope): description` in the imperative, for example
  `fix(minesweeper): use data attributes for cell coordinates`
  - Types: `feat`, `fix`, `style`, `refactor`, `docs`, `test`, `perf`,
    `build`, `chore`, and `revert`
  - Scopes name the affected part, most often `minesweeper`, `2048`, `readme`,
    `navigation`, `accessibility`, and `theme`
  - A commit contains one change, so it can be reviewed, found with
    `git bisect`, and reverted on its own; where the subject is not enough, a
    body explains the reason
  - Only the first commits, made before this convention was adopted, do not
    follow it
- Branches:
  - Features, fixes, and refactorings were developed on their own branches,
    for example `implementation-of-panzoom`, `theme-dark`, `web-component`, or
    `progressive-web-application`; the branches remain on GitHub
  - `dev` collects finished branches; `main` only receives tested states from
    `dev`
- Annotated tags mark the submitted states of the phases: `v1.0.0` the first
  submission, `v2.0.0` the second, and `v3.0.0` the final submission
- Formatting is checked with `npm run format:check`, and refactorings are
  compared with the visual regression check before they are committed

## Testing

All tests were run manually in November 2026 on the version published on
[GitHub Pages](https://iu-webprogrammierung.github.io/2026-09-website-megacoolblood/index.html),
unless stated otherwise.
Performance was judged subjectively and not measured.

### Tools

- `npm run format:check` (Prettier) passes without findings
- All internal links were checked by hand
- Viewport widths were read from the browser developer tools
- [Nu Html Checker](https://validator.w3.org/nu/) on all 10 pages and the
  header and footer components:
  - Before the header and footer refactoring (see Refactoring), every page had
    two errors because the placeholder `<component path="…">` is not a valid
    HTML element
  - Header and footer: missing doctype, `<title>`, and `lang`. These are
    expected, because the components are fragments that are inserted into a
    complete page and are not documents of their own
  - Info only: a trailing slash on void elements such as `<meta … />`. It comes
    from Prettier's HTML output and has no effect, because all attribute values
    are quoted
- After the refactoring, the checker (version 26.11.14) ran locally with Java
  on the source files and on all 10 finished pages, saved from headless Chrome
  157 after the header, footer, and subnavigation were inserted:
  - Source files: no errors
  - Finished pages: 8 without errors, including all header, footer, and
    subnavigation content. Errors only in the boards created by JavaScript:
    the Minesweeper game page reported the attributes `row` and `column` on all
    81 cell buttons, and the 2048 game page its 16 `role="gridcell"` tiles
    without a `role="row"` parent (see Open findings)
- Lighthouse accessibility audit in the Chrome DevTools on all 10 pages, each
  in the light and the dark color scheme:
  - Score 100: start page, Impressum, Datenschutz, and the instructions,
    settings, and statistics pages of both games
  - Score 95: Minesweeper game, because the board with `role="grid"` contains
    no elements with `role="row"`
  - Score 91: 2048 game, for the same reason and because its
    `role="gridcell"` tiles are not inside a `role="row"` element
  - Both findings are listed under Open findings. Automated audits only find
    part of the possible problems and do not replace manual checks
- [Contrast audit](tests/contrast-audit.mjs) in headless Chrome 157 on a
  local server: every visible text, control border, and icon against the
  background it is seen on, in 15 page states with the light and the dark
  system color scheme and with OLED stored as the choice, including all
  Minesweeper cell states, both dialogs, the settings error, the open menu at
  360 px, and 2048 tiles 2 to 4096 at 1280 and 360 px. All 586 color pairs per
  scheme meet WCAG 1.4.3 (4.5:1, 3:1 for
  large text) and 1.4.11 (3:1). Not counted: the red flag cloth on Minesweeper
  cells (1.10:1 to 1.56:1), because the flag is recognizable by its pole
- [Browser matrix](tests/browser-matrix-check.mjs) in headless Chrome 157 on a
  local server, without findings:
  - All 10 pages at 360, 768, 1280, and 1920 px with the system scheme light
    and dark and with Hell, Dunkel, and OLED stored against the system setting:
    the expected scheme and select value, no horizontal scrolling, no console
    errors or failed requests
  - Keyboard at 1280 px: all 128 Tab stops on the 10 pages show an outline of
    at least 2 px with at least 3:1 against their background, in light, dark,
    and OLED
  - Minesweeper with 9 × 9, 16 × 30, and 100 × 100 cells at 360, 767, 768,
    1280, and 1920 px: no horizontal scrolling before and after opening the
    site menu (below 768 px, which also shows the footer) or toggling
    "Vollbild"; below 768 px, Tab reaches the menu button before the status
    and the restart button
- [Color scheme script check](tests/theme-script-check.mjs) in headless
  Chrome 157 on a local server, without findings: a stored Dunkel is set before
  the first stylesheet on all 10 pages; every stored value (none, System, Hell,
  Dunkel, OLED, invalid) gives the expected scheme and browser bar color with a
  light and a dark system setting; with simulated blocked or full storage, the
  system scheme applies,
  a new choice only affects the current page, and the Minesweeper game page
  loads without errors
- [Color scheme sync check](tests/theme-sync-check.mjs) with two tabs in
  headless Chrome 157 on a local server, without findings: a change in either
  tab, including OLED, reaches the other without a reload, with one change
  event per tab and none for the same value again; invalid, removed, and
  cleared values fall back to System; other keys and `sessionStorage` events
  are ignored; a focused select keeps its focus, and immersive mode does not
  block the change
- [Game board check](tests/game-board-check.mjs) in headless Chrome 157 on a
  local server, without findings: in light and dark, hidden and revealed
  Minesweeper cells differ by at least 3:1, all 7 cell states have different
  backgrounds, the board frame stands out from the surface by at least 3:1, and
  focused cells show an outline of at least 2 px; edge shadows appear only when
  the board does not fit; a color scheme switch on a 100 × 100 board takes less
  than 1 s; the arrow keys move the 2048 tiles
- [Visual regression check](tests/visual-regression-check.mjs): compares the
  computed colors and pixels of 14 views at 360 and 1920 px, light, dark, and
  OLED, with a committed version. It is meant for refactorings; a deliberate
  color and spacing change was detected in 50 of 54 views, and the other 4 do
  not show the changed elements. Scrollbars are hidden for the comparison, so a
  page about as high as the window cannot differ by a scrollbar alone
- Web app manifest in headless Chrome 157, with the same queries as the
  Application panel of the DevTools: no manifest errors and no installation
  blockers on four folder levels; all icons load in their declared sizes
- [Offline check](tests/offline-check.mjs) in headless Chrome 157, without
  findings: the service worker controls the page after the first visit; its
  list contains every served file and nothing else; online, a changed page
  comes from the network and a changed stylesheet is used once from the cache
  and replaced for the next load; after the local server is stopped, the site
  root, all 10 pages, Minesweeper with Panzoom, and 2048 load completely

### Browsers and devices

- Windows 11 with Firefox 159.0.1 and Chrome 156.0.8078.74, on a 1440p and a
  1920 px wide monitor
- Android 15: Fairphone 5 with Chrome 156.0.8078.79
- iOS 27.2: iPhone 15 Pro (Safari), iPhone 15 (Firefox), and iPhone SE
  2nd generation (Safari)
- iPadOS 27.2: iPad mini (Safari) and iPad Air 5th generation (Safari)
- Touch, drag, and pinch were tested on the real phones and tablets, not only in
  device emulation
- All pages were opened on the mobile devices; most of the mobile testing was
  spent on Minesweeper

### Responsive layout

- All pages were checked at 360, 768, 1280, and 1920 px by resizing the browser
  window, without findings; the browser matrix (see Tools) repeats this for
  horizontal scrolling and the color scheme
- The 768 px breakpoint was checked exactly at the switch between 767 and 768 px
- Portrait and landscape: the desktop works in both window shapes; on iPads
  landscape is usable and works better in immersive mode; on smartphones
  Minesweeper is only usable in landscape in immersive mode, and even then
  limited, because the game header and footer take up much of the low height
- Browser zoom in Firefox on the 1440p monitor: usable up to 300 %
- System text size on the iPhone 15 Pro: from step 4 onward, the Minesweeper
  board is no longer visible; other pages were not checked with this setting

### Keyboard

- Tab order and visible focus were checked on all pages; all interactive
  elements can be reached. The browser matrix (see Tools) also measures the
  focus outline at every Tab stop
- Menu below 768 px: opens with the menu button and closes with Escape. After
  opening, focus stays on the menu button, so the next Tab reaches the
  "Farbschema" select and then the links. Before, focus jumped to the first
  link and the select could only be reached with Shift+Tab; the fix was
  checked by hand and with key presses in headless Chrome 157
- The "Farbschema" select can be operated with the arrow keys
- Minesweeper settings: the form can be filled in by keyboard; after an invalid
  submission, focus moves to the invalid field, and both the focus change and
  the error message are understandable
- Minesweeper: arrow keys and Space on the board, the `A`, `F`, `M`, and `P`
  shortcuts, the zoom and immersive mode buttons, and the win dialog including
  Escape and the focus returning to the header button
- 2048: arrow keys
- Minesweeper below 768 px: the site menu button in the top right corner
  replaced a separate "Menü anzeigen" button, which received focus only after
  the status message and the restart button although it sat above them. Tab
  now reaches the menu button first; checked with key presses in headless
  Chrome 157, not yet by hand

### Color scheme

- System, Hell, and Dunkel
- Changing the system setting while the page is open
- Applying a change to other open tabs; the color scheme sync check (see Tools)
  repeats this automatically
- No flash in the wrong scheme when a page loads; the color scheme script
  check (see Tools) confirms that the stored scheme is set before the first
  stylesheet
- An invalid stored value (`lycheelab-theme` set to `quatsch`) falls back to
  System
- Blocked site data in Chrome: a selected scheme only applies to the current
  page; the next page shows System again

### Color vision

- Simulated with "Emulate vision deficiencies" in the Chrome DevTools:
  protanopia, deuteranopia, tritanopia, and achromatopsia, each in the light
  and the dark color scheme
- Minesweeper after a lost game with correct and wrong flags: numbers 1–8,
  flags, wrong flags, the triggered mine, hidden and revealed cells, and the
  selected mode can be told apart. Without any color, wrong flags are still
  recognizable by their cross
- 2048: all tiles can be told apart; without any color, by their numbers
- All numbers stay readable in every simulation

### Reduced motion

- `prefers-reduced-motion` was emulated in headless Chrome 157 on a local
  server, and the computed styles of the Minesweeper game page were read with
  [a script](tests/reduced-motion-check.mjs), because the effects are too
  short to compare reliably by eye:
  - `reduce`: no button transitions and no pop-in animation of the win dialog
  - `no-preference`: button transitions of 120 ms (glow) and 90 ms (press) and
    the 400 ms pop-in animation of the win dialog
  - The 160 ms transition of the menu icon runs in both cases (see Open
    findings)
- In the Chrome DevTools, no difference was visible by eye

### Minesweeper

- Games played to a win or a loss: Beginner, Intermediate, Expert, Maximum,
  and a custom 100 × 100 board with 2,500 mines
- Extra lives, Check, and less-guess placement, each switched on and off
- Rewards at the threshold, carrying Score and extra lives into the next round,
  and resuming the saved game per difficulty after switching
- After a reload, the playing time continues and the win dialog does not reopen;
  the timer pauses while the page is hidden
- Left and right click, mouse-wheel zoom, dragging the board, and the centering
  control
- Invalid custom values in the settings show a message at the matching field
- Statistics after won, lost, and aborted rounds, including the card order
- Full `localStorage`, filled up to the last few free characters: a
  difficulty without a saved game keeps running, reports "Spielstand konnte
  nicht gespeichert werden.", and starts a new game after a reload. An existing
  save is still updated, because overwriting it only adds a few characters.
  Both cases were checked with [a script](tests/storage-full-check.mjs) in
  headless Chrome 157 on a local server; the existing-save case also by hand in
  Chrome on GitHub Pages
- Blocked site data in Chrome (`chrome://settings/content/siteData`): the game
  keeps running and reports "Spielstand konnte nicht gespeichert werden."
- Invalid values (`quatsch`) in the saved game, difficulty, mode, and
  statistics keys: each page loads with default values or a new game and
  without errors in the console. With an invalid statistics value, however,
  no further results are saved (see Open findings)
- 100 × 100 boards on all listed devices: loading, revealing, and panning felt
  smooth; at the minimum zoom of 13 % the board reacts more slowly but stays
  usable

### 2048

- Swipe controls on touch devices, undo, continuing after 2048, the end of a
  game, statistics, and keeping the best score after a reload
- Blocked site data in Chrome: moves and the statistics page work without
  errors in the console
- Invalid values (`quatsch`) in the best score and statistics keys: the game
  and statistics pages load with default values and without errors in the
  console

### Open findings

- iOS and iPadOS in Safari and Firefox: a long press on the board occasionally
  selects text or a cell. It could not be reproduced reliably. Since all iOS
  browsers use WebKit, the cause is assumed to be WebKit-specific; this has not
  been verified
- iOS in several browsers: about three times in roughly 30 hours of play, the
  board got into a state in which a one-finger drag zoomed like a pinch. It
  could not be reproduced on purpose
- Fairphone 5: showing and hiding the edge shadows while panning towards the
  board edge is slightly laggy
- GitHub Pages: switching between pages can take very long; on a local HTTP
  server the pages loaded quickly
- Minesweeper statistics: if `lycheelab-statistics` holds text that is not
  valid JSON, wins, losses, and the winning streak are no longer saved, without
  a message to the player, until the key is removed. `readStatistics()` in
  `js/minesweeper/run-state.js` deliberately returns `null` in this case so
  that the stored value is not overwritten. 2048 replaces unreadable
  statistics with default values and keeps saving
- ARIA grid structure: the Minesweeper board (`role="grid"`) contains the cell
  buttons directly, and the 2048 board contains its `role="gridcell"` tiles
  directly. A grid requires `role="row"` elements between the grid and its
  cells, so screen readers may announce rows and columns incorrectly
- Reduced motion: the 160 ms transition of the menu icon (three lines turning
  into a cross) in `css/style.css` is not limited to
  `prefers-reduced-motion: no-preference` and also runs with `reduce`

### Not tested

- CSS validator and axe
- Screen readers
- Contrast of colors on gradients, background images, or semi-transparent
  elements, which the contrast audit does not measure
- Installing the app on Windows, Android, iOS, and iPadOS, and offline use on
  a real device
- Whether a web app added to the iOS or iPadOS Home Screen shares its saved
  games, statistics, and color scheme with Safari. WebKit's articles on
  storage policy (August 2023) and Home Screen web apps (February 2023) do not
  state it, so saved data may differ between Safari and the installed app
- Whether the service worker makes page changes on GitHub Pages faster
- OLED by hand and on a real OLED display, including smearing while panning
  the Minesweeper board; the game board check (see Tools) runs only in light
  and dark
- The transition after the update that added OLED, with an old `js/theme.js`
  in the cache

## Browser support

The site relies on CSS `light-dark()` and native CSS nesting. According to
[MDN browser compatibility data](https://github.com/mdn/browser-compat-data),
`light-dark()` requires Chrome and Edge 123, Firefox 120, or Safari 17.5;
unprefixed `mask-image` requires Chrome 120, Firefox 53, or Safari 15.4.
Older browsers do not get valid colors. Custom elements, used to load the
header and footer, and service workers are supported by all of these browser
versions. Whether and how a browser offers to install the site as an app
differs between browsers and was not tested. Showing the footer with the open menu
on the Minesweeper game page below 768 px uses `:has()`, which requires Chrome
and Edge 105, Firefox 121, or Safari 15.4; in Firefox 120 the footer stays
hidden there.

## Acknowledgements

I thank my wife for her support throughout this project, both for keeping me
motivated and for using the site intensively. Among other things, she solved the
100×100 board with 2,000 mines within three days, in about 30 hours of play and
many attempts, before extra lives and Check existed.
