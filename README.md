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
Set a waypoint on the map and follow glowing posts along a walking route to it.
- **How:** place a map waypoint. Posts appear where the route turns, joined by a bright string, and move ahead as you walk.
- **Where it works:** single player, hosting and any server, including servers without Civil Support.
- **Distance:** the Spot Strings row on the Esc menu sets how near the waypoint must be before posts show (Off, 50, 100, 500, 1000, 5000 m, Any).
- **Color:** six colors on the Esc menu's Color Settings.
- **In the dark:** the string casts a faint light in its color on the ground and walls beside it, so the line can be seen at night.
- **Fast start:** a rough route over the land is worked out first, so the first posts show within a second; the exact footpath follows in 50 m pieces as you move.
- **Glider:** with a glider equipped, any way down counts as a route, and the posts lead you to the jump-off point.
- **No exact route:** when no footpath reaches the waypoint, the posts lead you as near as they can, and an alert says "No precise path available" when you are within 100 m of the route's end and again when you arrive there.

### (Client) Gem Slots in all Gear
Epic and Legendary armor, rings and offhands gain one gem slot at max level.
- **How:** socket a gem at the gem forge as you would for a weapon.
- **Effect:** gems in gear worn in the main slots act on every weapon you use.
- **Cosmetic slots:** with the server setting Cosmetic Gear Effects on, gear in the five cosmetic slots also gives its gems, stats and perks. It is off by default.
- **Where it works:** any server, including servers without Civil Support.

### (Client) Damage Type Reminders
Enemy health bars remember what works.
- **How:** hit an enemy with a damage type. Once your character has found it out, that kind of enemy shows the type's icon beside its level.
- **Marks:** green up = weak to it, yellow down = resists it, red = immune. Types that do normal damage show nothing.
- **Bosses:** the boss health bar shows the same icons in a row under the boss's name.
- **Survivor Voices:** how often survivors make their voice sounds: Often (also while they spend time together), Normal (as the game does) or Never (Esc menu). Each sound differs a little in pitch.
- **Defender Health Bars:** survivors set to defend show a green health bar for the whole raid, or only in combat (Esc menu). Survivors not set to defend show none.
- **Show Health Bars:** this Esc menu row (Off, or 10 m to 100 m) shows the health bar, level and known icons of creatures within that distance before a fight starts. Once combat begins, the game's own rules take over.
- **Immune:** a hit the enemy is immune to reveals every damage type that kind of enemy is immune to.
- **Where it works:** any server, including servers without Civil Support.

### (Client) Screen Colors
Tune the colors of the whole game, with filters for colorblindness.
- **How:** the Color Settings tab of the Esc menu.
- **Rows:** Saturation, Brightness, Contrast and Warm Tint change the whole picture.
- **Color Filter:** Protanopia, Deuteranopia, Tritanopia or Grayscale; Filter Intensity sets how strongly it is applied.
- **Menus too:** your colors also apply on the main menu and loading screens.
- **Map Saturation:** with the map open, [ and ] (D-pad Left / Right) or a click on the arrows beside the value change the map's own saturation.
- **Where it works:** any server, including servers without Civil Support.

### (Client) Player Light
A light around your character that shines in all directions. Only you see it.
- **How:** Alt + L, or the Player Light row on the Esc menu. Off by default.
- **Rows:** Player Light Range (5 to 50 m) and Player Light Brightness (100% is as bright as the Miner Helmet).
- **In menus:** the light turns off while a menu is open.
- **Where it works:** any server, including servers without Civil Support.

### (Client) Game Progress Panel
Hide the game's progress panel.
- **How:** the Game Progress Panel row on the Esc menu, On or Off.

### (Server) Bench Sleep
Sit on a bench by day to pass the day, the way beds pass the night. Nothing to set up.

### (Server) Survivor Routines
Survivors look busy.
- **At work:** a Survivor whose machine is crafting goes to it, works at it, and walks to a chest and back.
- **Free time:** with nothing crafting, a Survivor walks to a well, painting, statue or collectible, or visits another Survivor, more often a friend. Nobody is visited twice before everyone else had a turn. Friendships grow between Survivors placed near each other.
- **Together:** Survivors with free time sit down on benches and chairs, often beside a friend, and meet for meals: lunch at 10:00, dinner at 16:00 and supper at 21:00.
- **Talk:** friends who stand or sit together talk. What they say shows over their heads when you are near.
- **Gestures:** Survivors wave, cheer, dance and point while they are together. A Defender at home or a Survivor on an Assault who is not fighting salutes when you come close.
- **Their own space:** a Sparkworks Trigger Area set to Survivor or Human is where Survivors like to spend their free time, and its table is where they like to eat.
- **Doors:** Survivors open and walk through doors on their way.
- **Turn off:** Survivor Routines on the Esc menu's Server Settings. Looks only; hauling is unchanged.

### (Server) Warmth Levels
Frost Resistance from furniture, equipment and consumables adds to your comfort level. Nothing to set up.

### (Server) CS Status Effects
New buffs that reward how you spend your time. They show with your other buffs and on the character page.
- **Enlightened:** 2 in-game hours out of shelter adds your level to Mana Regeneration
- **Focused:** 2 in-game hours Sheltered adds your level to Stamina Regeneration
- **Annoyed:** 2 in-game hours Enshrouded adds 10% to all damage you deal
- **Serene:** 2 in-game hours sitting adds your warmth level to Health Regeneration
- **Camaraderie:** +1 to every base stat for each other player within 30 m of you
- **Defender:** +1% maximum Health, Mana and Stamina for each Survivor at the base with you. Survivors away on explorations don't count
- The first four stay at 10 minutes while their cause lasts, then count down. Camaraderie and Defender last only while their cause does
- Time you pass on a bench or in a bed counts, so resting earns them sooner
- **Turn off:** CS Status Effects on the Esc menu's Server Settings.

### (Server) Sparkworks Filters
More choices for "Triggered by" on Sparkworks parts.
- **Player:** players only (no longer catches Survivors).
- **Survivor:** Survivors only.
- **Human:** players and Survivors.
- **Item Key:** the area is on while the players and chests inside it hold enough of an item. Set Item (an item or a hauling tag), Quantity, and if you like a Name in the area's own settings; matches show beside the panel as you type. One area can ask for up to 6 different items: "+" adds a tab, "-" removes the one shown, and the area is on only when every item is there. A chest counts when any part of it is inside the area. The items are not used up. Works in single player, hosted worlds and on dedicated servers.

Also for Sparkworks:
- **Time of Day:** a new node under Time Nodes in the graph editor. It is on between the two times you set, by the in-game clock.
- **Trigger Area size:** each side goes up to 64 m when you type the number; the sliders keep the game's 0.5 to 8 m. The placement preview is only 0.5 m and passes areas already placed, so areas can stand right next to each other.
- **Type numbers:** click the number of a slider or of a timer in a Sparkworks panel, type a value and press Enter. Esc leaves it as it was. A value outside the allowed range goes to the nearest one. The sliders still work. Typing needs the mod only on your side; a server without it may refuse a Trigger Area larger than 8 m.

### (Client + Server) Bigger Chest Stacks

Chests hold more in one slot than your backpack does.

- **Keys:** a chest slot holds 500 gold, silver or bronze keys.
- **Chests:** a chest slot holds 20 chests of the same kind.
- **Terrain materials:** 5000 of the same kind (dirt, clay, sand, stone and the like).
- **Stations, animals and other single items:** 5 of the same kind to a slot. Weapons, armor, tools and gems stay single.
- **Everything else that stacks:** ten times its normal stack size, for every item that normally stacks to less than 1000.
- **Before you remove the mod or go back to an older version:** spread big stacks out first. Without this version the game cuts every stack to its normal size and deletes the rest.

### (Client + Server) Item Naming
Give a stack of items its own name.
- **How:** open an item's menu and pick Rename, right above Delete. It also works in the Network window. You need the Build check in that base.
- **Stacks:** a named stack only joins stacks with the same item and the same name. Sort, Quick Stack and Survivors leave named stacks alone.
- **Keys:** the Item Key trigger in Sparkworks can ask for an item by its name, so one named item can open one door.
- **Travel:** your character's names come with you into any world with Civil Support, and survive logging out or a crash. The newest name you gave always wins over one an older visit left on a server.
- **Without the mod:** servers without Civil Support can't rename, but your game remembers names on the stacks you carry.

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
- **Version alerts:** your game tells you when the server you joined runs no Civil Support, and when your Enshrouded is too old for some features.
- **Colors:** one for each kind, on the Esc menu.

### (Client + Server) Auto Update
The mod keeps itself current.
- **Your game:** checks for a newer release when it starts and every hour, and also takes the server's version when you join a server that runs a newer one. The new version runs the next time you start the game.
- **A dedicated server:** checks a minute after it starts and then every 10 minutes. The new version runs from the next restart.
- **With the Kiln mod loader:** the mod does not update itself, because Kiln stops a mod whose files changed. Your game tells you when a newer version is out, and you update it through Kiln.
- **Turn off:** the Auto Update row on the Esc menu; `AutoUpdate=0` under `[Server]` in `CivilSupport.ini` for a dedicated server.

### (Client) Bug Report
Tell the mod's maker what went wrong, and read the answer in game.
- **Send a report:** Esc menu > Bug Report, describe what happened, press Send. Your note, your Civil Support logs and settings, and your game account number go privately to the mod's maker. Nothing is sent unless you press Send.
- **Read a reply:** an alert tells you one arrived; it shows in the Replies box on the same page. `To: Reporter` is only for you, `To: All` is for everyone in that world.
- **Answer a reply:** click Reply on it, type, press Send Reply. Only the mod's maker gets it.
- **If the mod's menus never appear:** the game sends one report by itself so the cause can be found. Turn that off with `Start-up Failure Report=0` under `[Client]` in `CivilSupport.ini`.


## Big Features

### (Client + Server) Unlimiter

Build more Flame Altars and Water Dispensers than the game allows, and let every base name itself.

1. Raising the limit
   - Put @ in front of an altar's or Water Dispenser's name: each one raises your limit by one
   - The map and progress panels show the current count and the raised limit
   - The world's total is capped by the server's Max Altars setting (64 by default, up to 128)
2. A base and its main altar
   - A single base is made of every altar whose areas touch
   - Each base has one main altar; when its name starts with %, the text after it is the base's name
   - A base doesn't need a % altar: without one, the base takes the name of the altar renamed last
   - A base always has a name: one with no named altar at all gets a region name on its main altar
   - Every other altar placed within the base gains the main name and starts with @. This describes the automatic naming system; player-changed altar names are not messed with. 
   - The % and @ are hidden in the game's labels, except while you rename
   - To move the main altar, open another altar's menu and press Alt + F5
   - When added to a world that already has bases, existing bases will have no owner. Open an altar's menu in your base and press Alt + F5 to adopt the base: you become its founder, which unlocks its Access page in the notice board 'Work Menu'.
3. Names
   - A new base's first altar is named after the land it stands on, like %Frigid Cliffs
   - Altars added later take the base's name, like @Frigid Cliffs, whether or not the base has a % altar
   - A name you give an altar is kept; only the % or @ in front may change
   - Start a name with % to make it the base's name (when the base has none)
4. The Altar Zone Chest
   - A small chest on the main altar's corner that holds what your explorers bring back
   - It only gives items: you can take from it, not put into it
   - It can't be picked up or moved; Alt + F5 moves it with the main altar
   - A new base's chest starts with a free Notice Board, a Camp Bed and a Rustic Bench
   - Zone Chest Size (Full / Mini / Off) sets how each player sees it, without impacting how it operates
5. When bases change
   - Two bases joining: the larger keeps its name and chest, and the smaller one's items move over
   - A base splitting: the larger piece keeps the name; the other gets a new main altar and name
   - Main altar removed: another altar of the base takes over, chest included
   - Last altar removed: the chest's items go to the Abandoned Zone Chests list, which a Courier 1 exploration can collect
6. Altars on the map
   - A base with a % altar shows only that altar on the map to players who are not on its Access list
   - A base with no % altar shows all of its altars
   - Click an altar on the map and choose Deactivate to remove it from afar: the base's founder and the server's Admins can

### (Client + Server) Subregions

The world is split into 16 subregions. Every base in one subregion shares their magic chest crafting inventory, so you can build many bases without having to carry loads of materials.

1. Seeing the borders
   - On the map: press K (D-pad Down) to show or hide them
   - In the world: take out the Construction Hammer; borders show as bright blue lines
   - "Entering Region - Subregion" shows when you cross one

   ![Civil Support subregions](https://github.com/Naptimeshadows/CivilSupportPush/releases/download/v1.0.2.1.1.8/CivilSupport-Subregions-map.png)

2. Which subregion a base is in
   - Connected altars stay together and are assigned to the subregion their base has more space in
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
   - A spell's name with N for its level takes every level of it: "Mana Drain N" takes Mana Drain I to VIII
   - "Eternal" takes eternal spells and arrows
   - Type tags in your own language; tags, rarities, Relay and Courier show to each player in their own language, whatever language they were typed in
   - A word that is no tag is ignored and shows white, so your own words can sit in a name: "Naptime / Trophies" still takes trophies
   - Groups only steer automatic moving; you can still put anything in a chest by hand
2. Modifiers go in front of a group and change what the chest does with it
   - `*` this chest takes only that group
   - `=` only items the chest already holds
   - `$` those items are salvaged automatically
   - `^` those items are deleted automatically
   - `#` keeps those items out: "Equipment / #Helmets" takes all equipment except helmets
   - Only `#` words linked with & take everything that is none of them: "#Legendary & #Level 45" takes every item that is neither legendary nor level 45 or higher, wood and food too. Be careful with `^` in front; "^Gear & #Legendary & #Level 45" deletes gear only
   - A modifier touches its group: "#Helmets", not "# Helmets"
   - A chest named only with # groups takes anything else from workstations, and nothing from Relay chests
   - Marked chests are filled first, nearest first: * then = then $ then ^, then plain chests by best match
3. Separators join groups
   - ` / ` is OR: "Food / Seeds" takes food or seeds
   - ` & ` is AND: "Ore & Epic" takes only epic ores
   - Inside an & link, # removes only its own piece: "$Equipment & #Legendary" salvages equipment that is not legendary
   - `( )` around alternatives links each of them: "$Common & ( Weapon / Helmet )" works the same as "$Common & Weapon / $Common & Helmet"
   - A modifier in front of a bracket applies to everything inside: "=( Helmet / Boots )" works the same as "=Helmet / =Boots"
   - One level of brackets only: no brackets inside brackets
   - Every separator needs a space on either side; spacing is fixed for you: "Crop/Plant" becomes "Crop / Plant"
   - A name that still isn't a hauling name gets you an alert that says why
4. Relay Groups pass items from chest to chest
   - Numbers 1-10: a Relay chest sends its items to a Relay chest with a bigger number
   - Relay 10 sends its items out to your named chests
   - A Relay chest with a group keeps that group: "Furniture / Relay 1" sends out everything except furniture
5. Courier Groups let Survivors carry items between bases through Exploration
   - Numbers 1-20 let you plan separate routes
   - Courier chests are left alone by hauling unless you add h before the number ("Courier h3")
   - A base with a name is a Courier stop
6. Random Groups make a chest's modifiers work by chance
   - "Random 60" takes every item, and the modifier in front of it works 60% of the time ("Random" alone is 50)
   - `^` and `$` are rolled for each item: "^Random 60" deletes about 60% of what arrives and keeps the rest
   - `*`, `=` and `#` are rolled when an item goes in; once the roll hits, they stay on for the rest of the in-game day
   - Each chest has its own roll, and Quick Stack follows it
   - Random can't be part of a custom tag
7. Custom Tags are groups you make yourself, on Esc > Item Tags > Custom Tags
   - Press New, type a name, and press Set; then type a tag or an item's name and press Add
   - A list of matches shows as you type; click one to add it
   - A chest named with a custom tag takes everything inside that tag, before any other group
   - Click a row to open it: Set renames it, a click on an entry removes it, Delete (two clicks) removes the tag
   - The whole server shares one list, and anyone can change it
   - Typing needs a keyboard; a controller can read the page
8. Survivor Chest Filtering switches a Survivor between any, magic, or non-magic chests
9. A red ! over a Survivor's head shows when they start hauling
**When Survivors haul:** when a machine finishes a recipe, a crop ripens, an animal has new produce, or a Relay chest gets new items, the matching Survivors within 50 m come. Everyone also makes a round at dawn and dusk.

**Who answers a machine:** the Survivor who can reach the best-matching chest, so the same goods keep going to the same place. Between equally good chests, one that already has a stack of the item comes first, then the one nearest the machine. A machine keeps what its recipe still needs.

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
| $Equipment & #Legendary | equipment that is not legendary, salvaged |
| Ore & Epic | epic ores only |
| Naptime / Trophies | trophies; "Naptime" is just your own word |
| Bad Guy Loot | whatever you put inside your custom tag "Bad Guy Loot" |
| ^Random 60 | everything; about 60% of what arrives is deleted |
| Relay 1 | a drop-off chest: its items move on to a higher Relay chest |
| Furniture / Relay 1 | keeps furniture, sends everything else on |
| Courier h3 | cargo for courier run 3 that Survivors may also fill by hauling |

### (Server) Automatic Harvesting

Farmers and Hunters keep your fields and pens running without you.

1. Farmers
   - Collect ripe crops and fell fully grown trees you planted, and put the harvest in your chests
   - Replant for you: keep seedlings or saplings in any chest inside the Farmer's range; one is used and the plant stays
   - With no matching seedling in range, ripe crops and grown trees stay in place; the harvest goes on at a later round once a seedling is there
   - Tick Seedless Harvest on the Access page (off by default) to have that base's Farmers take them anyway - the plant is then gone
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
   - A chest with "Public" in its name is open to everyone, for opening and for crafting, even without the Chests check
   - A chest with "Private" in its name is for the base's founder and the server's Admins only, even for players with the Chests check
   - Public and Private don't change which items a chest takes; if a name has both, Private wins
2. What needs which check
   - Moving a chest with Chest Mover: Chests and Build
   - Work order tiles: Stations
   - Machine schedules: Stations and Chests
   - Starting or calling back an Exploration or courier run: Build
   - Crafting menus only count the chests you are allowed to use
3. The founder
   - Whoever places a base's first altar is its founder
   - Only the founder sets the base's main altar
   - Abandon Base gives up the founder's seat and keeps everything else; the server's Admins can do this on any base
   - Alt + F5 at a base with no founder claims it
4. PVP
   - Tick PVP on a row: inside that base, two players who both have the PVP check can hurt each other and can't heal each other (PvP Healing on the Dungeon page changes that)
   - Players whose PVP comes from the same team can't hurt each other
   - The base's objects and farm animals are safe unless PvP Destruction is on for that altar; Survivors and pets are never hurt
5. Share Ammo
   - Tick Share Ammo on a row: those players shoot and cast straight from the base's magic chests, from anywhere in the world. Nothing goes into the backpack
   - Shared arrows and spells show up in the game's own quick pick with the chests' count; ammo you carry is used first
   - Consumable arrows and spells only: Eternal ones are not shared
   - Off by default for everyone. The founder and Admins need their own check too, since it spends the base's supplies
   - Without the Chests check, a player can only use what lies in "Public" chests; "Private" chests only serve the founder and Admins
6. Hidden Base
   - Tick Hidden Base at the bottom right of the Access page
   - The base's Flame Altars leave the map for everyone who is not on the list, and those players can't respawn there
   - The game no longer hands a hidden base's altar to a new player who appears nearby: they keep their own spawn
   - Those players also get no "Entering" alert and see no base border with the Construction Hammer out
7. Teams
   - A team groups players under a base's name, on the Team page
   - A team decides who may summon the base's Survivors
   - To put a whole team on a base's Access list, pick it in the Access page's Player Lookup: teams are listed first
8. Zone Chest Relay
   - Tick Zone Chest Relay on the Access page: that base's Altar Zone Chest works as a Relay chest (off for a new base)
   - Exploration finds and raid spoils then flow on into the base's Relay chests
9. Battleground
   - Set Battleground on the Access page: Off, or a heat level from 30% to 100%
   - Every unlocked region counts at least that much heat against this base (see Exploration Heat and Raids)
   - Waves wear it down during a raid; it is back at its full value when the raid ends
10. Relay Faeries
   - Tick Relay Faeries on the Access page (on for a new base): the base's Relay chests move their items on by themselves, with no villager needed, by day, by night and during raids
   - With it on, the base's villagers unload every machine, and its Relay chests no longer call them
   - Bases that existed before this check keep what the server's old setting gave them
11. Seedless Harvest
   - Off by default: the base's Farmers only take a ripe crop or a grown tree when a matching seedling is in range to keep the plant
   - Ticked: they harvest and fell without one, and the plant is gone
   - Fruit is picked either way, since the tree stays
12. Dungeon page
   - Turn a build into a dungeon, one altar area at a time: the Dungeon button on the Notice Board lists the base's Flame Altars by their coordinates (needs the Build check)
   - No Teleporting: nobody can teleport out from inside the area; teleporting in still works, and the founder and Admins always may
   - Shroud: the area fills with mist and drains Shroud time like the real Shroud, fading in and out when you switch it. Water looks clear of it
   - Safeguard Furniture: blocks, terrain, and placed furniture in the area take no damage, whoever hits them (the hammer still removes them)
   - PvP Healing: players who both have the PVP check can heal each other there
   - PvP Destruction: players with the PVP check can destroy furniture and farm animals there
   - No Gem Forge Refill: Gem Forges in the area don't refill Shroud time
   - Where two areas overlap, a check that is on wins
   - PvP and Can't Teleport show as debuffs while they apply to you

### (Client + Server) Work Menu

Run your whole settlement from a Notice Board.

**How to use:** stand at a Notice Board and press Shift + E (LT + L3 on a controller).

1. Work orders
   - Open any Survivor's crafting menu or any station straight from the board
   - Profession pages list the Survivors and every machine in range
2. Machine schedules
   - Pick the hours at which a machine's +1 or +10 is pressed for you
   - A day calendar beside the board's first page shows the whole day from midnight to midnight, with a line at the current time
   - Select an entry in it to turn it red, then select it again to cancel it. An exploration or courier entry stops repeating; a machine loses only that hour
   - On a controller, press left from the board's first page to reach the calendar
3. Exploration
   - Send Survivors to named places in regions whose Ancient Spire your world has unlocked
   - They really leave home, and their finds come back to your base's Altar Zone Chest
   - Explorations and courier runs can repeat daily
   - Status tiles show who is out, where, and for how long; the mouse wheel scrolls through them
4. Network
   - The Network button opens one window with everything in the magic chests of the board's crafting network
   - It lists the bases of the board's subregion where you hold the Chests check; the Bases button picks which ones count
   - Take items with the game's own inventory clicks: a stack, a split amount, or straight to the action bar
   - Your backpack and action bar show beside it: deposit a stack, a split amount, or every stack the network already holds (R)
   - Drag stacks to move them around your backpack and action bar, take them from the network, or deposit them
   - Right click an item for its menu
   - Deposits go to the chests your hauling names choose; locked slots are never deposited, but you can drag their stacks to another slot
   - Search, sort by name or amount, and Refill tops up the stacks you carry
5. Alerts
   - When a scheduled hour starts something, every player gets one alert line for it
6. The Summoning Staff highlights the stations and chests a Survivor serves
7. Assault
   - Open the Assault map from the board's first page and pick any place on it, then set the rally point and choose the Survivors who go
   - They fight the enemies the game keeps there, also while no player is near. When nobody comes, they leave the rally point by themselves after one in-game hour; every player gets an hourly alert for a place that needs rescue
   - They return home at 23:30. Each Survivor sent adds 5% Heat to the region
   - The map takes the mouse, the keys and the controller as the game's own map does
8. The ??? tile
   - Say what this tile should become, and vote for the ideas of others
   - A second field takes the context of your idea
9. Relationships
   - Pick any Survivor to see their friendship with every other Survivor
   - See who they meet the most, the meal they have eaten the most, their favorite spot, and more, counted from what they really did since 1.0.8.29.1.1
   - Named cats and dogs are in the list too, and Survivors visit them
   - Players have friendships with Survivors too. They grow every in-game hour, faster the closer you are to where a Survivor was placed
   - Online Asks: write what you would like to see your Survivors do, and back the asks of others
10. Thank-you gifts
   - Each day, each Survivor has a 20% chance to have something for their friends from a random hour on. The game's quest mark shows over their head
   - Talk to them and pick "A Small Thank-You". The gift waits until you claim it, and each Survivor holds one at a time for every player
   - Gifts fit their profession (Farmers: soil and food) and grow with your friendship. Villagers give food and crafting materials, or gifts of every profession with Villagers All Professions on

### (Server) Exploration Heat and Raids

Exploring a region stirs it up. Enough heat, and that region's enemies follow your Survivors home at night.

**How to use:** Allow Exploration Heat is on by default (Esc menu, Server Settings). The region list on the Exploration page shows each region's heat against your base.

1. Heat
   - A finished exploration adds 1% heat for every 5 minutes it lasted, to its Survivor's base
   - Every region loses 5% at dawn
   - Each altar and each assigned Survivor in a base raises the heat used against it by 10%
   - Each player in the world after the first raises it by another 50%
2. Raids
   - At sundown every region rolls its heat as the chance to send a wave at the base
   - Each wave that shows up takes 20% off that region's heat; the region rolls again until a roll fails
   - Waves are made of one faction's own enemy groups, sized by the heat; a boss can join
   - Raid level: 90% of the highest player level at the base plus the number of players there when the raid starts; it stays the same for the whole raid
   - Later waves sneak in: half of them appear inside the base
3. During a raid
   - Alerts name the base and the regions attacking it, and the map shows a red figure for each raider
   - Raid or not, the map also shows a red figure for every hostile enemy inside a base's area while a player is near that base
   - Raiders can't change terrain, blocks or placed furniture, and tamed animals in the base can't be hurt
   - The same protection covers the 64 m around the base while the raid lasts
   - Your own weapon, spell and blast hits don't damage the base either while it is under attack; the hammer still places and removes
   - Raiders can't be looted; spoils for each finished wave go to the base's Altar Zone Chest
   - A creature that a raider makes (a Queen's critters, summoned wisps) is a raider too: it leaves with the raid and gives no spoils
   - Adversarial: players inside the base below the raid's level get more damage on each hit, less damage from each hit, and health, mana and stamina regeneration. The bigger the level gap, the bigger the help; more altars and assigned Survivors raise the damage values
   - With Raid Cancels at Dawn on (the default), every raid ends at sunrise
   - Notice Boards with no name show "Under siege" and the enemies left; a board you named is left alone
   - Emergency: Alt+F3 ends the attack at once. Every raider is removed, no more waves come, and there are no spoils (single player and hosting: every raid; joined to a server: the base you stand in)
4. Peaceful bases and chosen battlegrounds
   - Battleground (Access page) gives one base a heat level of its own in every unlocked region
   - Raid Times (Access page): pick hours of the day at which the base gets an extra raid check, like the one at sundown
   - With Allow Exploration Heat off, only Battleground counts: raids come to the bases you chose, and every other base stays peaceful

### (Client + Server) Defenders

Your Survivors stand up for their home. When a raid hits, they fight beside you in their own style.

**How to use:** open the Defenders page from the Notice Board's first page. Click a Survivor to give them gear. Ctrl+click an item on a tile to take it back.

1. Night Fighters
   - Survivors get up at night to fight raids, and see off stray monsters by day
   - They still need 8 hours of sleep. When a raid ends they stay where they are for another 15 in-game minutes, then go to bed, so a long night means a late morning, and their schedules and explorations wait until they wake
   - Only Survivors with Combatant checked on their tile fight. Nobody is checked until you check them
2. Gear
   - Weapon, offhand, two rings, a potion slot and five armor pieces, taken from your backpack
   - Each Survivor has a style that suits them and only takes weapons that fit it: sword, axe or mace with a shield, two-handed weapons, a bow, a staff, or daggers with a wand in the other hand
   - Everyone starts with plain gear. Better gear, and your Flame's level, make them stronger
   - Oswald, Cade and Balthazar carry the weapon you give them outside a fight too, in place of their own hammer, saw or staff
   - Worn armor shows on the Survivor, except the helmet. All Survivors show it, the ones with a one-piece look too
   - Changing gear needs the Build check
3. Temperament
   - The slider on each Survivor's tile and gear page: Aggressive, Defensive or Supportive
   - Whatever the setting, they go out to meet the raiders
   - With no enemy within 64 m they spread out and search. Whoever finds one calls the others, and those free and closest go to help
   - They take the stairs, ladders and scaffolds to an enemy on another floor, and blink a few meters when they are stuck
   - They pick up health and armor orbs
   - Their health bars show for the whole raid, or only in combat (Defender Health Bars on the Esc menu)
   - Aggressive Survivors attack
   - Defensive Survivors taunt enemies away from others, weaken them with their hits and keep their distance between attacks
   - Supportive Survivors run to friends who need healing or a buff, and fight in between. Their hits mark an enemy for 15 seconds: it takes +0.5 damage from every type it is not immune to. They move on from marked enemies to the next one in reach
   - Supportive Survivors use the item in their potion slot on other Survivors and players next to them
4. Arrows and spells
   - They use their own ammo first, then the base's Share Ammo when it is on, never from Private chests. With neither, they still have a plain shot
   - Staff users with healing spells heal their friends
   - Spells and arrows are the real ones you give them, with their own effects
   - Every Survivor has moves of their own, and resists or fears some damage types, by who they are
5. When one falls
   - They stay down where they fell. Any healing gets them back on their feet: a spell, or a Supportive Survivor's item
6. Survivors Fight Players
   - A check for each altar on the Dungeon page, off by default: Survivors who live there fight players who have the PvP check until the area is empty

### (Client + Server) Improved Construction Hammer

Place blocks you can walk through or see through, swap blocks without tearing them down, and move the hammer's projection freely.

**How to use:** open the hammer's building panel with Tab.

1. Block looks (on the panel)
   - F5: trim on or off
   - Shift + F6: Solid, Ethereal (see-through) or Blank (invisible, so trim can stand on its own)
   - F6: Ghost; the block keeps its look but you walk through it
   - Shift + F5: Mask (All, Entity or Off); see below
   - Ethereal opacity is set on the Esc menu
2. Fill and Replace
   - Fill (hold Shift + left click): packs the brush, and blocks it replaces come back to you
   - Replace (hold Shift + right click): swaps only blocks that are already there; the old blocks come back to you
3. Moving the projection
   - Turn on Refined Hammer Control on the Esc menu
   - ' and ; move it nearer and farther (1 m to 64 m); [ ] left and right; - = up and down
   - Q + the mouse wheel also moves it
   - The game's snapping to nearby blocks starts from the moved spot
4. Fly Mode
   - Height can follow the camera or stay where you set it (Esc menu)
5. Complex Blocks (single faces of a block or terrain)
   - Turn on Place Complex Blocks on the Esc menu; the server needs Enable Complex Blocks (on by default)
   - Hold Y and press the arrow keys (north, south, east, west), Ctrl (top) or Space (bottom): the faces you can walk in through
   - Hold G and press the same keys: each press steps that face through Solid (gold), Ethereal (teal) and Blank (white)
   - Hold T and press the same keys: each press steps that face through Mask All (gold), Entity (teal) and Off (white)
   - The hammer lines show your Y, T and G keys and the six faces in their colors
   - You can always walk back out of a block you are inside
   - Your face choices stay until you leave the world or teleport
   - Controller: hold LB + RB + RT (walk-through), LB + RB + LT (drawn) or LB + RB (Mask), then the D-pad, R3 (top) or A (bottom)
6. Mask (hide what is behind a block)
   - Works on Ethereal and Blank blocks and faces: look through one with Mask on, and what is behind it is not drawn. Solid faces hide nothing extra
   - All hides placed blocks, trim, objects, creatures, Survivors and players, near and far. Entity hides the same but leaves blocks and trim visible
   - Terrain, water, plants and the world's own buildings always stay visible
   - Sun shadows of hidden things disappear too; shadows from lamps and fires stay
   - Hidden things are still there: they block your way, and enemies can still hurt you
   - Only players with the mod see the effect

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
   - Water sources and drains within 512 m: a ring with chevrons rising from it is a source, sinking into it a drain
   - \\ (backslash): level changes. Water within 128 m that has risen since you turned it on is marked with floating green orbs, water that has dropped with orange ones. Each orb bobs between the old and the new level. Use it to find slow leaks
4. Turn a source off or on: point at its ring and press Shift + \\
   - In a base, only players with Build can do it. It stays off after a restart. Up to 64 per world
   - Lakes and purely visual water cannot be turned off
   - On a server, sources, drains and the off switch need Civil Support on the server too

## Settings

Almost everything is set on the Esc menu, on the tabs along its top: Item Tags, Set Key Binds, Color Settings, Client Settings, Server Settings and Civil Support Bug Report. The menu opens on the tab you used last. The same values are kept in `CivilSupport.ini` beside the mod file.

**[Client]: your own game**

| Setting | Values | Default |
|---|---|---|
| White Dot Reticle | 1 shown / 0 hidden | 1 |
| Clock | 1 / 0 | 1 |
| Aim Distance | 1 / 0 | 1 |
| NPC Alert Icon (the red ! over a hauling Survivor) | 1 / 0 | 1 |
| Ethereal Block Opacity | 5 to 100 (%) | 80 |
| Place Complex Blocks | 1 / 0 | 0 |
| Auto Update | 1 / 0 | 1 |
| Start-up Failure Report (file only, not on the Esc menu) | 1 / 0 | 1 |
| Sign Text Range | 3 to 100 (m) | 9 |
| Sign Text Max Size | 12 to 120 | 36 |
| Error Alerts Colour | #RRGGBB | #FF752A |
| World Alerts Colour | #RRGGBB | #FFD670 |
| Hauling Colour, one per top group | #RRGGBB | a color per group |
| Hauling Colour for Custom Tags | #RRGGBB | #C8F0FF |
| Spot Strings | Off, 50 m, 100 m, 500 m, 1000 m, 5000 m, Any | 1000 m |
| Spot Strings Color | one of six colors | Blue |
| Game Progress Panel | 1 / 0 | 1 |
| Player Light | 1 / 0 | 0 |
| Player Light Range | 5 to 50 (m) | 20 |
| Player Light Brightness | 10 to 300 (%) | 100 |
| Survivor Combat Look | 1 / 0 | 1 |
| Survivor Voices | Often, Normal, Never | Normal |
| Defender Health Bars | Always in Raids, Only in Combat | Always in Raids |
| Show Health Bars | Off, 10 m to 100 m in steps of 10 | Off |
| Saturation | 0 to 200 (%) | 100 |
| Brightness | 50 to 150 (%) | 100 |
| Contrast | 50 to 150 (%) | 100 |
| Warm Tint | 0 to 100 (%) | 0 |
| Color Filter | Off, Protanopia, Deuteranopia, Tritanopia, Grayscale | Off |
| Filter Intensity | 0 to 100 (%) | 100 |
| Map Saturation | 0 to 200 (%) | 100 |

**[Server]: where the world runs** (your game in singleplayer or hosting; the dedicated server's own file otherwise)

| Setting | What it does | Default |
|---|---|---|
| VillagersAllProfessions | 0: villagers (citizens, Bards, Trader, Barber) haul Relay chests only. 1: they also unload every machine, crop, tree and animal | 0 |
| RelayPings | 1: a Relay chest that gets new items calls the villagers within 50 m | 1 |
| RelayFae | Older setting: the starting value of Relay Faeries for a base that existed before the Access page had the check | 0 |
| RelayExplorationLoot | Older setting: the starting value of Zone Chest Relay for a base that never set it on its Access page | 0 |
| RelayHaulRange | How far (10 to 200 m) the relay faeries carry items to the next chest | 50 |
| CourierSpeed | Meters a courier covers in 15 seconds (10 to 2500) | 100 |
| MaxAltars | How many Flame Altars a world may have in all (16 to 128, in steps of 4 on the Esc menu) | 64 |
| ExplorationHeat | 1: explorations add heat to their region, and heat brings raids. 0: only a base's Battleground value counts | 1 |
| DaytimeRaids | 1: a raid with enough heat keeps sending waves after dawn | 0 |
| RaidCancelsAtDawn | 1: every raid ends at sunrise, with spoils for what was killed | 1 |
| RaidDestruction | 1: raids damage terrain, blocks and furniture as the plain game would | 0 |
| SafeguardFurniture | What an altar starts with until its own Safeguard Furniture check is set on the Dungeon page. 1: blocks, terrain, and placed furniture take no damage | 0 |
| HealPvpEnemies | The same for PvP Healing. 1: players who both have the PVP check can heal each other | 0 |
| PvpDestruction | The same for PvP Destruction. 1: players with the PvP check can damage blocks, terrain, furniture, and farm animals (Safeguard Furniture still protects all but animals) | 0 |
| StatusEffects | 1: players get the mod's status effects (Enlightened, Focused, Annoyed, Serene, Camaraderie, Defender) | 1 |
| CosmeticGearEffects | 1: gear worn in the five cosmetic slots also gives its gems, stats and perks | 0 |
| SaveRaids (file only) | 1: a running raid is kept across a server restart | 1 |
| FellRaiding | 1: each region's Fell groups can raid too | 0 |
| SurvivorRoutines | 1: Survivors work at crafting machines and visit friends | 1 |
| EnableComplexBlocks | 1: players who turned on Place Complex Blocks can give blocks walk-through and drawn faces. 0: nobody can place them here; the ones already placed keep working | 1 |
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
- **A feature does nothing on a server:** check that the server runs Civil Support. Both versions show when you join, and Alt + F9 shows them again. "Server runs no Civil Support" appears about 45 seconds after you join a server without it.
- **"Enshrouded is out of date":** your game is older than the one the mod is made for, so some features are off. Update Enshrouded.
- **After a game update:** the mod finds its way around the new game by itself in most cases. If a feature stops working, send a Bug Report; Auto Update picks up the fix once it is published.
- **Hauling goes to the wrong chest:** look the item up on the Esc menu's Item Tags page and compare its groups with your chest names.
- **A chest name shows no color:** it isn't a hauling name. A word shown white inside a colored name is being ignored.
