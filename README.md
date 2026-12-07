# Civil Support for Enshrouded

Quality-of-life and settlement features for Enshrouded. One file (`POWRPROF.dll`) works for the game and the server.

(Client) runs on your own game. (Server) runs wherever the world is hosted: your game in singleplayer, or the dedicated server.

## Small Features

**(Server) Chest Mover:** Hold E on a chest that still has items in it to pick it up. Set it down anywhere, and everything inside comes along.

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

**(Client) Spot Strings:** Drop see-through posts as you explore, then follow the line back home. Posts hide behind walls and terrain, and you pick their color.

**(Server) Warmth Levels:** You relax more when you're nice and toasty; Frost Resistance gained from furniture, equipment, and consumables all add to your comfort level.

**(Server) Sparkworks Filters:** The "Player" filter no longer catches Survivors. New "Survivor" and "Human" filters cover Survivors only, or Players and Survivors together.

**(Client) Clock and Aim Distance:** A clock under your status icons shows the time of day. Below it, a line shows how far away and how high your aim point is.

**(Client) Sign Text:** Choose how far away sign text can be read and how large it gets.

**(Client) Auto Update:** Join a server running a newer Civil Support, and your game downloads that version on its own. Every update is signed by the mod's maker and checked before it's used. The new version runs the next time you start the game. Turn it off with Auto Update=0 under [Client] in CivilSupport.ini.

**(Server) Auto Update:** A dedicated server checks for a newer Civil Support release a minute after it starts and then every 10 minutes. It downloads the release, checks its signature, and runs it from the next restart, so one restart is all an update takes. Turn it off with AutoUpdate=0 under [Server] in CivilSupport.ini.

**(Client) Bug Report:** Something went wrong? Press Bug Report in the Esc menu, describe what happened, and press Send. Your note, your Civil Support logs and your Civil Support settings go privately to the mod's maker. Nothing is sent unless you press Send, and the logs hold no account or computer names.

**(Client + Server) No Surprise Teleports:** The game's safety teleport, which sent you back to your altar when it wrongly thought you were stuck, is turned off. If you ever really get stuck in terrain, respawn or teleport from the map.

**(Client) Key Binds and Controller:** Every Civil Support key can be changed on its own key bind page in the Esc menu. Full controller support is included, and the on-screen keys switch when you swap between keyboard and controller.

## Big Features

### (Client + Server) Unlimiter

Put @ in front of a Flame Altar's or Water Dispenser's name, and it stops counting toward the placement limit. Build as many as your base needs. Every base also gets one main altar, marked by its Altar Zone Chest, and a name drawn from the land it stands on.

- @ before an altar or Water Dispenser name skips the placement limit
- A new base's first altar gets a region name, like %Frigid Cliffs
- Names follow the height: peaks and cliffs up high, caverns and gullies down low
- Altars added later take the base name with @, like @Frigid Cliffs
- Each base keeps one % altar; a second one loses its %
- Names you give your altars are never changed
- The Altar Zone Chest sits on the main altar's corner, clear of spawn points
- It holds Exploration finds and can't be picked up or moved
- A new base's chest starts with a free Notice Board
- Relay Exploration Loot sends those finds on into your Relay chests
- Up to 64 altars in a world; the game's own limit of 16 bases no longer breaks crafting

### (Client + Server) Subregions

The world is split into 16 subregions, and every base in one subregion shares one crafting inventory. Build as many bases as you like without breaking crafting menus.

- Connected altars stay together in the subregion their base covers most
- "Entering Region - Subregion" shows when you cross a border
- Players near a base are told when a merge moves it to another inventory
- Splitting or merging bases elects a name from the altars' last names
- Press K on the map to show or hide the subregion borders
- "K Subregions" sits in the bottom right corner, above Esc Close

### (Server) Hauling System

Survivors carry finished goods from their workstations into your chests on their own. You decide where everything goes just by naming your chests, so you never have to empty the smelter by hand again. Each Survivor works within the range you set with the Summoning Staff, and they sleep at night like everyone else. Chest names show in colors you choose on the Esc menu, so groups stay easy to tell apart for any eyes.

1. Item Groups provide item filtering in chests, and show as colorized labels
   - Tags are based on common sense terms and are well documented
   - Item names and Rarity get sorted first
   - Marked chests come first, nearest first: * then = then $ then ^, then plain chests by best match
   - Add * before the group for chest exclusivity
   - Add = before the group for item exclusivity
   - Add $ before the group to Salvage items automatically
   - Add ^ before the group to Delete items automatically
   - Use / and & as logical control for OR and AND
2. Relay Groups can transfer items between chests, either through Villager roaming or automatically
   - Numbers 1-10 only send items to a Relay chest with a bigger number
   - Relay 10 only sends items out to filtered non-relay chests
3. Courier Groups let Survivors move items between bases automatically through Exploration
   - Numbers 1-20 give lots of space for transportation networks
   - Courier chests block automatic item moving unless you add h before the number
   - Add % before your altar name and that base becomes an Exploration region
4. Survivor Chest Filtering switches a Survivor between any, magic, or non-magic chests
5. A red ! over a Survivor's head shows when they start hauling

### (Server) Automatic Harvesting

Farmers and Hunters keep your fields and pens running without you. They gather what's ready on their rounds, put it away in your chests, and set things up for the next harvest when you leave them the supplies.

- Farmers collect ripe crops and fell fully grown trees you planted
- A "Seedlings" chest lets Farmers replant from seeds and saplings
- Hunters collect what their animals produce
- A "Feed" chest lets Hunters refill feeders and pet bowls
- Survivors work 7:00 to 22:00 and sleep 23:00 to 6:00

### (Client + Server) Work Menu

Open the Work Menu at a Notice Board to run your whole settlement from one place. Open any Survivor's crafting or any station, schedule machines, and send Survivors out exploring. Explorers really leave home, so you might run into them out in the world.

- Work orders open any crafting menu straight from the board
- Profession pages list Survivors and every machine in range
- Machine schedules press +1 or +10 at the hours you pick
- Exploration sends Survivors to named places in unlocked regions
- Finds come back to your base's altar zone chest
- Explorations and courier runs can repeat daily
- Status tiles show who's out, where, and for how long
- Today's Schedule lists every planned hour on the board's clock
- The Summoning Staff highlights the stations and chests a Survivor serves

### (Client + Server) Improved Construction Hammer

The building hammer can place blocks you walk through or see through, and swap blocks without tearing them down first. Its projection reaches anywhere from 1 m to 64 m, and you can nudge it one block at a time. Every player keeps their own settings, and it all works on dedicated servers.

- Trim toggle turns block trim on or off
- Block style toggle switches between Solid, Ghost, Ethereal, and Blank blocks
- Blank blocks are invisible and passable, so you can place trim on its own
- Fill packs the brush and returns replaced blocks to you
- Replace swaps only existing blocks, paid from inventory and magic chests
- Placement controls move the projection near, far, left, right, up, and down
- Ethereal blocks come in three styles: Flat, Half, and Full
- Ethereal opacity and brightness are set on the Esc menu
- Water keeps its barrier look through Ethereal blocks
- Fly Mode height can follow the camera or stay where you set it (Esc menu)

### (Client) Water Dousing

Water Dousing shows how water flows around you, with arrows for direction and speed, waterfalls, and still water. Use it to find leaks and plan irrigation.

- Focus on the area around you or your aim point
- Lock the focus in place while you work
- Show flow as loose arrows or as a plane
- Track still water to find buried pools
- Change the scan's radius and height
