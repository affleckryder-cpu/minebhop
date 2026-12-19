# Changelog

All builds share one codebase. A given mod version behaves identically on every Minecraft version
and both loaders — only the compatibility metadata differs.

## 1.6.0

### Added
- **Crouch jump:** crouch in the air to pull your legs up, as in CS. Your feet reach 1.74 blocks
  instead of 1.44, enough to clear fences and walls. On by default; `crouchJump` turns it off

## 1.5.1

For Minecraft 1.18.2, 1.19.2, 1.20.1 and 1.21.1, on every loader. The other versions never had
this bug and stay on 1.5.0.

### Fixed
- Your character no longer freezes mid-stride, looking like it is always running, in third person
  and in the inventory screen

## 1.5.0

### Added
- **Surf**, off by default: stairs hit at bhop speed become ramps you slide along
- **`surf` preset:** air acceleration 150 and no fall damage. Turns surf on, or use `/bhop set surf true`
- `surfMinSpeed` setting: how fast you must hit stairs for them to become a ramp (300 u/s)

### Changed
- The fall damage switch has its own **Damage** section in settings
- `csgo`, `css` and `kz` presets turn surf and no fall damage back off

## 1.4.2 for Minecraft 1.18.2

First release for Minecraft 1.18.2, on Fabric and Forge. Requires Java 17.

### Included
- **Source movement:** bunny hopping, air strafing and Source-style ladders
- **HUD and XP bar speedometer**, both optional
- **Jump stats** after every jump
- **Settings screen** (`\`) with sliders, switches and presets
- **Server support**, including server settings sync

## 1.4.2 for Minecraft 1.19.2

First release for Minecraft 1.19.2, on Fabric and Forge. Requires Java 17.

### Included
- **Source movement:** bunny hopping, air strafing and Source-style ladders
- **HUD and XP bar speedometer**, both optional
- **Jump stats** after every jump
- **Settings screen** (`\`) with sliders, switches and presets
- **Server support**, including server settings sync

## 1.4.2

### Added
- **Server settings sync:** server owners can set the bhop physics for everyone on the server.
  Turn on `syncSettings` in `config/minebhop-server.json`.
- Your own settings are never overwritten, and they come back when you leave the server.

### Fixed
- NeoForge 26.x no longer shows a warning screen at startup
- The presets dropdown is no longer see-through

## 1.4.1 for Minecraft 1.20.1

First release for Minecraft 1.20.1, on Fabric and Forge. Requires Java 17.

### Included
- **Source movement.** Bunny hopping, air strafing and Source-style ladders, the same physics as
  every other build.
- **HUD and XP bar speedometer**, both optional.
- **Jump stats.** Distance, takeoff speed, top speed, strafes and sync after every jump.
- **Settings screen** (`\`) with sliders, switches and presets, including your own.
- **Server support.** Put the same jar on a server and players with the mod can bhop there.

## 1.4.1

### Added
- **Minecraft 1.21.11 support**, on Fabric and NeoForge, with every feature of the other builds.
  Requires Java 21.
- **Mod icon.** MineBhop now has its logo in the mods list on both loaders, and in Mod Menu.

No gameplay changes. Covers Minecraft 1.21.1, 1.21.11 and 26.1 to 26.3.

## 1.4.0 for Minecraft 1.21.1

First build for Minecraft 1.21.1, on Fabric and NeoForge, with everything in 1.4.0 below.
Requires Java 21.

## 1.4.0

### Added
- **Settings screen.** Press `\` or run `/bhop menu`. Every setting is a switch or a slider,
  grouped by section, with a presets dropdown along the top and a tooltip on each control. It also
  opens from the mods list: the Config button on NeoForge, and Mod Menu's settings button on
  Fabric (Mod Menu is optional).
- **Custom presets.** Save your current physics settings under a name and load them back, from
  the settings screen or with `/bhop preset save <name>`. They live in
  `config/minebhop-presets.json`, so they are easy to share. A preset holds everything outside
  the General section, so loading one never touches your HUD or server switches.

### Changed
- **Every number now has limits.** Each setting has a minimum and maximum, wide enough for every
  built-in preset and real experimentation, narrow enough that nothing turns the movement into
  something unrecognisable. They apply to the sliders, `/bhop set`, custom presets and the config
  file alike; a value outside its range in your config is pulled back in when it loads. Air
  acceleration tops out at 200.

### Removed
- **The `quake` preset.** It needs Quake-style strafe jumping (forward plus strafe, slow turns),
  so with CS-style strafing it just felt broken.

## 1.3.0

### Added
- **Jump stats** (`jumpStats`, off by default). After every jump, chat shows KZ-style stats:
  distance edge to edge, speed at takeoff, top speed in the air, strafe count, sync, and the
  height difference when you land higher or lower. Sync is averaged over the hop chain. With the
  HUD on, the stats show there instead of in chat.
- **XP bar speedometer** (`xpBarSpeed`, off by default). While you move, the XP bar fills with
  your speed toward 1000 u/s, running green to yellow to red, and the level number shows u/s.
  Standing still, your normal XP shows.
- **Server support.** Install the same jar on a Fabric or NeoForge server and players who have
  the mod get Source movement there automatically, with no `/bhop set allowOnServers`. Players
  without the mod can still join as normal.

### Changed
- **Redesigned HUD.** A compact panel with a hop status line and, with `jumpStats` on, the last
  jump as a small grid. Speed moved to the XP bar speedometer.

## 1.2.0

### Changed
- **Source movement is now off on multiplayer servers by default.** To a server's anti-cheat it
  is indistinguishable from a speed hack, and players were at risk of being kicked or banned on
  servers they joined without thinking about it. It still runs in singleplayer and when you host
  a LAN world. On any other server it stays off and says so once in chat; if the server allows
  it, `/bhop set allowOnServers true` turns it back on.
- **One jar per loader now covers Minecraft 26.1, 26.1.1 and 26.1.2.** The three builds were
  byte-identical apart from their version metadata.

### Added
- Links to the source code and issue tracker in the mod metadata, so players can reach them from
  their launcher's mod list.

## 1.1.0

### Added
- **NeoForge support.** Same features as Fabric, from the same shared sources.
- **Minecraft 26.1, 26.1.1, 26.1.2 and 26.3 support**, alongside the original 26.2.
- **Source-style ladders** (`sourceLadders`, on by default). You climb along your look direction
  rather than straight up: look up to ascend, look down to descend, strafe to slide across the
  ladder face. Climb speed scales with how steeply you look, up to 200 u/s. Looking level at a
  ladder holds you in place, as in Source.
- **Diagonal ladder climb** (`ladderDiagonalBoost`, √2 by default). Holding a forward/back key and
  a strafe key together climbs about 41% faster — 7.2 blocks/sec against 5.1 for forward alone, and
  4.0 for a vanilla ladder.
- **Ladder dismount** (`ladderDismountSpeed`, 270 u/s). Jumping pushes you along the ladder's
  facing, with no upward component, so you drop away as you leave.
- **`preserveMomentumOnDamage`** (on by default). Taking damage no longer destroys your speed.

### Fixed
- **Fall damage no longer ends a hop chain.** Damage makes the server call `markHurt()`, which
  pushes its own idea of your velocity back at the client. The server does not simulate Source
  movement, so applying it wiped out hundreds of u/s. Corrections that would *speed you up* are
  still applied, so explosions and mob knockback keep working.
- **`disableFallDamage` now actually works** in singleplayer and for a LAN host. It previously
  cancelled only the client's prediction while the authoritative side applied the damage anyway.
  Gated on your profile UUID, so on a LAN world only the host is affected.

### Changed
- **Fall damage is on by default** (`disableFallDamage` now defaults to `false`). Keeping your
  momentum is what mattered; the damage itself is part of the game.
- **The speedometer HUD is off by default** (`hud` now defaults to `false`). Press `[` for it.
- Keys are bound through Mojang's `InputConstants` rather than raw GLFW constants. Minecraft 26.3
  replaced GLFW with SDL3 and the underlying key codes changed, so raw values would have bound the
  wrong physical keys there.

## 1.0.0

Initial release. Fabric, Minecraft 26.2.

- Source engine ground movement: friction with `sv_stopspeed` behaviour, and acceleration toward a
  250 u/s run.
- Air acceleration with the 30 u/s air speed cap — the mechanic air strafing is built on.
- Bunny hopping, with the jump check ordered ahead of friction exactly as Source does it, so a hop
  timed onto the landing tick pays no friction and keeps all of its speed.
- Configurable hop timing: `bhopMode` (MANUAL/AUTO), `jumpBufferTicks`, `autoHopDelayTicks`,
  `perfectHopWindowTicks`, `minTicksBetweenHops`.
- `simulationTickrate` (64 by default), which sub-steps air acceleration and interpolates view yaw
  across the sub-steps. Minecraft ticks at 20 Hz and the air speed cap applies per step, so without
  this a naive port gains speed far too slowly.
- Speedometer HUD: speed in u/s and blocks/tick, ground/air state, hop streak, ground ticks per hop
  and speed gained or lost.
- `/bhop` command tree with tab completion over every setting, plus presets: `csgo`, `css`, `kz`,
  `quake`, `official`.
