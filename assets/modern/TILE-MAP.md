# TILE-MAP — PASS assets → NAMES.H bases

Источник ID: `source/NAMES.H` (ветка `master` репозитория). Полный файл GPL — **не** копируем сюда; см. `names-excerpt.md`.

Эти файлы — staging-референсы и vanilla tile crops. Подмена runtime потребует ART/GRP pipeline или hires overlay.

| PASS file | Role | NAMES.H base(s) | Notes |
|-----------|------|-----------------|-------|
| `weapons/duke-pistol-v5.png` (+ `duke-pistol-v5-sidebyside.png`) | Pistol remaster viewmodel | `FIRSTGUN` **2524+**, reload `FIRSTGUNRELOAD` 2528; world pickup `FIRSTGUNSPRITE` 21 | **PASS FIRSTGUN 2524+** — AD §2d remaster; side-by-side included |
| `weapons/duke-pistol-v2.png` | Pistol viewmodel | `FIRSTGUN` **2524+**, reload `FIRSTGUNRELOAD` 2528; world pickup `FIRSTGUNSPRITE` 21 | **SUPERSEDED** — remaster replaced by v5; retained for history |
| `weapons/duke-shotgun-v4.png` (+ `duke-shotgun-v4-sidebyside.png`) | Shotgun remaster viewmodel | `SHOTGUN` **2613**; shells `SHOTGUNSHELL` **2535**; world `SHOTGUNSPRITE` 28, ammo `SHOTGUNAMMO` 49 | **PASS** — AD §2d remaster; v2 superseded |
| `weapons/duke-shotgun-v2.png` | Shotgun viewmodel | `SHOTGUN` **2613**; shells `SHOTGUNSHELL` **2535**; world `SHOTGUNSPRITE` 28, ammo `SHOTGUNAMMO` 49 | **SUPERSEDED** — remaster replaced by v4; retained for history |
| `weapons/duke-chaingun-v62.png` (+ `duke-chaingun-v62-sidebyside.png`, `duke-chaingun-v62-crop-knuckle.png`) | Chaingun remaster viewmodel | `CHAINGUN` **2536** (vanilla tile ref TILES009_232) | **PASS CHAINGUN 2536** — AD §2d remaster; v1 superseded |
| `weapons/duke-chaingun-v1.png` | Chaingun viewmodel | `CHAINGUN` **2536** | **SUPERSEDED** — remaster replaced by v6.2; retained for history |
| `weapons/duke-rpg-v2.png` (+ `duke-rpg-v2-sidebyside.png`) | RPG remaster viewmodel | `RPGGUN` **2544**; muzzle flash `RPGMUZZLEFLASH` **2545** | **PASS RPGGUN 2544 / RPGMUZZLEFLASH** — AD §2d remaster; v1 superseded |
| `weapons/duke-rpg-v1.png` | RPG viewmodel | `RPGGUN` **2544**; muzzle flash `RPGMUZZLEFLASH` **2545** | **SUPERSEDED** — remaster replaced by v2; retained for history |
| `weapons/duke-pipebomb-v31.png` (+ `duke-pipebomb-v31-sidebyside.png`) | Pipebomb remaster viewmodel / remote | `HANDTHROW` **2573**; `HANDREMOTE` **2570**; world `HEAVYHBOMB` **26** | **PASS HANDTHROW / HANDREMOTE / HEAVYHBOMB** — AD §2d remaster; v1/v2/v3 superseded (not staged) |
| `weapons/duke-foot-v2.png` (+ `duke-foot-v2-sidebyside.png`) | Mighty Foot / melee remaster | `KNEE` **2521**; related `FIST` **1640** | **PASS** — AD §2d remaster; v1 superseded |
| `weapons/duke-foot-v1.png` | Mighty Foot / melee | `KNEE` **2521**; related `FIST` **1640** | **SUPERSEDED** — remaster replaced by v2; retained for history |
| `enemies/duke-trooper-v21.png` (+ sidebyside, overlay-iou) | Assault Trooper remaster | `LIZTROOP` **1680+** (`LIZTROOPRUNNING` 1681, shoot 1715, jetpack 1725, …) | **PASS LIZTROOP 1680+** — AD §2d hires remaster of vanilla tiles; v1 superseded |
| `enemies/duke-trooper-v1.png` | Assault Trooper | `LIZTROOP` **1680+** | **SUPERSEDED** — replaced by v2.1; retained for history |
| `enemies/duke-pigcop-v21.png` (+ sidebyside, overlay-iou) | Pig Cop remaster | `PIGCOP` **2000+** (`PIGCOPSTAYPUT` 2001, dive 2045, dead 2060) | **PASS PIGCOP 2000+** — AD §2d hires remaster of vanilla tiles; v1 superseded |
| `enemies/duke-pigcop-v1.png` | Pig Cop | `PIGCOP` **2000+** | **SUPERSEDED** — replaced by v2.1; retained for history |
| `enemies/duke-octabrain-v1.png` (+ sidebyside, overlay-iou) | Octabrain remaster | `OCTABRAIN` **1820+** (`OCTABRAINSTAYPUT` 1821) | **PASS OCTABRAIN 1820+** — AD §2d hires remaster of vanilla tiles (IoU 0.962); replaces the earlier octabrain v1 under the same filename |
| `enemies/duke-commander-v62.png` (+ sidebyside, overlay-iou) | Assault Commander remaster | `COMMANDER` **1920+** (`COMMANDERSTAYPUT` 1921) | **PASS COMMANDER 1920+** — AD §2d hires remaster of vanilla tiles (v6.2) |
| `hud/hud-digitalnum-v1.png` | Digital LED number strip | `DIGITALNUM` **2472** | **PASS** — revised HUD pack; hires existing DN3D asset per §2c |
| `hud/hud-crosshair-v1.png` | Crosshair reference | `CROSSHAIR` **2523** | **PASS** — revised HUD pack; hires existing DN3D asset per §2c |
| `hud/hud-inv-icons-v2.png` (+ `.html`, notes) | Inventory icon strip | `FIRSTAID_ICON` **2460**, `HEAT_ICON` **2461**, `BOOT_ICON` **2463**, `JETPACK_ICON` **2467**, `AIRTANK_ICON` **2468**, `STEROIDS_ICON` **2469**, `HOLODUKE_ICON` **2470**, `ACCESS_ICON` **2471** (icon range **2460–2471**, excluding `BOTTOMSTATUSBAR` 2462) | **PASS v2** — nearest-neighbor ×8 (`ref-vanilla/inv/tile-*.png`); v1 superseded |
| `hud/hud-statusbar-with-inv-v1.png` | Statusbar + inventory overlay | `BOTTOMSTATUSBAR` **2462** | **FAIL / excluded** by revised AD; not committed |
| `hud/hud-fidelity-v1.1.png`, `hud/hud-fidelity-v1.1-sidebyside.png` | Superseded HUD composite references | `BOTTOMSTATUSBAR` **2462**, `DIGITALNUM` **2472**, `CROSSHAIR` **2523** | Legacy reference; not current revised HUD PASS |
| `hero/duke-hero-v2.png` | Hero marketing still | **not a tile** (site/launcher); player body `APLAYER` **1405**, `APLAYERTOP` 1400 | Site art |
| `cover/launcher-cover.png` | Launcher / skill card | **not GRP** — site asset | Deploy: `design/deploy/` |
| `cover/duke-cover-v2.png` | Full cover | site / marketing | |
| `cover/duke-cover-v2-320x200.png` | Cover 320×200 | site / launcher slot | |
| `ref/ref-duke-modern.png` | Quality anchor | n/a | AAA bar; pixel/PS1 = FAIL |

## Pipeline note

1. Live game: 8-bit tiles in `DUKE3D.GRP` / wasm `vendor/index.data`.
2. This folder: staging only.
3. Next engineering step: ART tile replacement or hires remap keyed by the IDs above.

## fx (VFX sprites) — PASS
Files in `fx/`. Method: deterministic procedural upscale of the vanilla tile; silhouette/alpha from the vanilla mask, palette/brightness curve from vanilla; no generative models (AD-BRIEF §2d). Each has `-sidebyside` and `-crop100` companions (see `fx/NOTES.md`).

| File | NAMES.H tile | Status |
|---|---|---|
| `fx/explosion2-f01-v3.png` … `explosion2-f14-v3.png` (f05 = canonical frame of the series; `explosion2-series-v3-contact.png`, `explosion2-series-vanilla-contact.png`, `explosion2-series-v3-meta.json`) | `EXPLOSION2` **1890** (frames 1890–1903) | **PASS** |
| `fx/shotspark1-v3.png` | `SHOTSPARK1` (NAMES.H define 2595; remastered tile is frame 1 = **2596**) | **PASS** |
| `fx/smallsmoke-v2.png` | `SMALLSMOKE` **2329** | **PASS** |
| `fx/shrinkspark-v2.png` | `SHRINKSPARK` **1646** | **PASS** |
| `fx/fire-v2.png` | `FIRE` **2271** | **PASS** |

## PASS batch after 78c4374 (2026-12-07)

| Folder | Files | Tiles (NAMES.H) |
|---|---|---|
| fx/ | rpgmuzzleflash-t2545/t2546-v1 | RPGMUZZLEFLASH 2545, +1 |
| fx/ | rpg-rocket t2605-v3, t2606-v2, t2607-v2, t2608-v4, t2609-v2, t2610-v2, t2611-v1, t2612-v1 | RPG 2605..2612 |
| fx/ | watersplash2-t1380..t1383-v1 | WATERSPLASH2 1380..1383 |
| fx/ | shotspark1-t2597/t2598-v1 | SHOTSPARK1 2595 +2, +3 |
| fx/ | smallsmoke-t2330..t2332-v3 | SMALLSMOKE 2329 +1..+3 |
| menu/ | logo-v2, menubar-v3, menuscreen-v3, dukenukem-v4, threedee-v4.1 | LOGO 2485, MENUBAR 2457, MENUSCREEN 2456, DUKENUKEM 2497, THREEDEE 2498 |
| fonts/ | bigalphanum-v2.1, minifont-v2.1, threebyfive-v2.1 (+NOTES-v2.1, NOTES-v2.1-ids) | BIGALPHANUM, MINIFONT 3072+ (without 3135), THREEBYFIVE 3010..3021 |
| duke/ | duke-walk f0-t1425-v5, f1-t1430-v6, f2-t1435-v5, f3-t1440-v6 | APLAYER walk frames |
| fx/ | coolexplosion1-t1369-v6.1 (+zones) | COOLEXPLOSION1 1360 +9 |
| fx/ | fire2310-t2311-v5 (+edge-compare) | FIRE 2310 +1 |
| fx/ | watersplash2-t1384-v7 | WATERSPLASH2 1380 +4 (1384) |
| fx/ | fire2310-t2310/t2312/t2313/t2314-v6 (+batch1 contact, GIFs) | FIRE 2310 +0, +2..+4 |
| fx/ | coolexplosion1-t1360/t1361-v4, t1362..t1364-v5 (+p1 contact, anim) | COOLEXPLOSION1 1360 +0..+4 |
| fx/ | fire2310-t2315/2316/2318/2319/2322/2323-v6 | FIRE 2310 +5,+6,+8,+9,+12,+13 |
| duke/ | duke-shoot-f0-t1405-v5.2 (+contact) | DUKE SHOOT 1405 |
