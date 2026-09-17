# Modding Gen 3 Remake

Mods are plain Lua files dropped into the game's **save directory**. No rebuild, no ROM patching,
no access to the engine source needed. The engine loads every mod after its own content is
registered, so a mod can add to or override anything the built-in quest layer does.

## 1. Where mods go

```
<save dir>/
  mods/
    my_mod/
      mod.lua          <- entry point (required)
      anything.lua     <- optional extra files, load with api.include("anything.lua")
    quick_tweak.lua    <- single-file mods are fine too
```

| Platform | `<save dir>` |
|---|---|
| Android | `Android/data/com.dustin.gen3remake/files/save/gen3_engine/` (created on first launch) |
| Windows | `%APPDATA%\LOVE\gen3_engine\` |
| Linux | `~/.local/share/love/gen3_engine/` |
| macOS | `~/Library/Application Support/LOVE/gen3_engine/` |

Easier than copying by hand — the launcher's **MODS** panel (the ROM-select screen):
- **Android:** share / "Open with" a mod `.zip` to Gen 3 Remake (app closed or open -- it installs on the next launcher screen), or copy the zip into the save dir and tap **IMPORT MOD .ZIP** (the picker's "App Save" tab).
- **Desktop:** drag a mod `.zip` or folder onto the window, or use **IMPORT MOD .ZIP**.
- Each installed mod has an ON/OFF switch there (saved in `mods_state.lua`). Changes apply on the next game start.
- A mod zip holds `mod.lua` at its root or inside one top-level folder.

> **Try it now:** download the example mod **[kanto_welcome.zip](../raw/main/docs/kanto_welcome.zip)** and import it from the MODS panel.
> It adds PIKACHU and EEVEE to Route 101's grass, new lines for the man in Littleroot Town, and 5 POKé BALLS
> the first time you enter Route 101. Every line of its `mod.lua` is commented.

- Install: drop a mod `.lua` or a `.zip` containing `mod.lua` onto the game window (desktop) or use the in-game importer; or copy it into `mods/` by hand.
- Mods load in **alphabetical order**. Prefix with `00_`, `10_` … to control priority.
- Toggle mods from the launcher's MODS panel, or put an empty file named `disabled` in a mod folder.
- Errors are printed to the console / logcat as `[mod] <name>: <error>` and never crash the game.

## 2. Entry point

`mod.lua` receives an `api` table (also available as the global `api`). Return a table for metadata:

```lua
-- mods/hello/mod.lua
return {
    name = "Hello Hoenn",
    version = "1.0",
    init = function(api)
        api.log("loaded")
    end,
}
```

### `api` contents
| Field | What it is |
|---|---|
| `api.quest` | `QuestScript` — register NPC interactions, map-enter scenes, step triggers, signs, placement/visibility/graphics rules |
| `api.dialogue` | `QuestDialogue` — conditional NPC text tables |
| `api.wild` | `WildEncounter` — per-map encounter table overrides |
| `api.state` | live `GameState` (player, party, bag, flags, vars, options) |
| `api.include(file)` | load another file from your mod folder |
| `api.log(...)` | print with your mod name prefixed |
| `api.modName`, `api.modDir` | your mod's name / folder |

## 3. Addressing things: group / map / localId

Everything is keyed the way the ROM keys it:
- **`group`, `map`** — the map's group & index from pokeemerald (`MAP_ROUTE101` = group 0, map 16; `MAP_LITTLEROOT_TOWN` = 0, 9). Any pret map list or the in-game debug HUD (`Group / Map / Pos`) gives them.
- **`localId`** — the NPC's `local_id` in that map's `map.json` object_events (1-based, matches pret).
- **Flags / vars** — pret's numeric ids (`FLAG_*`, `VAR_*`), e.g. `0x4050` = `VAR_LITTLEROOT_INTRO_STATE`.
- **Species / items / moves** — pret's numeric ids (`SPECIES_PIKACHU` = 25, `SPECIES_POOCHYENA` = 286, `ITEM_POTION` = 13). Hoenn species use pret's internal numbers (277+), not national dex numbers.
- A complete worked example: **[kanto_welcome.zip](../raw/main/docs/kanto_welcome.zip)** (wild table, dialogue, gift event).

## 4. Registration API (`api.quest`)

```lua
local Q = api.quest
Q.registerInteract(group, map, localId, script, condition)   -- talk to an NPC
Q.registerOnEnter(group, map, script, condition)             -- runs when the map loads (first match wins)
Q.registerOnStep(group, map, x, y, script, condition)        -- step on a tile
Q.registerSign(group, map, x, y, script, condition)          -- read a sign tile
Q.registerEvent(name, script, condition)                     -- fired by QuestScript.fireEvent(name)
Q.registerPlacement(group, map, localId, fn)   -- fn -> x, y, facing, static   (setobjectxyperm)
Q.registerVisibility(group, map, localId, fn)  -- fn -> true = HIDDEN
Q.registerGraphics(group, map, localId, fn)    -- fn -> graphicsId (sprite)
```

- `condition` is `nil` or `function() return bool end`, evaluated on trigger.
- `script` may be a table (below) **or a function returning one** — use that when branches depend on live state.
- Multiple `registerInteract` entries per NPC are allowed; the first whose condition passes runs.
- Reading state: `Q.getFlag(id)`, `Q.getVar(id)`, `Q.getMoney()`, `Q.countItem(id)`, `Q.getGender()`.

### Script format
An array of commands run in order. Any command may carry `["if"] = function() … end`.

```lua
{
  { op = "facePlayer", who = 3 },
  { op = "msg",  text = "Hi! Take this." },
  { op = "emote", who = 3, kind = "!" }, { op = "se", name = "SE_PIN" },
  { op = "giveItem", item = 13, count = 5 },
  { op = "move", who = 3, path = "walk_left walk_left face_down" },
  { op = "setFlag", flag = 0x2E3, value = true },
  { ["if"] = function() return Q.getMoney() >= 500 end, op = "takeMoney", amount = 500 },
}
```

Ops: `msg` · `move` · `moveAll` · `face` · `facePlayer` · `teleport` · `show` · `hide` · `giveItem` ·
`takeMoney` · `setMetatile` · `setFlag` · `setVar` · `wait` · `se` · `emote` · `fn` · `choose` ·
`givePokemon` · `battle` · `openPC` · `refresh` · `bgm` · `shop` · `starter` · `nickname` · `heal` ·
`giveEgg` · `berryCrush` · `jump`

Notes:
- `move` paths use pret's movement names: `walk_up/down/left/right`, `walk_fast_*`, `walk_slow_*`,
  `walk_in_place_*`, `face_*`, `delay_1/2/4/8/16`. `force = true` ignores collision.
- `choose`: `text`, `options = {"YES","NO"}`, `onPick = function(index) … end` (1-based).
- `battle`: `{ op="battle", trainerId = 0x1A3, defeat = "Ugh, I lost." }` or `{ species=, level= }`.
- `jump`: `{ ["if"]=cond, op="jump", to=N }` — goto 1-based index N (past the end = finish).
- `fn`: `{ op="fn", run=function() … end }` — arbitrary Lua.
- **Set your "done" flag/var first, not last**, for anything that can retrigger.
- A scene that moves an NPC into a wall stalls for 2 s per token, then aborts — looks like a freeze.

## 5. Dialogue tables (`api.dialogue`)
Ordered, first match wins: most specific first, unconditional fallback last.
```lua
api.dialogue.register(0, 9, 2, {                 -- LITTLEROOT TOWN, localId 2
  { condition = { flag = 0x860, value = true }, text = "You got the POKéDEX already?" },
  { condition = { var = 0x4050, op = "gte", value = 3 }, text = "Off to the lab?" },
  { condition = nil, text = "Welcome to LITTLEROOT!" },
})
```
Ops: `eq` (default) `gt` `lt` `gte` `lte`.

## 6. Encounter tables (`api.wild`)
```lua
local W = api.wild
W.setArea(0, 16, "land", {                       -- ROUTE 101 grass
    encounterRate = 30,
    mons = {                                     -- 12 slots, same order as the ROM
        { species = 25, minLevel = 4, maxLevel = 5 },   -- PIKACHU
        { species = 286, minLevel = 2, maxLevel = 3 },  -- POOCHYENA (pret internal id, not the national dex number)
        -- ...10 more
    },
})
W.setTable(0, 19, { water = false })             -- ROUTE 104: no surfing encounters
W.clearOverrides(0, 16)                          -- undo one map; no args = all
```
Kinds: `"land"` (12 slots), `"water"` / `"rockSmash"` (5 slots), `"fishing"` (10 slots: old 2, good 3, super 5).

---

## Example A — a new NPC line + gift (single file)

`mods/potion_lady.lua`
```lua
local Q = api.quest
local FLAG_GAVE = 0x0B0    -- PLACEHOLDER: pick an unused flag from pret's FLAG_UNUSED_* list

Q.registerInteract(0, 9, 3, {                    -- LITTLEROOT TOWN, localId 3
    { op = "facePlayer", who = 3 },
    { ["if"] = function() return Q.getFlag(FLAG_GAVE) end, op = "msg", text = "Use it wisely!" },
    { ["if"] = function() return Q.getFlag(FLAG_GAVE) end, op = "jump", to = 99 },
    { op = "msg", text = "You look like you're heading out.\nTake this!" },
    { op = "setFlag", flag = FLAG_GAVE, value = true },
    { op = "giveItem", item = 13, count = 3 },   -- 3 POTIONS
    { op = "msg", text = "Good luck out there." },
})
return { name = "Potion Lady", version = "1.0" }
```

## Example B — encounter shake-up + a gated trainer battle

`mods/hard_mode/mod.lua`
```lua
return {
    name = "Route 101 Hard Mode", version = "1.0",
    init = function(api)
        local Q, W = api.quest, api.wild
        -- 1. Stronger grass on ROUTE 101
        local t = {}
        for i = 1, 12 do t[i] = { species = 261, minLevel = 8, maxLevel = 10 } end   -- POOCHYENA
        t[1] = { species = 288, minLevel = 9, maxLevel = 10 }                      -- VIGOROTH
        W.setArea(0, 16, "land", { encounterRate = 40, mons = t })

        -- 2. A blocker on the tile north of the gate until you beat a trainer
        local VAR_DONE = 0x40F0    -- PLACEHOLDER: pick an unused var from pret's VAR_UNUSED_* list
        Q.registerOnStep(0, 16, 12, 6, {
            { op = "msg", text = "A trainer blocks the path!" },
            { op = "battle", trainerId = 0x0A3, defeat = "Fine, go ahead..." },   -- any pret TRAINER_* id
            { op = "setVar", var = VAR_DONE, value = 1 },
        }, function() return Q.getVar(VAR_DONE) == 0 end)
    end,
}
```

## 7. Tips
- Numeric ids: grep pret's `include/constants/*.h` — those are the exact numbers the engine uses.
- Reload = restart the game; mods are read once at boot.
- Use `api.log()` liberally; on Android read it with `adb logcat -s SDL/APP`.
- The built-in content is written the same way (`src/quest/locations/quest_<place>.lua`); the engine's
  `docs/quest_examples.lua` in the release shows more patterns.