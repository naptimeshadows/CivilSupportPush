# Civil Support for Enshrouded

Quality-of-life and settlement features for Enshrouded. One file (`POWRPROF.dll`) works for the game and the server.

**Pictures and videos:** [Civil Support on Nexus Mods](https://www.nexusmods.com/enshrouded/mods/519)

**Languages:** Civil Support supports every language the base game does, and follows your game's language setting. Native speakers are welcome to send corrections (Bug Report on the Esc menu).
- Altar names made by the mod and hauling tags in chest names are translated live: each player sees them in their own language.
- It works both ways: type a hauling tag, a rarity, Relay or Courier in any of these languages, and players with other language settings read it in theirs. A chest named "Bois" in a French game reads "Wood" in an English one.
- Your own words in a name stay as you wrote them.

**Where each feature works**
- **(Client)** works in your own game, on any server.
- **(Server)** works wherever the world is hosted: your game in singleplayer, or the dedicated server.
- **(Client + Server)** needs the mod in your game and on the dedicated server.

**Contents:** [Install](#install) · [Controls](#controls) · [Small Features](#small-features) · [Big Features](#big-features) · [Settings](#settings) · [Files you might open](#files-you-might-open) · [Help](#help)

## Install

**Your game**
1. Close Enshrouded.
2. In Steam, right-click Enshrouded, then Manage, then Browse local files.
3. Copy `POWRPROF.dll` into that folder, next to `enshrouded.exe`.
4. Start the game. When you enter a world, Civil Support shows which version your game and the server run.

**A dedicated server** (your own, or a host such as GPortal)
1. Stop the server and back up the world.
2. Upload `POWRPROF.dll` into the folder that holds `enshrouded_server.exe` (FTP for a hosted server).
3. Start the server. Its settings are in `CivilSupport.ini` beside the file.

**Updates:** after the first install, the game and the server update themselves (see Auto Update).

**Uninstall:** delete `POWRPROF.dll`. Civil Support can't run beside another mod that also uses a `POWRPROF.dll`.

## Controls

These are the default keys. Change any of them on the Esc menu's **Set Key Binds** page. On-screen keys follow your binds and switch to controller buttons while you use a controller.

| What | Keyboard | Controller |
|---|---|---|
| Water Dousing on / off | F8 | RT + View |
| Dousing: lock the focus | F9 | View + Up |
| Dousing: focus on you or your aim | Shift + F9 | View + Down |
| Dousing: arrows or plane | F10 | View + Left |
| Dousing: still water | Shift + F10 | View + Right |
| Dousing: radius smaller / larger | [ / ] | LT + Down / LT + Up |
| Dousing: height smaller / larger | Shift + [ / Shift + ] | RT + Down / RT + Up |
| Spot Strings: place a post | tap F7 | LB |
| Spot Strings: remove the last post | Shift + hold F7 | LB + RT |
| Spot Strings: remove every post | hold F7 | LB + LT + RT |
| Notice Board Work Menu | Shift + E at a board | LT + L3 |
| Hammer panel: trim on / off | F6 (panel open, Tab) | View + X |
| Hammer panel: Solid / Ethereal / Blank | Shift + F6 | L3 + View + X |
| Hammer panel: Ghost on / off | Shift + F5 | - |
| Hammer: Fill | hold Shift + left click | LT + X |
| Hammer: Replace | hold Shift + right click | RB + LT |
| Hammer projection nearer / farther | ' / ; | LT + Down / LT + Up |
| Hammer projection left / right | [ / ] | View + Left / View + Right |
| Hammer projection up / down | - / = | View + Up / View + Down |
| Survivor Chest Filtering | F6 (Attune panel open) | View + X |
| Lock / unlock a backpack slot | Alt + left click | LT + RT + X |
| Make an altar the main altar, or claim an abandoned base | Alt + F5 (in the altar's menu) | - |
| Subregion borders on the map | K (map open) | D-pad Down |
| Pick up a chest with its items | hold E | hold Y |
| Show the versions again | Alt + F9 | - |

## Small Features

### (Server) Chest Mover
Pick up a chest with everything still inside and set it down somewhere else.
- **How:** with an empty hand, hold E on the chest (hold Y on a controller), then place it.
- **In a base with permissions:** you need both the Chests and Build checks.

### (Client) Slot Lock
Lock backpack slots so their items stay with you.
- **How:** Alt + left click a backpack slot (LT + RT + X on a controller). A red frame marks it. Do it again to unlock.
- **Reminder:** the keys show left of the backpack whenever it is open.
- **What a lock stops**
   - Sort, Shift + click, Ctrl + click, Take All and Quick Stack leave locked slots alone
   - Loot, block refunds and furniture you pick up never land in a locked slot
- **What still works**
   - Dragging an item by hand never loses it; in singleplayer and when hosting, items drag freely into and between locked slots
   - A lock stays on when the slot is emptied
- **Limits**
   - Hotbar slots can't be locked
   - Your locks only affect you, and are kept per character

### (Client) Spot Strings
Leave a trail of see-through posts and follow the line back.
- **Place a post:** tap F7.
- **Take the last post back:** hold Shift + F7.
- **Clear them all:** hold F7.
- **Color:** on the Esc menu. Posts hide behind walls and terrain.

### (Server) Warmth Levels
Frost Resistance from furniture, equipment and consumables adds to your comfort level. Nothing to set up.

### (Server) Sparkworks Filters
More choices for "Triggered by" on Sparkworks parts.
- **Player:** players only (no longer catches Survivors).
- **Survivor:** Survivors only.
- **Human:** players and Survivors.

### (Client) Clock and Aim Distance
- **Clock:** the time of day, under your status icons.
- **Aim line:** how far away and how high your aim point is.
- **Turn off:** each has a switch on the Esc menu.

### (Client) Sign Text
Read signs from farther away.
- **How:** set the range (3 to 100 m) and the largest text size on the Esc menu.

### (Client + Server) Alerts
Civil Support's messages scroll in up to four rows at the bottom left.
- **Your alerts:** errors and refused actions, shown at once.
- **World alerts:** explorations, schedules, and "Entering" lines that name the base, region and subregion as you cross a border.
- **Colors:** one for each kind, on the Esc menu.

### (Client + Server) Auto Update
The mod keeps itself current.
- **Your game:** checks for a newer release when it starts and every hour, and also takes the server's version when you join a server that runs a newer one. The new version runs the next time you start the game.
- **A dedicated server:** checks a minute after it starts and then every 10 minutes. The new version runs from the next restart.
- **Turn off:** the Auto Update row on the Esc menu; `AutoUpdate=0` under `[Server]` in `CivilSupport.ini` for a dedicated server.

### (Client) Bug Report
Tell the mod's maker what went wrong, and read the answer in game.
- **Send a report:** Esc menu > Bug Report, describe what happened, press Send. Your note, your Civil Support logs and settings, and your game account number go privately to the mod's maker. Nothing is sent unless you press Send.
- **Read a reply:** an alert tells you one arrived; it shows in the Replies box on the same page. `To: Reporter` is only for you, `To: All` is for everyone in that world.
- **Answer a reply:** click Reply on it, type, press Send Reply. Only the mod's maker gets it.
- **If the mod's menus never appear:** the game sends one report by itself so the cause can be found. Turn that off with `Start-up Failure Report=0` under `[Client]` in `CivilSupport.ini`.

### (Client + Server) No Surprise Teleports
The game no longer teleports you back to your altar when it wrongly thinks you are stuck. If you really are stuck, respawn or teleport from the map.

## Big Features

### (Client + Server) Unlimiter

Build more Flame Altars and Water Dispensers than the game allows, and let every base name itself.

1. Raising the limit
   - Put @ in front of an altar's or Water Dispenser's name: each one raises your limit by one
   - The map and progress panels show the real count and the raised limit
   - The world's total is capped by the server's Max Altars setting (64 by default, up to 128)
2. A base and its main altar
   - A base is every altar whose areas touch
   - Each base has one main altar; its name starts with % and the text after it is the base's name
   - Every other altar of the base starts with @
   - The % and @ are hidden in the game's labels, except while you rename
   - To move the main altar, open another altar's menu and press Alt + F5
   - Added the mod to a world that already has bases? Open an altar's menu in your base and press Alt + F5 to adopt the base: you become its founder, which unlocks its Access page
3. Names
   - A new base's first altar is named after the land it stands on, like %Frigid Cliffs
   - Altars added later take the base's name, like @Frigid Cliffs
   - A name you give an altar is kept; only the % or @ in front may change
   - Start a name with % to make it the base's name (when the base has none)
4. The Altar Zone Chest
   - A small chest on the main altar's corner that holds what your explorers bring back
   - It only gives items: you can take from it, not put into it
   - It can't be picked up or moved; Alt + F5 moves it with the main altar
   - A new base's chest starts with a free Notice Board
5. When bases change
   - Two bases joining: the larger keeps its name and chest, and the smaller one's items move over
   - A base splitting: the larger piece keeps the name; the other gets a new main altar and name
   - Main altar removed: another altar of the base takes over, chest included
   - Last altar removed: the chest's items go to the Abandoned Zone Chests list, which a Courier 1 chest can collect

### (Client + Server) Subregions

The world is split into 16 subregions. Every base in one subregion shares one crafting inventory, so you can build many bases without breaking crafting menus.

1. Seeing the borders
   - On the map: press K (D-pad Down) to show or hide them
   - In the world: take out the Construction Hammer; borders show as bright blue lines
   - "Entering Region - Subregion" shows when you cross one

   ![Civil Support subregions](https://github.com/Naptimeshadows/CivilSupportPush/releases/download/v1.0.2.1.1.8/CivilSupport-Subregions-map.png)

2. Which subregion a base is in
   - Connected altars stay together, in the subregion their base covers most
   - Players near a base are told when expanding it moves it to another subregion
3. The floating islands
   - #16, Islands of the Ancients, is the floating islands of Cinder's Cradle (above 1,300 m, close to an island)
   - High ground that is not an island belongs to the subregion below it

### (Server) Hauling System

Survivors carry finished goods from their workstations into your chests on their own. You decide where everything goes by naming your chests. Each Survivor works within the range you set with the Summoning Staff, and they sleep at night like everyone else.

**How to use:** name a chest after what it should hold, such as "Ore", "Food / Seeds" or "*Weapons". The Esc menu's Item Tags page lists every word a chest name understands. Use the Summoning Staff on a Survivor to set their range, and press F6 with the Attune panel open to choose which chests they use.

**Quick Stack respects hauling tags:** a quick stack only puts an item in a chest whose name takes it. An item you placed by hand in a chest named for something else does not pull more of itself in.

1. Item Groups filter what goes into a chest, and show as colored labels
   - Tags are common words for kinds of items; item names and rarities work too
   - Type tags in your own language; tags, rarities, Relay and Courier show to each player in their own language, whatever language they were typed in
   - Add * before the group: this chest takes only that group
   - Add = before the group: only items the chest already holds
   - Add $ before the group: those items are salvaged automatically
   - Add ^ before the group: those items are deleted automatically
   - Add # before the group to keep those items out: "Equipment / #Helmets" takes all equipment except helmets
   - Use / for OR and & for AND, with a space on either side
   - Put ( ) around alternatives to link each of them: "$Common & ( Weapon / Helmet )" works the same as "$Common & Weapon / $Common & Helmet"
   - A modifier in front of a bracket applies to everything inside: "=( Helmet / Boots )" works the same as "=Helmet / =Boots"
   - A modifier touches its group: "#Helmets", not "# Helmets"
   - Spacing is fixed for you: "Crop/Plant" becomes "Crop / Plant"
   - A name that still isn't a hauling name gets you an alert that says why
   - A word that is no tag is ignored and shows white, so your own words can sit in a name: "Naptime / Trophies" still takes trophies
   - Marked chests are filled first, nearest first: * then = then $ then ^, then plain chests by best match
   - Groups only steer automatic moving; you can still put anything in a chest by hand
2. Relay Groups pass items from chest to chest
   - Numbers 1-10: a Relay chest sends its items to a Relay chest with a bigger number
   - Relay 10 sends its items out to your named chests
   - A Relay chest with a group keeps that group: "Furniture / Relay 1" sends out everything except furniture
3. Courier Groups let Survivors carry items between bases through Exploration
   - Numbers 1-20 let you plan separate routes
   - Courier chests are left alone by hauling unless you add h before the number ("Courier h3")
   - A base with a % main altar is a Courier stop
4. Custom Tags are groups you make yourself, on Esc > Item Tags > Custom Tags
   - Press New, type a name, and press Set; then type a tag or an item's name and press Add
   - A list of matches shows as you type; click one to add it
   - A chest named with a custom tag takes everything inside that tag, before any other group
   - Click a row to open it: Set renames it, a click on an entry removes it, Delete (two clicks) removes the tag
   - The whole server shares one list, and anyone can change it
   - Typing needs a keyboard; a controller can read the page
5. Survivor Chest Filtering switches a Survivor between any, magic, or non-magic chests
6. A red ! over a Survivor's head shows when they start hauling

**When Survivors haul:** when a machine finishes a recipe, a crop ripens, an animal has new produce, or a Relay chest gets new items, the matching Survivors within 50 m come. Everyone also makes a round at dawn and dusk.

**Examples of chest names**

| Name | What goes in |
|---|---|
| Ore | anything tagged Ore |
| Food / Seeds | food or seeds |
| *Weapons | weapons, and nothing else is ever hauled here |
| Equipment / #Helmets | all equipment except helmets |
| Weapons / $Uncommon | weapons; uncommon ones are salvaged |
| $Common & ( Weapon / Helmet ) | common weapons and common helmets, salvaged |
| =( Helmet / Boots ) | helmets and boots of kinds the chest already holds |
| Naptime / Trophies | trophies; "Naptime" is just your own word |
| Bad Guy Loot | whatever you put inside your custom tag "Bad Guy Loot" |
| Relay 1 | a drop-off chest: its items move on to a higher Relay chest |
| Furniture / Relay 1 | keeps furniture, sends everything else on |
| Courier h3 | cargo for courier run 3 that Survivors may also fill by hauling |

### (Server) Automatic Harvesting

Farmers and Hunters keep your fields and pens running without you.

1. Farmers
   - Collect ripe crops and fell fully grown trees you planted, and put the harvest in your chests
   - Replant for you: keep seedlings or saplings in any chest inside the Farmer's range; one is used and the plant stays
   - With no matching seedling in range, the crop is harvested the normal way and the plant is gone
2. Hunters
   - Collect what their animals produce
   - Refill feeders and pet bowls from a chest named "Feed"
3. Working hours
   - Survivors work 7:00 to 22:00 and sleep 23:00 to 6:00

### (Server) Base Permissions

Every base has its own Access list. The base's founder decides, player by player, who may open chests, use stations, build, expand the base, or change the list.

**How to use:** open the Work Menu at the base's Notice Board and go to the Access page. Add a player, then tick what they may do.

1. The checks
   - Chests: storage chests, rewards trunks and the Altar Zone Chest
   - Stations: crafting machines, Survivor crafting menus, crops and tame animals
   - Build: building, signs, doors, Water Dispensers and showcases
   - Expand: adding to the base
   - Set permissions: changing the list
   - The "Everyone else" row covers players who are on no row
   - Notice Boards are open to everyone; anyone can look through the Work Menu, and using it follows the checks
2. What needs which check
   - Moving a chest with Chest Mover: Chests and Build
   - Work order tiles: Stations
   - Machine schedules: Stations and Chests
   - Starting or calling back an Exploration or courier run: Build
   - Crafting menus only count the chests you are allowed to use
3. The founder
   - Whoever places a base's first altar is its founder
   - Only the founder sets the base's main altar
   - Abandon Base gives up the founder's seat and keeps everything else
   - Alt + F5 at a base with no founder claims it
4. PVP
   - Tick PVP on a row: inside that base, two players who both have the PVP check can hurt each other and can't heal each other
   - Players whose PVP comes from the same team can't hurt each other
   - The base's objects, farm animals, Survivors and pets are never hurt
5. Hidden Base
   - Tick Hidden Base at the bottom right of the Access page
   - The base's Flame Altars leave the map for everyone who is not on the list, and those players can't respawn there
6. Teams
   - A team groups players under a base's name, on the Team page
   - A team decides who may summon the base's Survivors

### (Client + Server) Work Menu

Run your whole settlement from a Notice Board.

**How to use:** stand at a Notice Board and press Shift + E (LT + L3 on a controller).

1. Work orders
   - Open any Survivor's crafting menu or any station straight from the board
   - Profession pages list the Survivors and every machine in range
2. Machine schedules
   - Pick the hours at which a machine's +1 or +10 is pressed for you
   - Today's Schedule lists every planned hour on the board's clock
3. Exploration
   - Send Survivors to named places in regions whose Ancient Spire your world has unlocked
   - They really leave home, and their finds come back to your base's Altar Zone Chest
   - Explorations and courier runs can repeat daily
   - Status tiles show who is out, where, and for how long
4. Alerts
   - When a scheduled hour starts something, every player gets one alert line for it
5. The Summoning Staff highlights the stations and chests a Survivor serves

### (Client + Server) Improved Construction Hammer

Place blocks you can walk through or see through, swap blocks without tearing them down, and move the hammer's projection freely.

**How to use:** open the hammer's building panel with Tab.

1. Block looks (on the panel)
   - F6: trim on or off
   - Shift + F6: Solid, Ethereal (see-through) or Blank (invisible, so trim can stand on its own)
   - Shift + F5: Ghost; the block keeps its look but you walk through it
   - Ethereal opacity is set on the Esc menu
2. Fill and Replace
   - Fill (hold Shift + left click): packs the brush, and blocks it replaces come back to you
   - Replace (hold Shift + right click): swaps only blocks that are already there; the old blocks come back to you
3. Moving the projection
   - Turn on Refined Hammer Control on the Esc menu
   - ' and ; move it nearer and farther (1 m to 64 m); [ ] left and right; - = up and down
   - Q + the mouse wheel also moves it
4. Fly Mode
   - Height can follow the camera or stay where you set it (Esc menu)

### (Client) Water Dousing

See how water flows around you: arrows for direction and speed, waterfalls, and still water. Use it to find leaks and plan irrigation.

1. Turn it on: F8 in a world
2. Where it looks
   - Shift + F9: around you, or around your aim point
   - F9: lock the focus in place while you work
   - [ ] change the radius; Shift + [ ] change the height
3. What it shows
   - F10: loose arrows or a plane
   - Shift + F10: still water, to find buried pools

## Settings

Almost everything is set on the Esc menu. The same values are kept in `CivilSupport.ini` beside the mod file.

**[Client]: your own game**

| Setting | Values | Default |
|---|---|---|
| White Dot Reticle | 1 shown / 0 hidden | 1 |
| Clock | 1 / 0 | 1 |
| Aim Distance | 1 / 0 | 1 |
| NPC Alert Icon (the red ! over a hauling Survivor) | 1 / 0 | 1 |
| Ethereal Block Opacity | 5 to 100 (%) | 80 |
| Auto Update | 1 / 0 | 1 |
| Start-up Failure Report (file only, not on the Esc menu) | 1 / 0 | 1 |
| Sign Text Range | 3 to 100 (m) | 9 |
| Sign Text Max Size | 12 to 120 | 36 |
| Error Alerts Colour | #RRGGBB | #FF752A |
| World Alerts Colour | #RRGGBB | #FFD670 |
| Hauling Colour, one per top group | #RRGGBB | a color per group |
| Hauling Colour for Custom Tags | #RRGGBB | #C8F0FF |

**[Server]: where the world runs** (your game in singleplayer or hosting; the dedicated server's own file otherwise)

| Setting | What it does | Default |
|---|---|---|
| VillagersAllProfessions | 0: villagers (citizens, Bards, Trader, Barber) haul Relay chests only. 1: they also unload every machine, crop, tree and animal | 0 |
| RelayPings | 1: a Relay chest that gets new items calls the villagers within 50 m | 1 |
| RelayFae | 1: "relay faeries" move each Relay chest's items on by themselves, with no villager needed | 0 |
| RelayExplorationLoot | 1: each base's Altar Zone Chest works as a Relay chest, so Exploration finds flow into your Relay chests | 0 |
| RelayHaulRange | How far (10 to 200 m) the relay faeries carry items to the next chest | 50 |
| CourierSpeed | Meters a courier covers in 15 seconds (10 to 2500) | 100 |
| MaxAltars | How many Flame Altars a world may have in all (16 to 128, in steps of 4 on the Esc menu) | 64 |
| AutoUpdate | Dedicated server only. 1: newer releases are downloaded and run from the next restart | 1 |

## Files you might open

All of these sit beside `POWRPROF.dll`.

| File | What it is |
|---|---|
| `CivilSupport.ini` | your settings (above) |
| `CivilSupport-HaulingLabels.txt` | every hauling group and tag |
| `CivilSupport-ItemTags.txt` | every item with its tags |
| `CivilSupport-ExplorationLoot.txt` | what explorers can bring back |
| `CivilSupport.log`, `CivilSupport-load.log` | what the mod did this run; a Bug Report sends these |

## Help

- **Nothing from the mod shows at all (no menu entries, no version line):** look for `CivilSupport-load.log` next to `POWRPROF.dll`, or in `%LOCALAPPDATA%\CivilSupport\`.
   - No such file anywhere: the game never ran the mod. Check that the file is named exactly `POWRPROF.dll` (not `POWRPROF (1).dll`), that it sits beside `enshrouded.exe`, and that your antivirus did not remove or block it. On Linux or Steam Deck (Proton), try the Steam launch option `WINEDLLOVERRIDES="powrprof=n,b" %command%`.
   - The file is there: post it (and `CivilSupport.log` if it exists) where you got the mod. Other overlays or injectors can keep the mod's menus from showing; try once with them off.
- **Something looks wrong:** press Bug Report on the Esc menu and say what you did and what you saw.
- **A feature does nothing on a server:** check that the server runs Civil Support. Both versions show when you join, and Alt + F9 shows them again.
- **After a game update:** the mod finds its way around the new game by itself in most cases. If a feature stops working, send a Bug Report; Auto Update picks up the fix once it is published.
- **Hauling goes to the wrong chest:** look the item up on the Esc menu's Item Tags page and compare its groups with your chest names.
- **A chest name shows no color:** it isn't a hauling name. A word shown white inside a colored name is being ignored.
