# Modding Gen 3 Remake

Mods are plain Lua files. They can change dialogue, wild encounters, gifts, trainer battles, and events — without
rebuilding the game, patching the ROM, or touching the engine. This guide covers everything the mod system offers.

- [1. Installing mods](#1-installing-mods)
- [2. Your first mod in 5 minutes](#2-your-first-mod-in-5-minutes)
- [3. Mod layout and `api`](#3-mod-layout-and-api)
- [4. Finding ids: maps, NPCs, flags, species, items](#4-finding-ids)
- [5. Events and scripts (`api.quest`)](#5-events-and-scripts-apiquest)
- [6. Dialogue tables (`api.dialogue`)](#6-dialogue-tables-apidialogue)
- [7. Wild encounters (`api.wild`)](#7-wild-encounters-apiwild)
- [8. Who wins: mods vs. the built-in game](#8-who-wins-mods-vs-the-built-in-game)
- [9. Full examples](#9-full-examples)
- [10. Testing, errors, and sharing](#10-testing-errors-and-sharing)

---

## 1. Installing mods

The launcher (the screen before the title) has a **MODS** panel listing every installed mod with an **ON/OFF**
switch and a delete button. Mods are loaded when you start or continue a game, so after changing anything, go back
to the launcher and start again.

| Platform | Easiest way |
|---|---|
| Android | Share a mod `.zip` to **Gen 3 Remake**, or tap **IMPORT MOD .ZIP** and pick it |
| iPhone / iPad | Copy the `.zip` or `.lua` into **Files → On My iPhone → Gen 3 Remake**, then tap **IMPORT MOD .ZIP** |
| Desktop | Drag a mod `.zip`, `.lua`, or folder onto the game window, or use **IMPORT MOD .ZIP** |

You can also copy mods by hand into the `mods/` folder inside the save folder:

| Platform | Save folder |
|---|---|
| Android | `Android/data/com.dustin.gen3remake/files/save/gen3_engine/` |
| Windows | `%APPDATA%\LOVE\gen3_engine\` |
| macOS | `~/Library/Application Support/LOVE/gen3_engine/` |
| Linux | `~/.local/share/love/gen3_engine/` |

> **Try it now:** download **[kanto_welcome.zip](../raw/main/docs/kanto_welcome.zip)** and import it. It adds
> Pikachu and Eevee to Route 101's grass, gives the man in Littleroot Town new lines, and hands you 5 Poké Balls the
> first time you enter Route 101. Every line of its `mod.lua` is commented.

## 2. Your first mod in 5 minutes

1. Create a file named `hello_littleroot.lua` with this text:

   ```lua
   local Q = api.quest
   local FLAG_GAVE = 0x21            -- FLAG_UNUSED_0x021: nothing in the game uses it

   Q.registerInteract(0, 9, 3, {     -- Littleroot Town (group 0, map 9), NPC local id 3
       { op = "facePlayer", who = 3 },
       { ["if"] = function() return Q.getFlag(FLAG_GAVE) end, op = "msg", text = "Use them wisely!" },
       { ["if"] = function() return Q.getFlag(FLAG_GAVE) end, op = "jump", to = 99 },
       { op = "setFlag", flag = FLAG_GAVE, value = true },
       { op = "msg", text = "Heading out? Take these!" },
       { op = "giveItem", item = 13, count = 3 },   -- ITEM_POTION x3
   })

   return { name = "Hello Littleroot", version = "1.0" }
   ```
2. Import it (section 1), make sure it's **ON**, and start the game.
3. Talk to the NPC in Littleroot Town — you get 3 Potions once; after that they say "Use them wisely!".

That's a complete mod. The rest of this page explains each piece.

## 3. Mod layout and `api`

```
mods/
  my_mod/
    mod.lua          <- entry point (required)
    helpers.lua      <- optional extra files
  quick_tweak.lua    <- a single-file mod also works
```

- A single-file mod must end with a `return { ... }` line (the importer rejects `.lua` files without one).
- A mod `.zip` holds `mod.lua` at its root or inside one top-level folder.
- Mods load in **alphabetical order** by name. Prefix names with `00_`, `10_`, … to control the order.

`mod.lua` can return a table of metadata. `init` is optional and runs right after the file loads:

```lua
return {
    name = "My Mod",
    version = "1.0",
    init = function(api)
        api.log("loaded!")
    end,
}
```

| `api` field | What it is |
|---|---|
| `api.quest` | Events and scripts: NPC talks, map entry, step triggers, signs, NPC placement/visibility/sprites |
| `api.dialogue` | Conditional NPC text tables |
| `api.wild` | Wild encounter overrides per map |
| `api.log(...)` | Prints to the console with your mod's name in front |
| `api.include(file)` | Loads another file from your mod folder and returns it as a function (see below) |
| `api.modName`, `api.modDir` | Your mod's name and folder |
| `api.state` | The live game state — advanced use only; its layout can change between versions. Prefer the `api.quest` readers below. |

**Splitting a mod into files.** `api.include` returns the file as a function — call it and pass `api` along:

```lua
-- mod.lua
local helpers = api.include("helpers.lua")(api)
helpers.hello()

-- helpers.lua
local api = ...                  -- the value passed in above
local M = {}
function M.hello() api.log("hi from helpers") end
return M
```

## 4. Finding ids

Everything uses the ids from the [pret/pokeemerald](https://github.com/pret/pokeemerald) project.

| Thing | Where to look | Example |
|---|---|---|
| Map `group, map` | `include/constants/map_groups.h` (order within each group), or the in-game DEBUG header | Littleroot Town = `0, 9`; Route 101 = `0, 16` |
| NPC local id | `data/maps/<Map>/map.json` → `object_events` (1-based, in order), or the in-game DEBUG NPC list | Littleroot NPC `3` |
| Tile `x, y` | Local map coordinates, top-left is `0, 0`; shown by the DEBUG header | `10, 14` |
| Flags | `include/constants/flags.h` | `FLAG_UNUSED_0x020` = `0x20` |
| Vars | `include/constants/vars.h` | `VAR_UNUSED_0x40F7` = `0x40F7` |
| Species | `include/constants/species.h` (**not** National Dex numbers for Hoenn Pokémon) | Pikachu `25`, Poochyena `286`, Zigzagoon `288` |
| Items | `include/constants/items.h` | Poké Ball `4`, Potion `13` |
| Trainers | `include/constants/opponents.h` | `TRAINER_CALVIN_1` = `318` |
| Sounds / music | `include/constants/songs.h` names as strings | `"SE_PIN"`, `"MUS_HEAL"` |

**Turn on OPTIONS → DEBUG** in-game: it shows the current map's group/map and your position, plus a list of nearby
NPCs with their local ids.

**Pick unused flags and vars for your own state.** Flags `0x20`–`0x2B` and vars `0x40F7`–`0x40FF` are marked unused
in pret and are safe. Flags and vars are saved with the game automatically. If two of your mods need their own state,
give each different ids.

## 5. Events and scripts (`api.quest`)

### Registering events

```lua
local Q = api.quest
Q.registerInteract(group, map, localId, script, condition)  -- talking to an NPC
Q.registerOnEnter(group, map, script, condition)            -- arriving on a map
Q.registerOnStep(group, map, x, y, script, condition)       -- stepping onto a tile
Q.registerSign(group, map, x, y, script, condition)         -- pressing A on a sign / object tile
Q.registerPlacement(group, map, localId, fn)   -- fn() -> x, y, facing, static : move an NPC
Q.registerVisibility(group, map, localId, fn)  -- fn() -> true to HIDE the NPC
Q.registerGraphics(group, map, localId, fn)    -- fn() -> sprite (graphics id) for the NPC
Q.start(script)                                -- run a script right now (e.g. from an "fn" command)
```

- `condition` is optional: `function() return true/false end`, checked each time the event triggers.
- You can register several entries for the same NPC, map, or tile; the first one whose condition passes runs.
- `script` can be a list of commands, or a **function that returns one** (built when the event fires — useful when
  the content depends on the current game state).

### Reading game state

| Function | Returns |
|---|---|
| `Q.getFlag(id)` | `true` / `false` |
| `Q.getVar(id)` | number (0 if never set) |
| `Q.getMoney()` | the player's money |
| `Q.countItem(id)` | how many of an item are in the Bag |
| `Q.countPCItem(id)` | how many are in the PC's item storage |
| `Q.getGender()` | the player's gender |
| `Q.getFacing()` | the direction the player faces |

### Script commands

A script is a list of commands that run one after another; each waits for the previous one to finish (a message to
be closed, a walk to end). Any command can carry `["if"] = function() return ... end` — if it returns false, that
command is skipped.

| Command | Fields | Does |
|---|---|---|
| `msg` | `text` | Shows a message box (`\n` for a new line) |
| `choose` | `text`, `options = {"YES","NO"}`, `onPick = function(i) end` | Shows a choice; `i` is 1-based |
| `facePlayer` | `who` | NPC turns toward the player |
| `face` | `who`, `dir` | Turns `"player"` or an NPC to `"up"/"down"/"left"/"right"` |
| `move` | `who`, `path`, `force` | Walks an actor along a path (see below) |
| `emote` | `who`, `kind = "!"` or `"?"` | Shows an emote bubble |
| `show` / `hide` | `who` | Shows or hides an NPC |
| `teleport` | `who`, `x`, `y`, optional `map = {group=, id=}`, `facing` | Moves an NPC, or warps the player |
| `giveItem` | `item`, `count` | Gives items (with the usual "Obtained" message) |
| `takeItem` | `item`, `count` | Removes items |
| `takeMoney` | `amount` | Removes money |
| `givePokemon` | `species`, `level` | Adds a Pokémon to the party (PC if full) |
| `giveEgg` | `species` | Gives an Egg |
| `nickname` | `index` | Opens the nickname screen for a party slot |
| `battle` | `trainerId`, `defeat` — or `species`, `level` | Trainer battle, or a single wild-style battle |
| `heal` | — | Fully heals the party |
| `shop` | `items = { 13, 14, 4 }` | Opens a Poké Mart with those items |
| `openPC` | — | Opens the PC |
| `setFlag` | `flag`, `value` | Sets a flag |
| `setVar` | `var`, `value` | Sets a var |
| `setMetatile` | `x`, `y`, `tile`, `impassable` | Changes a map tile |
| `wait` | `time` (seconds) | Pauses |
| `se` | `name` | Plays a sound effect, e.g. `"SE_PIN"` |
| `fanfare` | `name` | Plays a fanfare and waits, e.g. `"MUS_OBTAIN_ITEM"` |
| `bgm` | `song` | Changes the music (`"map"` restores the map's own) |
| `fade` | `to = "black"` or `"clear"` | Fades the screen out / in |
| `jump` | `to` | Continues from command number `to` (1-based; past the end = stop) |
| `fn` | `run = function() end` | Runs any Lua code |
| `refresh` | — | Re-applies NPC visibility and placement rules |

**Movement paths** use pret's movement names, separated by spaces:
`walk_up/down/left/right`, `walk_slow_*`, `walk_fast_*`, `walk_faster_*`, `walk_in_place_*`, `face_*`, `jump_*`,
`jump_2_*`, `jump_in_place_*`, `delay_1/2/4/8/16`. Plain `up`, `down`, `left`, `right` work too.
`who` is `"player"` or an NPC's local id. `force = true` walks through obstacles.

### Script tips

- **Set your "done" flag or var first, not last.** If the scene is interrupted, it still won't repeat.
- A `move` into a wall waits, then gives up — it looks like a short freeze. Check paths with the DEBUG header.
- Keep `registerOnEnter` scenes gated behind a one-time flag (see section 8).

## 6. Dialogue tables (`api.dialogue`)

The simplest way to change what an NPC says. Entries are checked top to bottom and the first match is shown, so put
the most specific line first and a plain fallback last.

```lua
api.dialogue.register(0, 9, 2, {                -- Littleroot Town, NPC 2
    { condition = { flag = 0x20, value = true }, text = "Did you use those POKé BALLS?" },
    { condition = { var = 0x40F7, op = "gte", value = 1 }, text = "You beat that trainer? Wow!" },
    { condition = function() return api.quest.getMoney() >= 10000 end, text = "Rich, huh?" },
    { condition = nil, text = "Welcome to LITTLEROOT!" },
})
```

- `condition` can be a flag check, a var check (`op` = `eq` (default), `gt`, `lt`, `gte`, `lte`), a function, or `nil`
  (always matches).
- An entry can also have `onComplete = function(storyState) end`, which runs after the line is shown.
- Registering again for the same NPC replaces that mod's table.
- If no entry matches, the NPC behaves normally.

## 7. Wild encounters (`api.wild`)

```lua
local W = api.wild
W.setArea(0, 16, "land", {                       -- Route 101 grass
    encounterRate = 30,
    mons = {                                     -- same slot order as the original (last slots rarest)
        { species = 25,  minLevel = 4, maxLevel = 5 },   -- PIKACHU
        { species = 286, minLevel = 2, maxLevel = 3 },   -- POOCHYENA
        -- ... 12 slots in total for "land"
    },
})
W.setArea(0, 19, "water", false)                 -- Route 104: no surfing encounters
W.clearOverrides(0, 16)                          -- undo your changes to one map (no arguments = all maps)
```

| Area | Slots |
|---|---|
| `"land"` | 12 |
| `"water"` | 5 |
| `"rockSmash"` | 5 |
| `"fishing"` | 10 (Old Rod 2, Good Rod 3, Super Rod 5) |

Areas you don't set keep the original encounters. Passing `false` removes that area's encounters.
`W.setTable(group, map, { land = ..., water = ... })` sets several areas at once in the same way.

## 8. Who wins: mods vs. the built-in game

- **Talking to NPCs, signs, step triggers:** your mod's entries are checked **before** the game's own. While your
  condition passes, your script runs instead of the original; when it returns false, the original runs as normal.
  This is how you override an NPC. Always give override entries a condition if you only want them sometimes.
- **Dialogue tables:** also checked before the game's own script for that NPC, using the same rule.
- **Map entry (`registerOnEnter`):** the map's own entry setup always runs first; your scene runs right after it.
  Gate these with a one-time flag so they don't play on every visit.
- **Between mods:** mods load alphabetically, and within the same NPC/tile the earlier-loaded mod's entry is checked
  first.
- **Wild encounters:** the last mod to set an area wins.

## 9. Full examples

### Example A — Kanto Welcome Pack (dialogue, encounters, gift on entry)

The complete, commented example is **[kanto_welcome.zip](../raw/main/docs/kanto_welcome.zip)**. Its core:

```lua
local Q, W, D = api.quest, api.wild, api.dialogue
local FLAG_GIFT = 0x20                          -- FLAG_UNUSED_0x020

D.register(0, 9, 2, {
    { condition = { flag = FLAG_GIFT, value = true }, text = "Did you use those POKé BALLS?" },
    { condition = nil, text = "Strange POKéMON have been\nseen on ROUTE 101 lately…" },
})

Q.registerOnEnter(0, 16, {
    { op = "setFlag", flag = FLAG_GIFT, value = true },
    { op = "msg", text = "Something is tucked into the\ntall grass by the path…" },
    { op = "se", name = "SE_PIN" },
    { op = "giveItem", item = 4, count = 5 },   -- POKé BALL x5
}, function() return not Q.getFlag(FLAG_GIFT) end)

return { name = "Kanto Welcome Pack", version = "1.0" }
```

### Example B — Route 101 Hard Mode (encounters + a one-time trainer battle + a helper file)

`mods/hard_mode/mod.lua`
```lua
return {
    name = "Route 101 Hard Mode",
    version = "1.0",
    init = function(api)
        local Q, W = api.quest, api.wild
        local VAR_R101_BLOCK = 0x40F7            -- VAR_UNUSED_0x40F7

        -- 1. Tougher grass: Poochyena everywhere, a rare Mightyena
        local mons = {}
        for i = 1, 12 do mons[i] = { species = 286, minLevel = 8, maxLevel = 10 } end   -- POOCHYENA
        mons[12] = { species = 287, minLevel = 12, maxLevel = 12 }                     -- MIGHTYENA
        W.setArea(0, 16, "land", { encounterRate = 40, mons = mons })

        -- 2. A trainer stops you once on tile (10, 14)
        Q.registerOnStep(0, 16, 10, 14, {
            { op = "setVar", var = VAR_R101_BLOCK, value = 1 },
            { op = "msg", text = "Hold it! Nobody passes\nwithout a battle!" },
            { op = "battle", trainerId = 318, defeat = "Fine, go on ahead..." },   -- TRAINER_CALVIN_1
        }, function() return Q.getVar(VAR_R101_BLOCK) == 0 end)

        -- 3. Code from a second file
        local helpers = api.include("helpers.lua")(api)
        helpers.hello()
    end,
}
```

`mods/hard_mode/helpers.lua`
```lua
local api = ...
local M = {}
function M.hello() api.log("Hard Mode ready") end
return M
```

### Example C — a shop and a healer on one NPC

```lua
local Q = api.quest
local pick = 0
Q.registerInteract(0, 9, 1, {                   -- Littleroot Town, NPC 1
    { op = "facePlayer", who = 1 },
    { op = "choose", text = "Need anything, trainer?", options = { "SHOP", "HEAL", "BYE" },
      onPick = function(i) pick = i end },
    { ["if"] = function() return pick == 1 end, op = "shop", items = { 4, 13, 14 } },  -- POKé BALL, POTION, ANTIDOTE
    { ["if"] = function() return pick == 2 end, op = "heal" },
    { ["if"] = function() return pick == 2 end, op = "msg", text = "Your POKéMON are healthy again!" },
})
return { name = "Littleroot Helper", version = "1.0" }
```

## 10. Testing, errors, and sharing

- **Reload:** change your files, return to the launcher, and start the game again.
- **Errors never crash the game.** A broken mod is skipped and the error is printed as `[mod] <name>: <error>`.
  - Desktop: start the game from a terminal (`love game.love`; on Windows use `lovec.exe`) to see the output.
  - Android: `adb logcat -s SDL/APP`.
- **`api.log()`** is the quickest way to check that your code ran.
- **Sharing:** zip your mod folder (with `mod.lua` inside) and share the `.zip`. Mods must not include ROM data,
  extracted graphics, or music.