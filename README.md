# Ghost Ninja — Frost & Shadow

A self-contained, landscape anime ninja duel game for Mohd Sohail Baig.

**Play:** https://mohdsohailbaig786-lab.github.io/ghost-ninja/

## Duel edition
Every chapter is a direct one-on-one arena fight. The villain enters, then FIGHT begins. There are no regular mobs, waves or boss support enemies. The hero’s demon remains an assist skill. In the finale, the Legendary Frost-Flame Tiger assists Young Ninja; the Nightmare Demon King is an atmospheric presence behind the seal, not another fighter. Jester copies and dragon mist are visual/projectile effects, not extra combatants.

The upgraded canvas art uses layered cel shading, outlines, armor plates, faces and eyes, distinct hair, flowing scarves, detailed weapons and trails. Weapon families have ready, wind-up, strike, recovery, jump, hurt and victory poses. Touch controls use inline SVG icons, glassy circles, character-specific skills and independent cooldown rings. Fullscreen, sound and pause are above the combat button cluster.

## Run
Open index.html in a modern browser or serve the folder with any static server. No build step, libraries, external CDNs, web fonts or audio files. GitHub Pages deploys main / root.

## Controls
| Action | Keyboard | Touch |
| --- | --- | --- |
| Move | A / D or arrows | Left / right arrows |
| Jump, double jump | Space / W / up | Jump icon |
| Combo / bow | J / Z, hold to chain | Attack, hold |
| Dash / recovery cancel | K / X | Dash icon |
| Ultimate | U | Unique upper skill icon |
| Demon assist | I | Unique demon icon |
| Pause | P / Escape | Pause |

Hold jump for height. Dash grants brief invulnerability and cancels attack recovery. Attacks have a wind-up before damage; the third combo hit is heavy. Skills have separate cooldowns. Watch the villain’s warning ring. Jump over ground shockwaves. Samurai Wraith is immune while still and vulnerable during attack dashes. Gold is score, never shop currency; green spirit orbs heal.

## Thirteen chapters
| Chapter | Assigned hero | Villain | Arena |
| --- | --- | --- | --- |
| 1 | Young Ninja | Ghost Imp | Broken village gate |
| 2 | Thief Girl | Skeleton Warrior | Misty abandoned field |
| 3 | Storm Caller | Lost Soul | Quiet ruined alley |
| 4 | Young Ninja | Ghost Ninja | Abandoned old fort |
| 5 | Kunoichi | Wraith Kunoichi | Misty lake |
| 6 | Half-Demon | Cursed Oni | Black mines |
| 7 | Fire Dancer | Shadow Jester | Abandoned carnival |
| 8 | Beast-Tamer | Shadow Assassin | Dark underground tunnels |
| 9 | Archer | Venom Witch | Wilted garden |
| 10 | Engineer | Thunder Oni | Stormy mountain peak |
| 11 | Veteran | Samurai Wraith | Burning ghost battlefield |
| 12 | Gentle Giant | Demon General | Ruined temple approach |
| 13 | Young Ninja + Legendary Frost-Flame Tiger | Spectral Dragon | Inside the ruined temple |

Winning awakens the chapter’s hero and unlocks the next chapter. Replay cleared chapters with any awakened hero. Bonus heroes: Illusionist Kunoichi after chapter 12; Blind Swordsman after chapter 13. No character shop. Beast-Tamer has a persistent spectral wolf; summoning adds his pup assist.

## Save, sound and screens
Progress uses localStorage key ghost-ninja-v1. It stays in this browser and does not sync across devices. Clearing site data removes progress; browser privacy settings may prevent saving. Sound is synthesized with WebAudio after interaction and has a mute toggle. The stage is always 16:9. Portrait phones display a rotate prompt. Fullscreen/landscape locking depends on browser support.

## Artwork and source
All code, CSS, SVG controls and synthesized audio live in index.html. Supplied artworks are in assets/:
- photo-b77353e4.png — title emblem
- photo-8fd097a1.jpg — cover/story background
- photo-214eb936.jpg — hero codex
- photo-b514eabf.jpg — villain codex
- photo-14d4b6e2.jpg — HUD reference in help
- photo-72a588e2.jpg — chapter 4 fort
- photo-5d2de34d.jpg — chapter 7 carnival
- photo-8b3f765d.jpg — chapter 10 storm
- photo-095654c8.jpg — chapter 11 battlefield
- photo-0eba74cf.jpg — chapter 13 temple

Fifteen owner-supplied anime PNGs now replace the first eight duels’ fighters. Remaining characters, locations and effects use the canvas renderer. Supplied artwork was provided by the owner; this repository does not assert third-party redistribution rights for it.

## Diagnostics
The stage element has a read-only data-status JSON mirror for QA: state, chapter, hero, health, boss health, enemy count, cooldowns and saved unlocks. Every active duel should contain exactly one boss enemy. Diagnostics do not provide a progression bypass.

## Anime sprite slots (edition 3.1)
The data-only fighterSlots.heroes and fighterSlots.villains arrays in index.html accept a file path, rendered height and facing. Empty slots retain the existing vector renderer. Add a PNG under assets and set its slot file path to extend the roster without rewriting combat.

Heroes: Young Ninja photo-5a90b7b5.png; Thief Girl photo-499cef29.png; Storm Caller photo-5a18d1b6.png; Kunoichi photo-1a3f7ced.png. Villains: Ghost Imp photo-d89a51c4.png; Skeleton Warrior photo-97f7a68c.png; Lost Soul photo-1c03c034.png; Ghost Ninja photo-736ae4e0.png; Wraith Kunoichi photo-198c1ac1.png.

The image pipeline preserves existing alpha, flood-clears edge-connected white background, and crops transparent margins once at load. Internal white armor, eyes and blade highlights remain intact. Cleaned transparent canvases are shared by menu portraits and animated duel fighters; originals are retained in assets. No external image service is used.

Animation uses facing flips, breathing/run bob, lean, jump stretch, dash afterimages, attack squash, hurt flash, and overlaid weapon arcs. One supplied pose per fighter is transformed, not a multi-frame hand-drawn animation sheet. Ice-glass touch pads use pale blue rims, power glyphs, press feedback and independent cooldown rings.

Read-only data-sprites diagnostics record ready/failed counts, crop sizes, transparent-pixel counts and render calls.

Additional heroes: Half-Demon photo-55f94060.png; Fire Dancer photo-951e23a1.png; Beast-Tamer with spectral wolf photo-b12c0557.png. Additional villains: Cursed Oni photo-67acdc72.png; Shadow Jester photo-917da838.png; Shadow Assassin photo-eda08d2c.png. Cursed Oni renders at 255 units vs human heroes around 180; Beast-Tamer’s wider combined wolf artwork renders at 191 units high. His duplicate persistent vector wolf is suppressed when the sprite is ready, while his summon skill remains available.
