# ISLAND SURVIVAL — SURVIVAL LAND

A playable, offline browser survival game built for desktop and mobile. The original LibGDX Android starter ZIP is kept in this repository; the browser game is available at the repository root as `index.html`.

## Play

- Open `index.html` in a modern browser, or publish the repository with GitHub Pages.
- Desktop: move with **WASD** or **arrow keys**; press **E** to gather and **Q** to eat berries.
- Mobile: use the on-screen joystick and action buttons.
- Stand close to a tree, rock, or berry bush before pressing **Gather**.
- Drink near the island shoreline.
- Craft a gathering tool with 3 wood + 2 stone.
- Build a shelter with 8 wood + 5 stone.
- Survive five in-game days. Hunger and thirst gradually decrease; when either reaches zero, health begins to fall.

## GitHub Pages

The workflow in `.github/workflows/pages.yml` publishes the root folder when changes are pushed to `main`. In the repository's **Settings → Pages**, select **GitHub Actions** as the build and deployment source if it is not already selected. The published site URL will appear in the Pages settings.

## Project contents

- `index.html` — complete browser game (HTML, CSS, JavaScript and Canvas rendering).
- `SURVIVAL_LAND_LibGDX_GitHub.zip` — original Java + LibGDX Android starter project.

## Scope

This is the first playable single-player browser version. Online multiplayer, cloud saves, and the full 3D Android gameplay are not implemented yet.
