# SIERPE — The Art of the Serpent
Static site (HTML / CSS / vanilla JS). No build step, no dependencies.

## Run in VS Code
1. File → Open Folder → select `sierpe`.
2. Install the **Live Server** extension (Ritwick Dey).
3. Right-click `index.html` → **Open with Live Server**.
(Use a local server, not a double-click: some browsers block image masks on `file://`.)

## Structure
- `index.html` — markup
- `css/style.css` — design system, layouts, responsive rules
- `js/main.js` — image config, data (`P` products, `F` studies, `M` materials), sections, `SerpentCursor` module (bottom)
- `assets/furniture` — crops of the moodboard (`f_*`)
- `assets/orthographic` — crops of the drawing sheet (`t_*`)
- `assets/serpents`, `eyes`, `scales`, `symbols` — transparent sticker crops (`s_*`)

## Replace images
Overwrite a file in `assets/` keeping its name (or change the path in the `IMG` object at the top of `js/main.js`).
To add real photography for Bench / TV Unit / Decor Sculpture: add `assets/furniture/f_bench.jpg`, add `f_bench` to `IMG`, and put `'f_bench'` in that product's row in the `P` array.

## Notes
- Dimensions are the values printed on the source sheet; "?" marks unclear labels.
- Cursor is disabled on touch devices and respects reduced-motion.

## Test checklist
- Intro plays, Skip works, Enter scrolls to Collection
- Filters hide/show cards; card opens modal; OBJECT/DRAWING/MATERIAL tabs; Esc closes
- Technical Archive: list, view buttons, zoom, Technical/Collection toggle, draggable divider
- Materials, Serpent Code, Graphic Archive (enlarge, rotate, Release)
- Resize to mobile: menu button, 2-column grid, no horizontal scroll
