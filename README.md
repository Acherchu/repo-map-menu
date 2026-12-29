# Map Menu (R.E.P.O. mod)

An admin menu mod for **R.E.P.O.** (BepInEx plugin).

## Download

👉 **[Download the latest version](https://github.com/Acherchu/repo-map-menu/releases/latest)**: get `MapMenu-<version>.zip` under **Assets**.

## Install (Thunderstore Mod Manager)

1. Open **Thunderstore Mod Manager**, pick **R.E.P.O.** and a profile.
2. Make sure **BepInExPack** is installed in that profile (get it from the **Online** tab if not).
3. Go to **Settings → Import local mod** and choose the downloaded zip.
4. Start the game **modded**.

**Updating?** Remove the old Map Menu first, then import the new zip. Everyone in the lobby should have the same version.

**Joining late?** Also install **LateJoinPlus** (by RicketyWrecked) from the Online tab. With it, every room loads properly when you join mid-game.

## Keys

| Key | What it does |
|---|---|
| **F7** | Open the admin menu |
| **F5** | Time stop (host): everyone and everything freezes, even mid-air. F5 again to resume |
| **V** | Fly (WASD, Space up, Ctrl down, Shift fast) |
| **G** | God mode (heals you and you can't take damage) |
| **4** | 4th inventory slot (host) |
| **E** | Place a player you're holding (Bring Players) |
| **Delete** | Despawn the item you're looking at |
| **M** | Players panel (host): every player's head and name, with **DELETE** (they vanish into spectating, and stay gone across levels) and **ADD** (back in, next to you) |
| **Shift + Right click** | On a player: open a menu for just that player (left click still picks people up) |
| **L** | Leaderboard |
| **F9 / F10** | When someone joins late: **KEEP** or **DELETE** them (popup bottom left, after they've loaded in) |

## Admin menu (host only)

- **Go to a Map**: send the lobby to any shop, game map, or the King of the Losers arena. During a run it asks **Do you want to reload?** first: YES brings everyone to a random shop, NO lets you pick. In the lobby (before Start), pick one to make the run **start** there.
- **Items**: search and spawn any item, Spawn Scout, Spawn Guard Guns (Human Gun, Tranq Gun, Shotgun, Boltzap), Despawn All Items.
- **Players / Monsters**:
  - Players: Kill, Revive, Heal, TRAUMA, PINBALL, SEND TO HELL, Kill Everyone, Heal Everyone, Nuke All, Bring Players.
  - Torture extras: **FLASHBANG** (25 stun grenades all round them) and **ORBITAL STRIKE** (one grenade splits into 81 that land in a huge target pattern and all blow at once).
  - Monsters: spawn any monster; Kill, Heal, Stun, TRAUMA, PINBALL, SEND TO HELL; Kill All / Stun All. Spawned monsters stay put and work in the shop.
  - PINBALL: they bounce off every wall like a rubber duck; each hit explodes for 10 damage, until they die.
- **Tortures** (Shift + right click a player, or the Torture page), sorted by colour:
  - **Blue (chill):** Paper Cuts (down to 1 health), Heart Attack, Banana Peel, Send to Hell, Roomba, Stuck in the Ceiling, Pinned (trapped under a duck bucket against a wall), Pet Rock (a heavy block on a rope that slows them down), Trampoline, Merry-Go-Round, Blink, Figure Eight, Shaken Not Stirred.
  - **Orange:** Trauma, Home Run, Countdown, Gamble, Ban Hammer, Flashbang, Staff Circle, Phantom Blaster Circle, Shopping Spree, Halo, Bomb Hula Hoop, Grenade Juggle, Spiral Staircase, Atom, Disco Ball, Bomb Snake, Spinning Top.
  - **Red:** Pinball, Barrage, TNT Barrel, Implode, Orbital Strike, Laser Strike, Item Tornado, Piñata, Airstrike, Chain Reaction, Bomb Cube, Tornado of Doom, Pyramid Scheme, Carpet Bomb, Cage Match, Heartbreaker, Smile!, Sine Wave, Bullseye, Bomb Saturn.
  - **Pink (APOCALYPSE tier):** Apocalypse (bomb sword, carried to the middle of the map, a summoning circle of bombs and laser staffs), DNA Helix, Fireworks Finale, Doomsday Clock, Bomb Ferris Wheel, Laser Disco, Laser Cage, Bomb Dragon, Hyperspace, Stonehenge, Blender, Armageddon Rain, Firing Squad, The Big One.
  - **UNFINISHED** tab: tortures still being worked on, now including **THE 10,000**: 10,000 different kills made of real game items (guns shoot, grenades blow, cameras flash, scales say LOSER...), each with its own (much funnier) joke. At the end something actually kills them - a piano drops, a rubber duck quacks them to death, a shopping cart runs them over - or sometimes they just live and get a participation trophy. Filter by colour or kind, search by word or #number, star your favourites, or hit **RANDOM**.
  - **Roomba**, **Stuck in the Ceiling**, **Pinned** and **Pet Rock** let you pick how long they last (1 s to 10 min).
- **Share Admin**: give a friend the menu in your lobby (they need the same Map Menu version).
- **Leaderboard** (L): kills, times tortured and deaths of everyone who has ever played in your lobbies, with a search box. Ramming someone with a Scout, shooting them or torturing them to death gets you the kill. It saves by itself.
- **MORNING MEETING** (Abilities): everyone lifts off one at a time, floats through the walls to the middle of the map and hangs there in a slowly spinning circle. Press again to end it.
- **Third Person** on/off.
- **ESP** on/off (Abilities): see every player (box + name + distance) and item (valuables show their $ value) through walls, on your screen only.
- **GRAB ME = DEATH** on/off: when on, anyone who picks you up gets launched into a wall and blows up.
- **Bring Players** (Players page): pick players and they stack frozen at your crosshair; press E to place them one at a time.
- **NUKE ALL** (Players page): warning, red flashes, then 200 grenades with random fuses across the map. Survive the blasts and you live.

Also included: super guns (5x bullets, 20,000 damage, no cooldown), only the host can make the truck leave, inventory works in the shop, lobbies hold up to 20 players, flushing a toilet makes it explode 2.5 s later, dead players' heads under a shop extraction point revive instantly, and (with GRAB ME = DEATH on) anyone who grabs the host gets launched into a wall and blows up.
The GAMBLE's 1 minute of maxed stats and the upgrade page's **-1** set stats to the exact right number for everyone, straight away.

## Your own menus (players with the mod)

- A **SCOUT BATTLES** intro the first time the main menu loads: a black hole forms, the title flies together, then it explodes into the menu.
- A new **main menu**: a foggy forest with clouds, an old cabin and a gravel path, and a yellow duck with a crown sitting on a branch swinging its legs.
- The **lobby** shows the inside of a shop with a Scout parked in it.

Players without the mod still see almost everything the host does to them. You need the mod to open the menu, fly or use god mode yourself.
