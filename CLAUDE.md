# Recipes site

Static recipe site on GitHub Pages (https://brombirium.github.io/recipes/). Every recipe page has a one-click "add to Bring! shopping list" button. Pages are **generated** from YAML; never hand-edit `index.html` or `<id>/index.html`.

## Adding a recipe

The user gives a URL or pastes a recipe in chat. Then:

1. Write `recipes/<id>.yaml`. The `id` is a lowercase slug (`spinach-ricotta-gnudi`) and must equal the filename. See `recipes/spinach-ricotta-gnudi.yaml` as the reference.
2. Run `python3 build.py`. It validates every recipe (the build fails loudly on bad data) and regenerates `<id>/index.html`, the root `index.html`, and removes stale generated folders. Needs PyYAML.
3. Look at the result and stop for the user to review.
4. Commit when asked or when the work is done. **Never `git push`**: tell the user there are commits to push.

## Rules

- **Language.** Page text (title, steps, tips, visible ingredients) stays in the recipe's source language: set `lang` (`en` or `de`). **Bring! ingredients are always German**: for non-German recipes every ingredient needs `name_de` (and `unit_de` if the unit isn't in `UNIT_DE` in build.py). The JSON-LD uses only `amount unit name(_de)`, with no notes, so Bring! matches its catalog; prep notes go in `note`, which shows on the page only.
- **Every ingredient is sent to Bring!**, including salt, pepper and oil. There is no pantry flag, on purpose.
- **Copyright.** Never copy method text verbatim. Rewrite it concisely in our own words in one consistent style: short steps with a bold lead word (`title`). For recipes from a URL set `source:` (shown as "Adapted from …"). No photos or intro text from the source. Recipes typed in by the user have no `source`.
- **Images.** No AI-generated images (the gnudi one is a grandfathered exception, see `image_credit`). The user supplies photos: `images/<id>.jpg` (or `.jpeg`, `.png`, `.webp`), ideally 16:9. The build picks them up by filename, with no YAML edit needed. Without one, the page shows a styled placeholder.
- **Tags** come from the controlled vocabulary `TAGS` in build.py; unknown tags fail the build. `quick` is derived (total ≤ 30 min), so don't set it. Add a new allowed tag in build.py first.
- **Required fields:** `id, lang, title, servings, prep_min, cook_min, ingredients, steps`. Optional: `rest_min` (chilling/resting time; counts towards total), `subtitle, description, difficulty (easy|medium|hard), tags, tips, notes, source, image_credit`. Ingredients may be grouped: `{group: "Sauce", items: [...]}`.
- Units are metric. Use unicode fractions (¼ ½) in `amount`; the JSON-LD converts them to `1/4`.

## Layout

- `recipes/*.yaml`: source of truth
- `images/`: photos
- `style.css`: shared styling
- `build.py`: generator and validator
- `<id>/index.html` and `index.html`: generated output, committed (Pages serves the branch directly)
- Index page language is `INDEX_LANG` in build.py.
