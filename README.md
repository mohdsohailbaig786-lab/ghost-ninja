# Ghost Ninja — Frost & Shadow

A self-contained, landscape 2D side-scrolling ninja adventure made for Mohd Sohail Baig.

**Play:** https://mohdsohailbaig786-lab.github.io/ghost-ninja/

## Run
Open index.html in a modern browser, or serve this folder with any static web server. No build tools, external libraries, CDNs, fonts or audio downloads are required. GitHub Pages deploys main, repository root.

## Controls
| Action | Keyboard | Touch |
| --- | --- | --- |
| Move | A/D or left/right arrows | LEFT / RIGHT |
| Jump / double jump | Space, W, up arrow | JUMP |
| Combo / ranged attack | J or Z; hold to chain | ATTACK; hold |
| Dash / cancel | K or X | DASH |
| Ultimate | U | Hero's unique ULT icon |
| Demon companion | I | Hero's unique DEMON icon |
| Pause | P or Escape | Pause |

Hold jump for more height. Dash has brief invulnerability. A three-hit combo ends in a heavy strike. Skills have independent cooldowns. Watch the red wind-up warning, then evade. The Samurai Wraith is vulnerable only during its attack dash. Gold is score, never a shop currency. Green spirit orbs heal.

## Campaign
| Chapter | Hero | Boss | Location |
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
| 13 | Young Ninja + Legendary Frost-Flame Tiger | Spectral Dragon + Nightmare Demon King | Inside the ruined temple |

Clearing chapters awakens their assigned heroes for replay of cleared chapters. Bonus heroes: Illusionist Kunoichi after chapter 12; Blind Swordsman after chapter 13. No character shop. The finale tiger is always alongside Young Ninja.

## Saving and sound
Progress is stored locally in this browser under ghost-ninja-v1. It does not sync between browsers or devices; clearing site data removes it. Browser privacy settings can prevent saving. WebAudio effects begin after interaction and can be muted. Rotate phones to landscape; fullscreen is optional and subject to browser support.

## Files and artwork
- index.html: all game code, styling, canvas graphics, UI, audio synthesis and campaign data.
- assets/photo-b77353e4.png: supplied title emblem.
- assets/photo-8fd097a1.jpg: supplied cover/background.
- assets/photo-214eb936.jpg: supplied heroes group, codex.
- assets/photo-b514eabf.jpg: supplied villains group, codex.
- assets/photo-14d4b6e2.jpg: supplied HUD design reference, how-to-play page.
- assets/photo-72a588e2.jpg: chapter 4 fort.
- assets/photo-5d2de34d.jpg: chapter 7 carnival.
- assets/photo-8b3f765d.jpg: chapter 10 storm.
- assets/photo-095654c8.jpg: chapter 11 battlefield.
- assets/photo-0eba74cf.jpg: chapter 13 temple.

All artwork was supplied by the owner; other scene/character/effect art is drawn in canvas. This repository does not assert third-party redistribution rights for supplied artwork.

## Technical notes
1280×720 logical canvas scales with a letterboxed 16:9 stage. Portrait play is blocked by a rotate prompt. Frame delta is clamped after slow frames. Combat, particles and projectiles use a shared requestAnimationFrame loop. A read-only GhostNinja.status object is available in the developer console for diagnostics.
