# Ghost Ninja — Complete Anime Roster

A landscape, self-contained HTML/CSS/JavaScript canvas ninja duel game for Mohd Sohail Baig.

Play: https://mohdsohailbaig786-lab.github.io/ghost-ninja/

## Edition 8.0 — 40 sheets / 214 authored frames

- All 13 heroes and 13 villain bosses use owner-supplied sprite images. The Nightmare Demon King is a large cinematic sprite behind the final seal, not a second enemy.
- All 13 hero demons are summoned with I or the separate demon button. The legendary Frost-Flame Tiger is a large permanent ally in duel 13, **not** the demon-button summon. Young Ninja still summons Frost Flame Imp.
- Twelve villain demon sprites appear beside their villains in the codex and chapter introductions. They are **lore only**: they are never added to combat enemies, projectiles or damage logic.
- Every chapter is a direct 1v1 duel. No regular mobs, waves or boss helper enemies.
- Illusionist Kunoichi unlocks after duel 7; Blind Swordsman after duel 11. Both are replay choices and lend spectral aid during finale demon assists when awakened. Existing saves migrate to the earlier unlock thresholds.
- Polished circular ice-glass controls use SVG glyphs, keyboard hints and independent ultimate/demon cooldown rings. Utilities stay above combat controls.

## Controls

| Action | Keyboard |
|---|---|
| Move | A/D or arrows |
| Jump / double jump | Space, W or up |
| Attack / combo | J or Z |
| Dash | K or X |
| Hold guard | B or Shift |
| Ultimate | U |
| Summon hero demon | I |
| Pause | P or Escape |

Touch controls mirror these actions. Sound starts after interaction, with a mute toggle. Portrait phones show a rotate prompt. Fullscreen/orientation locking depends on browser support.

## Chapters

1. Young Ninja vs Ghost Imp — broken village gate
2. Thief Girl vs Skeleton Warrior — misty abandoned field
3. Storm Caller vs Lost Soul — quiet ruined alley
4. Young Ninja vs Ghost Ninja — abandoned old fort
5. Kunoichi vs Wraith Kunoichi — misty lake
6. Half-Demon vs Cursed Oni — black mines
7. Fire Dancer vs Shadow Jester — abandoned carnival
8. Beast-Tamer vs Shadow Assassin — dark underground tunnels
9. Archer vs Venom Witch — wilted garden
10. Engineer vs Thunder Oni — stormy mountain peak
11. Veteran vs Samurai Wraith — burning ghost battlefield
12. Gentle Giant vs Demon General — ruined temple approach
13. Young Ninja vs Spectral Dragon — inside the ruined temple

Samurai Wraith is vulnerable while moving, not while standing still. Watch attack tells and use dash invincibility. Hero stats, weapon combos and signature powers differ.

## Art pipeline

All 27 six-pose sheets and 13 four-pose common sheets, 53 roster images and the original 10 supplied title/group/UI/location artworks are under assets. Source image files are preserved. At load, existing alpha is preserved, edge-connected white is removed, and opaque painted backgrounds use an edge-barrier matte. Transparent margins are cropped; textures are resized to bounded GPU dimensions. Three images are processed at a time to reduce memory spikes. The title displays loading progress and combat waits for the complete roster. No external image service, library, CDN, build step or audio file is required.

Sprites use facing flips, breathing/run bob, lean, jump stretch, attack squash, dash afterimages and hurt flashes, plus canvas weapon arcs and particles. Fighters with pose sheets use six authored state frames (ready, run, jump, attack, hurt and ultimate), sliced from the supplied 3-column by 2-row sheets and cleaned/cropped per cell. Transform animation and effects add motion between state changes. Each moving/running state currently has one authored pose, not a fully hand-drawn multi-frame walk cycle. The single-sprite transform path remains a fallback if a frame is unavailable. Fighter rendering no longer falls back to vector figures. Companion rendering is sprite-based; effects and projectiles remain procedural.

The poseFiles registry maps each fighter to its six-pose sheet; data-poses reports loaded sheets, frame counts, failures and actual authored-frame usage. The data-only fighterSlots object covers heroes, villains, cinematics, demons, beasts and lore. Add a PNG path, name and display height to extend a slot. Lore slots are read only by menu/codex construction.

## Save and hosting

Progress uses localStorage key ghost-ninja-v1. It is local to each browser, does not sync and can be lost when site data is cleared. No character shop or account is required. GitHub Pages serves main/root. Supplied art was provided by the owner; this repository does not assert third-party redistribution rights.

## Diagnostics

The stage element exposes read-only data-status, data-sprites and data-poses JSON for QA: chapter, player/boss state, enemy count, cooldowns, unlocked heroes, ready/failed sprite counts, matte method and render calls. Cinematic King, Tiger and bonus-support render counters are included. Diagnostics do not provide a progression bypass.

## Shared hero states

Every hero has a second 2x2 sheet: dash, guard, victory, defeat. The commonFiles registry maps these sheets. They use the same per-cell cleanup/crop pipeline and are selected during the corresponding game states. Hold the shield touch pad or B/Shift to guard on the ground: frontal damage is reduced by 70%, movement slows, and attacks require releasing guard. Guard is not invulnerability and does not replace dash invincibility.


## Illustrated controls and arenas (10.0)
All 13 chapters now use the supplied local background artworks. Touch controls use cut-out artwork: a drag joystick with a separate moving knob, attack, jump and dash pads, and unique ultimate/demon image pairs for every hero. Drag up on the joystick or use Jump; A/D and arrow keys remain available. Cooldown rings, guard, keyboard hints and press feedback remain active. UI artwork is cropped to transparent circular textures at runtime from repository-local source images.
