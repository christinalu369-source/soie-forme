# Forme by Soie — parked

The Forme by Soie side page was taken off the site in December 2026, to be
brought back later. Everything needed to restore it is in this folder.
Shopify's GitHub sync ignores `archive/`, so none of this is live.

## What's here

| File | Originally at | What it is |
|---|---|---|
| `section-forme-story.liquid` | `sections/` | The Forme story section (renders the shared `silk-story` snippet with its own blocks) |
| `page.forme.liquid` | `templates/` | Page template that uses the story layout and the section above |
| `settings_data-forme.json` | `config/settings_data.json` | The Forme page's saved content (`section-forme-story`), plus the homepage side-tab settings and the cover's side-hint toggle as they were |

## What stayed in the theme (inactive)

The generic "sister site" mechanism is still in the homepage story. It only
appears when the homepage section has a **Side tab link**, and that link is
currently blank:

- side tab, `snippets/silk-story.liquid` (`silk-story__sidetab`)
- sideways cue on the cover (`silk-story__side-hint`, block setting `show_side_hint`)
- swipe-to-open, `assets/section-silk-story.js` (`data-sidetab-swipe`)

## To bring it back

1. Move `section-forme-story.liquid` back to `sections/` and `page.forme.liquid` back to `templates/`.
2. In `config/settings_data.json`, add the `section-forme-story` object from
   `settings_data-forme.json` back under `current.sections`. Alternatively, re-enter the
   content in the theme editor.
3. On the homepage section, set **Side tab link** to `/pages/forme`. On the cover
   block, tick **Show the sideways cue to the sister site**. The other side-tab
   values to restore are in `homepage_sidetab_settings`.
4. In Shopify admin, make sure the "Forme" page exists, is visible, and uses the `forme` template.

The full pre-removal state is also at the git branch `archive/forme-by-soie`.
