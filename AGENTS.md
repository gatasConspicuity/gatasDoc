# GATAS documentation site

This repository contains the Astro-based GATAS documentation site. User-facing
documentation lives in `src/content/docs/`. Site pages, layouts, components,
styles and navigation data live under `src/`; static assets live in `public/`.

- Check the current firmware or other owning component when documenting device
  behavior, configuration, interfaces or compatibility. Preserve the reader's
  context and distinguish verified behavior from assumptions.
- Keep links and navigation consistent when moving or renaming content. The
  deployment uses `/gatasDoc/` as its base path on GitHub Pages; use the site's
  existing link and asset conventions.
- Run `rtk npm run check` for Astro checks. For site or documentation changes,
  use `rtk npm run build` when practical; it also generates responsive images
  and checks built links. Inspect the affected pages in a browser when layout or
  rendering changes, and report checks that could not be performed.
- Treat `dist/` and generated responsive images as build outputs. Inspect the
  build scripts and existing changes before regenerating or removing assets.
- Preserve existing work. Check Git status and remote before changes. A request
  to commit does not authorize publishing or deployment.
