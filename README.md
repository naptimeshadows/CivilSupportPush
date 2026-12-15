# Civil Support for Enshrouded

Quality-of-life and settlement features for Enshrouded. One file (`POWRPROF.dll`) works for the game and the server.

**Pictures and videos:** [Civil Support on Nexus Mods](https://www.nexusmods.com/enshrouded/mods/519)

(Client) runs on your own game. (Server) runs wherever the world is hosted: your game in singleplayer, or the dedicated server. A feature marked (Client + Server) needs the mod on both sides when you play on a dedicated server.

**Contents:** [Install](#install) · [Controls](#controls) · [Small Features](#small-features) · [Big Features](#big-features) · [Settings](#settings) · [Files the mod keeps](#files-the-mod-keeps) · [Help](#help)

## Install

**Your game**
1. Close Enshrouded.
2. In Steam, right-click Enshrouded, then Manage, then Browse local files.
3. Copy `POWRPROF.dll` into that folder, next to `enshrouded.exe`.
4. Start the game. Civil Support shows which version your game and the server run when you enter a world.

**A dedicated server** (your own, or a host such as GPortal)
1. Stop the server and back up the world.
2. Upload `POWRPROF.dll` into the folder that holds `enshrouded_server.exe` (FTP for a hosted server).
3. Start the server. Its settings are in `CivilSupport.ini` beside the file.

**Updates:** after the first install, both update themselves (see Auto Update below).

**Uninstall:** delete `POWRPROF.dll` from the folder. Civil Support can't run beside another mod that also uses a `POWRPROF.dll`.

**Playing on a server without Civil Support:** the (Client) features still work there. The (Server) features need the mod on the server.

## Controls

These are the default keys. Change any of them on the Esc menu's **Set Key Binds** page. The on-screen keys follow your binds and switch to controller buttons while you use a controller.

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
| Lock / unlock a backpack slot | Alt + left click | RT + X |
| Make an altar the main altar, or claim an abandoned base | Alt + F5 (in the altar's menu) | - |
| Subregion borders on the map | K (map open) | D-pad Down |
| Pick up a chest with its items | hold E | hold Y |
| Show the versions again | Alt + F9 | - |
| Write the water around you to the log (for bug reports) | Alt + F8 | - |

The Esc menu also holds the switches for the clock, aim line, reticle, Ethereal opacity, sign text, colors, Auto Update, Bug Report and the server settings.

## Small Features

**(Server) Chest Mover:** Hold E on a chest that still has items in it to pick it up, as long as you have an empty hand. Set it down anywhere, and everything inside comes along. In a base with Base Permissions, moving a chest needs both the Chests and Build checks.

**(Client) Slot Lock:** Alt + left click (Right Trigger + X on a controller) locks a backpack slot, marked with a red frame. Locked items stay put, and the mod never touches them. Works on any server, even one without Civil Support.
- Sort, Shift + click, Ctrl + click, and Take All only use unlocked slots
- Shift + click or Ctrl + click on a locked item is refused with a message
- Looting, block refunds, and furniture you pick up never land in a locked slot
- The quick stack machine only takes from unlocked slots
- Hotbar slots can't be locked, so a swing never hits the wrong item
- Dragging an item by hand never loses an item; in singleplayer and when hosting, items drag freely into and between locked slots
- Your locks only ever affect you, never another player
- Locks are kept per character
- Frames show in the backpack and chest screens only, not in crafting menus

**(Client) Spot Strings:** Drop see-through posts as you explore, then follow the line back home. Tap F7 for a post, hold Shift + F7 to take the last one back, hold F7 to clear them all. Posts hide behind walls and terrain, and you pick their color on the Esc menu.

**(Server) Warmth Levels:** You relax more when you're nice and toasty; Frost Resistance gained from furniture, equipment, and consumables all add to your comfort level.

**(Server) Sparkworks Filters:** The "Player" filter no longer catches Survivors. New "Survivor" and "Human" filters cover Survivors only, or Players and Survivors together.

**(Client) Clock and Aim Distance:** A clock under your status icons shows the time of day. Below it, a line shows how far away and how high your aim point is. Each can be turned off on the Esc menu.

**(Client) Sign Text:** Choose how far away sign text can be read (3 to 100 m) and how large it gets, on the Esc menu.

**(Client + Server) Alerts:** Civil Support's messages scroll in up to four rows at the bottom left. Your own alerts (errors, refused actions) and world alerts (explorations, schedules) each have a color you can change on the Esc menu. "Entering" alerts name the base, region and subregion as you cross a line.

**(Client) Auto Update:** Join a server running a newer Civil Support, and your game downloads that version on its own. Your game also checks for a newer release when it starts and every hour. Every update is signed by the mod's maker and checked before it's used. The new version runs the next time you start the game. Turn it off with the Auto Update row on the Esc menu.

**(Server) Auto Update:** A dedicated server checks for a newer Civil Support release a minute after it starts and then every 10 minutes. It downloads the release, checks its signature, and runs it from the next restart, so one restart is all an update takes. Turn it off with AutoUpdate=0 under [Server] in CivilSupport.ini.

**(Client) Bug Report:** Something went wrong? Press Bug Report in the Esc menu, describe what happened, and press Send. Your note, your Civil Support logs and your Civil Support settings go privately to the mod's maker. Nothing is sent unless you press Send, and the logs hold no account or computer names. The report also carries your game account number, so an answer can be sent to you alone. When the maker answers your report, the reply shows in a Replies box on the same page, and an alert tells you a new one arrived until you have opened the page. Each reply starts with `To: Reporter` (only the player who sent the report sees it) or `To: All` (everyone playing in that world sees it). To answer a reply, click Reply on it, type in the note box and press Send Reply. Your answer goes only to the mod's maker, never to other players. A report the maker has closed takes no more answers.

**(Client) Start-up Failure Report:** If Civil Support starts in your game but its menus never get ready, the game sends a report by itself, so the cause can be found even when the Bug Report button never shows. It sends the same things as a Bug Report (`CivilSupport-load.log`, the Civil Support logs and settings, which hold account numbers, the world's ID and base names), privately to the mod's maker, with Windows user names in folder paths removed. At most one report per mod version. Nothing is sent once the menus are ready in a world; nobody has to open the Esc menu for that. Turn it off with `Start-up Failure Report=0` under `[Client]` in `CivilSupport.ini`.

**(Client) Item Tags:** The Item Tags page on the Esc menu lists every word a hauling chest name understands, by weight and in its color, so you can see what will work before you name a chest. Its Custom Tags button opens the page where you make your own groups (see Hauling System).

**(Client + Server) No Surprise Teleports:** The game's safety teleport, which sent you back to your altar when it wrongly thought you were stuck, is turned off. If you ever really get stuck in terrain, respawn or teleport from the map.

**(Client) Key Binds and Controller:** Every Civil Support key can be changed on its own key bind page in the Esc menu. Full controller support is included, and the on-screen keys switch when you swap between keyboard and controller.

## Big Features

### (Client + Server) Unlimiter

Put @ in front of a Flame Altar's or Water Dispenser's name, and it stops counting toward the placement limit. Build as many as your base needs. Every base also gets one main altar, marked by its Altar Zone Chest, and a name drawn from the land it stands on.

**How to use:** rename an altar or Water Dispenser so its name starts with @. To move a base's main altar, open that altar's menu and press Alt + F5.

- @ before an altar or Water Dispenser name skips the placement limit
- The Altar Zone Chest sits on the main altar's corner, clear of spawn points
- It is a small chest (under a third of the normal size) and holds Exploration finds; it can't be picked up or moved
- It only gives items: a drag or Shift + click into it leaves the item with you
- A new base's chest starts with a free Notice Board
- Relay Exploration Loot sends those finds on into your Relay chests
- Your altar limit is 10 higher at every Flame level
- Up to 64 altars in a world by default (the server's Max Altars setting, 16 to 255); the game's own limit of 16 bases no longer breaks crafting
- Automatic naming
   - A new base's first altar gets a region name, like %Frigid Cliffs
   - Altars added later take the base name with @, like @Frigid Cliffs
   - The mod remembers whether each altar's name came from a player or from the mod; a name that came from neither is treated as an error and takes the base's name at the next base update (an altar added, or Alt + F5)
- Modifiers
   - % marks the base's main altar; the text after it is the base's name, shown green once the server lists it
   - @ marks every other altar of the base
   - Each base keeps one % altar; a second one loses its %
   - The % and @ are hidden in the game's labels, except while you rename
   - The % altar makes its base a Courier stop: Survivors carry items between bases through Exploration (see Courier Groups under Hauling)
- Naming conventions
   - A base is every altar whose areas touch
   - Names you give your altars are never changed; only the % or @ in front may change
   - Start a name with % to make it the base's name (only when the base has none)
   - Alt + F5 moves the Altar Zone Chest and the % to the chosen altar
   - When all altars share the base's name, only the modifiers swap: the chosen altar becomes %Name, the old main altar @Name
   - When the chosen altar has a name a player gave it, it keeps that name and gains the %; that name is now the base's name, and the old main altar keeps its own text with @
   - In a base with no name yet, the chosen altar's own name becomes the base's name
   - Bases joining: the larger base keeps its name and its chest; the smaller base's items move over
   - A base splitting: the larger piece keeps the name; the other piece gets a new main altar and a new name
   - Main altar removed: another altar of the base becomes the main altar and gets the Altar Zone Chest right away
   - Last altar removed: the base ends, and its chest's items go to the Abandoned Zone Chests list, which a Courier 1 chest can collect

### (Client + Server) Subregions

The world is split into 16 subregions, and every base in one subregion shares one crafting inventory. Build as many bases as you like without breaking crafting menus.

**How to use:** nothing to set up. Press K with the map open to see the borders, or take out the Construction Hammer to see them in the world.

![Civil Support subregions](https://github.com/Naptimeshadows/CivilSupportPush/releases/download/v1.0.2.1.1.8/CivilSupport-Subregions-map.png)

- Ground borders follow the terrain: plateau edges, cliffs, and shores
- #16, Islands of the Ancients is the floating islands of Cinder's Cradle: above 1,300 m, within 64 m of an island
- High ground outside the islands stays in the subregion below it

- Connected altars stay together in the subregion their base covers most
- "Entering Region - Subregion" shows when you cross a border, and "Entering" with the base's name (up to 47 characters) when you walk into a base
- Players near a base are told when expansion moves it to another regional inventory
- Splitting or merging bases elects a name from the altars' last names
- With the Construction Hammer out, subregion borders show in the world as bright blue lines
- Press K on the map to show or hide the subregion borders: white on the ground, blue around the floating islands

### (Server) Hauling System

Survivors carry finished goods from their workstations into your chests on their own. You decide where everything goes just by naming your chests, so you never have to empty the smelter by hand again. Each Survivor works within the range you set with the Summoning Staff, and they sleep at night like everyone else. Chest names show in colors you choose on the Esc menu, so groups stay easy to tell apart for any eyes.

**How to use:** name a chest after what it should hold, such as "Ore", "Food / Seeds" or "*Weapons". Every group name and tag is listed in `CivilSupport-HaulingLabels.txt` beside the mod file. Use the Summoning Staff on a Survivor to set their range, and press F6 with the Attune panel open to choose which chests they use.

1. Item Groups provide item filtering in chests, and show as colorized labels
   - Tags are based on common sense terms and are well documented
   - Item names and Rarity get sorted first
   - Marked chests come first, nearest first: * then = then $ then ^, then plain chests by best match
   - Add * before the group for chest exclusivity
   - Add = before the group for item exclusivity
   - Add $ before the group to Salvage items automatically
   - Add ^ before the group to Delete items automatically
   - Add # before the group to keep those items out: "Equipment / #Helmets" takes all equipment except helmets
   - Use / and & as logical control for OR and AND, with a space on either side
   - Put ( ) around alternatives to link each of them: "$Common & ( Weapon / Helmet )" works the same as "$Common & Weapon / $Common & Helmet"; one level of brackets only, and no modifier on a bracket itself
   - A modifier touches its group: "#Helmets", not "# Helmets"
   - Spacing is fixed for you: rename a chest "Crop/Plant" or "&^ Helmets" and the server changes it to "Crop / Plant" or "& ^Helmets"; only spaces are added or removed
   - A name with a separator or modifier that still isn't a hauling name gets you an alert that says why (an unclosed bracket, a word that is no tag, and so on)
   - A word that is no tag is ignored and shows white, so your own words can sit in a name: "Naptime / Trophies" still takes trophies
   - Groups only steer automatic moving; you can still put anything in a chest by hand
2. Relay Groups can transfer items between chests, either through Villager roaming or automatically
   - Numbers 1-10 only send items to a Relay chest with a bigger number
   - Relay 10 only sends items out to filtered non-relay chests
3. Courier Groups let Survivors move items between bases automatically through Exploration
   - Numbers 1-20 give lots of space for transportation networks
   - Courier chests block automatic item moving unless you add h before the number
   - Add % before your altar name and that base becomes an Exploration region
4. Custom Tags are groups you make yourself, on Esc > Item Tags > Custom Tags
   - Press New, type a name, and press Set; then type a tag or an item's name and press Add
   - A list of matches shows as you type, each marked as a tag with its weight, an item name, or a rarity; click one to add it
   - A chest named with a custom tag takes everything inside that tag, and custom tags sort before every other group, item names included
   - Click a row to open it: Set renames the tag and keeps what is inside, a click on an entry removes it, Delete (two clicks) removes the tag
   - The whole server shares one list, every player sees it, and anyone can change it
   - Names and entries can't hold modifiers or separators, a name can't be an existing tag or item name, and Relay, Courier, and other custom tags can't go inside one
   - Custom tags have their own color on the Esc menu
   - Typing needs a keyboard; a controller can read the page
5. Survivor Chest Filtering switches a Survivor between any, magic, or non-magic chests
6. A red ! over a Survivor's head shows when they start hauling

**When Survivors haul:** a machine that finishes a recipe, a crop that ripens, an animal with new produce, and a Relay chest that gets new items each call the matching Survivors within 50 m. Everyone also makes a round at dawn and dusk.

**Examples of chest names**

| Name | What goes in |
|---|---|
| Ore | anything tagged Ore |
| Food / Seeds | food or seeds |
| *Weapons | weapons, and nothing else is ever hauled here |
| Equipment / #Helmets | all equipment except helmets |
| Weapons / $Uncommon | weapons; uncommon ones are salvaged |
| $Common & ( Weapon / Helmet ) | common weapons and common helmets, salvaged |
| Naptime / Trophies | trophies; "Naptime" is just your own word |
| Bad Guy Loot | whatever you put inside your custom tag "Bad Guy Loot" |
| Relay 1 | a drop-off chest: its items move on to a higher Relay chest |
| Courier h3 | cargo for courier run 3 that Survivors may also fill by hauling |

### (Server) Automatic Harvesting

Farmers and Hunters keep your fields and pens running without you. They gather what's ready on their rounds, put it away in your chests, and set things up for the next harvest when you leave them the supplies.

**How to use:** place Farmers and Hunters near their fields and pens. Keep seedlings for your crops and trees in any chest inside the Farmer's range, and name a chest "Feed" for animal food.

- Farmers collect ripe crops and fell fully grown trees you planted
- Farmers keep a plant by using up its seedling or sapling from any chest in range: the harvest goes to your chests, the plant stays, one seedling is used
- With no matching seedling in range, the crop is harvested the normal way and the plant is gone
- A plant kept this way is left alone until the next dawn
- Hunters collect what their animals produce
- A "Feed" chest lets Hunters refill feeders and pet bowls
- Survivors work 7:00 to 22:00 and sleep 23:00 to 6:00
- Every harvest and seedling use is written to `CivilSupport-Farm.log` on the server

### (Server) Base Permissions

On a dedicated server, every base has its own Access list. The base's founder decides, player by player, who may open chests, use stations, build, expand the base, or change the list itself. Permissions can grant as well as take away, so a guest can be trusted in one base without being trusted everywhere.

**How to use:** open the Work Menu at the base's Notice Board and go to the Access page. Add a player, then tick what they may do.

- Five checks per player: Chests, Stations, Build, Expand, and Set permissions
- Whoever places a base's first altar is its founder
- Abandon Base gives up the founder's seat and keeps everything else in the base
- Alt + F5 at a base with no founder claims it
- Only the founder sets the base's main altar
- Chests are storage chests and rewards trunks; stations are crafting machines, Survivor crafting menus, crops, and tame animals
- Signs, doors, Water Dispensers, and showcases follow the Build check
- Notice Boards are open to everyone
- Moving a chest with Chest Mover needs both Chests and Build
- Anyone can look through a base's Work Menu; using it follows the checks
- Work order tiles and machine schedules need Stations
- Starting or calling back an Exploration or courier run needs Build
- The Altar Zone Chest needs Chests
- Crafting menus only count the chests you are allowed to use
- A repeating schedule or trip keeps running on the permission of the player who set it
- PVP is one more check per row, for arenas and team matches: inside that base, two players who both have a PVP check can hurt each other, and can't heal each other
- Players whose PVP comes from the same team can't hurt each other; spells, totems, and summons follow their owner's side
- The "Everyone else" row has a PVP check too, for players who are on no row of the list
- Players with a PVP check deal no damage to the base's objects or farm animals, so arenas stay intact; Survivors and pets are never hurt
- Hidden Base, at the bottom right of the Access page, takes the base's Flame Altars off the map for everyone who is not on its Access list; it does not block respawning
- The server knows who asked for a change from that player's own connection, never from where they stand
- Teams group players under a base's name and decide who may summon its Survivors
- The Team page's name field lists the teams you are already in, so a typo can't lock your team out

### (Client + Server) Work Menu

Open the Work Menu at a Notice Board to run your whole settlement from one place. Open any Survivor's crafting or any station, schedule machines, and send Survivors out exploring. Explorers really leave home, so you might run into them out in the world.

**How to use:** stand at a Notice Board and press Shift + E (LT + L3 on a controller).

- Work orders open any crafting menu straight from the board
- Profession pages list Survivors and every machine in range
- Machine schedules press +1 or +10 at the hours you pick
- Exploration sends Survivors to named places in regions whose Ancient Spire your world has unlocked
- Finds come back to your base's altar zone chest
- Explorations and courier runs can repeat daily
- Status tiles show who's out, where, and for how long
- Today's Schedule lists every planned hour on the board's clock
- When a scheduled hour starts something, every player gets one alert line for it
- The Summoning Staff highlights the stations and chests a Survivor serves

### (Client + Server) Improved Construction Hammer

The building hammer can place blocks you walk through or see through, and swap blocks without tearing them down first. Its projection reaches anywhere from 1 m to 64 m, and you can nudge it one block at a time. Every player keeps their own settings, and it all works on dedicated servers.

**How to use:** open the hammer's building panel with Tab, then press F6 for trim, Shift + F6 for the block style and Shift + F5 for Ghost. Hold Shift and left click to Fill, or right click to Replace. Turn on Refined Hammer Control on the Esc menu, then move the projection with ' ; [ ] - = or Q + the mouse wheel.

- Trim toggle turns block trim on or off
- Block style toggle switches between Solid, Ethereal, and Blank blocks; Ghost is a separate switch that works with any of them
- Blank blocks are invisible and passable, so you can place trim on its own
- Ghost blocks keep their look but you pass through them like air, and the hammer still aims at and removes them
- Fill packs the brush and returns replaced blocks to you
- Replace swaps only existing blocks; the new blocks are paid for the same way as Fill, and the old blocks come back to you
- Placement controls move the projection near, far, left, right, up, and down
- Shapes that snap to a surface stay on that surface however close you stand; a free-floating projection stays clear of the camera (1 m in Fly Mode)
- Ethereal blocks are the game's own blocks, drawn see-through
- Ethereal opacity is set on the Esc menu
- Water keeps its barrier look through Ethereal blocks
- Fly Mode height can follow the camera or stay where you set it (Esc menu)

### (Client) Water Dousing

Water Dousing shows how water flows around you, with arrows for direction and speed, waterfalls, and still water. Use it to find leaks and plan irrigation.

**How to use:** press F8 in a world. F9 locks the focus, Shift + F9 switches between you and your aim point, F10 switches arrows and plane, Shift + F10 tracks still water, and [ ] with or without Shift change the radius and height.

- Focus on the area around you or your aim point
- Lock the focus in place while you work
- Show flow as loose arrows or as a plane
- Track still water to find buried pools
- Change the scan's radius and height

## Settings

Almost everything is set on the Esc menu. The same values are kept in `CivilSupport.ini` beside the mod file, in two sections. Missing values are written with their defaults, so the file always shows them all.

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
| RelayExplorationLoot | 1: each base's Altar Zone Chest works as a Relay chest, so Exploration finds flow into the Relay network | 0 |
| RelayHaulRange | How far (10 to 200 m) the relay faeries carry items to the next chest | 50 |
| CourierSpeed | Meters a courier covers in 15 seconds (10 to 2500) | 100 |
| MaxAltars | How many Flame Altars a world may have in all (16 to 255) | 64 |
| AutoUpdate | Dedicated server only. 1: newer signed releases are downloaded and run from the next restart | 1 |

## Files the mod keeps

All of these sit beside `POWRPROF.dll` unless noted.

| File | What it is |
|---|---|
| `CivilSupport.ini` | your settings (above) |
| `CivilSupport-data.ini` | what the mod saves for itself; no need to open it |
| `CivilSupport-HaulingLabels.txt` | every hauling group and tag; the server's copy decides where Survivors haul |
| `CivilSupport-CustomTags.txt` | (server) the custom hauling tags players made in game, one per line |
| `CivilSupport-ExplorationLoot.txt` | what explorers can bring back; the server's copy counts |
| `CivilSupport-ItemTags.txt` | every item with its tags, written for reference |
| `CivilSupport-load.log` | how the mod started, step by step, kept even when loading fails; in `%LOCALAPPDATA%\CivilSupport\` when the game folder can't be written to |
| `CivilSupport.log`, `CivilSupport.prev.log` | this run's and the last run's log; a Bug Report sends these |
| `CivilSupport-Farm.log` | (server) every harvest and seedling use |
| `CivilSupport-StationKinds.txt` | (server) every kind of object with an inventory and whether it counts as a station |
| beside each world's save | build marks (Ghost / Ethereal / Blank blocks), the hauling roster, Access lists, and altar zones |

## Help

- **Nothing from the mod shows at all (no menu entries, no version line):** look for `CivilSupport-load.log` next to `POWRPROF.dll`, or in `%LOCALAPPDATA%\CivilSupport\` when the game folder can't be written to.
   - No such file anywhere: the game never ran the mod. Check that the file is named exactly `POWRPROF.dll` (not `POWRPROF (1).dll`), that it sits beside `enshrouded.exe`, and that your antivirus did not remove or block it. On Linux or Steam Deck (Proton), try the Steam launch option `WINEDLLOVERRIDES="powrprof=n,b" %command%`.
   - The file is there: post it (and `CivilSupport.log` if it exists) where you got the mod. Its last lines show how far loading got. Unless you turned Start-up Failure Report off, the game also tries to send it by itself. Other overlays or injectors can keep the mod's menus from showing; try once with them off.
- **Something looks wrong:** press Bug Report on the Esc menu and say what you did and what you saw.
- **A feature does nothing on a server:** check that the server runs Civil Support. Both versions show when you join, and Alt + F9 shows them again.
- **After a game update:** the mod may need a new release before it works again. Auto Update picks it up once it is published.
- **Hauling goes to the wrong chest:** look the item up in `CivilSupport-HaulingLabels.txt` and compare its groups with your chest names.
- **A chest name shows no color:** it isn't a hauling name. Check the words on the Esc menu's Item Tags page; a word shown white inside a colored name is being ignored.
