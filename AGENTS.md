# Beltworks (web game) — handoff for Codex / ChatGPT

Read README.md for what the game is (features, keys, multiplayer). This file is how to work on it. The previous developer (Claude) is no longer on this project.

## Stack and commands

- TypeScript, Vite, three.js. No game engine; every model is built in code (`src/r3/models.ts`).
- Commands:
  - `npm install` (first time)
  - `npm run dev` (localhost:5173)
  - `npm run check` (type-check)
  - `npm run build` (type-check, then a single-file `dist/index.html`)
- Multiplayer relay:
  - The Cloudflare Worker lives in `server/worker.ts`; deploy it with `npm run deploy:relay`.
  - The Node version runs with `npm run build:server` then `npm run server`.

## Map of the code (src/)

| Area | Files |
|---|---|
| Data: items, recipes, buildings, milestones, tiers | `data.ts` |
| World state, entities, creation | `world.ts`, `terrain.ts`, `features.ts`, `explore.ts` |
| Simulation: machines, belts, pipes, power | `sim.ts` |
| Vehicles | `trains.ts`, `railplan.ts`, `railcurves.ts`, `railsig.ts`, `railconvert.ts`, `trucks.ts`, `ships.ts`, `drones.ts`, `rockets.ts` |
| Player commands (every world change goes through here, for multiplayer) | `cmd.ts` |
| Input, placement, tools, key bindings | `input.ts`, `settings.ts` |
| UI: HUD, inspector, modals, title screen | `ui.ts`, `ui2.ts`, `ui3.ts`, `title.ts`, `icons.ts`, `planner.ts`, `flowchart.ts` |
| 3D rendering | `r3/world3d.ts`, `r3/models.ts`, `r3/terrain3d.ts`, `r3/mat.ts`, `r3/core.ts` |
| Saves and migration (old saves must keep loading) | `save.ts`, `filesaves.ts` |
| Online | `net.ts`, `online.ts`, `teams.ts` |
| Progress, achievements, audio | `progress.ts`, `achievements.ts`, `audio.ts` |
| Debug handle | `main.ts`: `window.BW` exposes `G, W, CMD, DATA, SIM, UI, INP, SAVE, view` |

`tools/*.js` are browser-console test scripts. For example, `pt.js` has `put`, `findArea` and `sim(seconds)`.

## Publish workflow (run after every change Dane wants live)

1. `npm run build`.
2. Copy `dist/index.html` to three places: `Play Beltworks.html` (repo root), `C:\Users\danes\OneDrive\Desktop\Play Beltworks.html`, and `docs/index.html`.
3. Copy `public/` (the manifest, `sw.js`, icons and "How to install and play Beltworks.txt") into `docs/`.
4. Rebuild `docs/Beltworks.zip` and `C:\Users\danes\OneDrive\Desktop\Beltworks.zip`. Each contains `Beltworks/Play Beltworks.html`, `Beltworks/Play Beltworks (Classic).html` and `Beltworks/How to install and play Beltworks.txt`.
5. `git commit`, then `git push` to github.com/danejscott/beltworks. GitHub Pages serves the site from `docs/`: https://danejscott.github.io/beltworks/

`docs/classic.html` and `Play Beltworks (Classic).html` are a frozen older build that players can switch to. Don't rebuild them.

## Rules from Dane

- **Old saves must never break.** Any change to saved state needs a migration in `save.ts`.
- **Test every button before publishing.** Click-test the title screen, top bar, build bar, windows and building panels yourself; Dane shouldn't have to report broken ones.
- **Mute game audio in test windows.** It plays through his speakers.
- **Close test servers and tabs when done.**
- **Free tiers only.** The relay runs on Cloudflare's free tier. Never move anything to paid capacity; Oracle Cloud stays Always Free, no exceptions.
- **UI style:** calm and uncluttered, industrial dark theme with amber accent. Keep the HUD a few small translucent floating panels; avoid making it crowded.

## Testing tips

- In the dev build, open the console and use `BW`. For example, `BW.G.S.inv` is the inventory.
- `BW.UI.uiTick(0.3)` forces a UI refresh; panels redraw every 0.2 s.
- The game loop pauses while the browser tab is hidden. Step it with `tools/pt.js` `sim()`.
- Mute audio with `(await import('/src/audio.ts')).setSound(false)`.

## Related

The Roblox port is in `C:\Users\danes\Documents\BeltworksRBX`, which has its own AGENTS.md. It borrows recipes, items and milestones from `src/data.ts` here.
