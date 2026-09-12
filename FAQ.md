FAQ

**Where do I get the ROM?** Not from here. You must supply your own legally obtained Pokémon Emerald (USA/Europe) ROM, game code `BPEE`.

**Nothing happens when I share the ROM to the app.** Check the file is a raw `.gba` (not a `.zip` or `.7z`). If it still fails, copy it into `Android/data/<app id>/files/save/gen3_engine/` with a file manager and relaunch.

**Where are my saves?** Same folder as above on Android; `%APPDATA%\LOVE\gen3_engine\` on Windows.

**How far does the demo go?** Littleroot through Rustboro City and the first badge, plus Route 116 / Rusturf Tunnel. Leaving that area shows "The DEMO ends here."

**Can I use my save from the demo later?** Yes — demo saves are marked, and a full build will read them.

**My mod doesn't load.** Mods are read once at boot, so restart. Check the file is at `mods/<name>/mod.lua` and watch logcat for `[mod] <name>: <error>`.

**Is this legal?** The engine ships no Nintendo assets; it reads a ROM you already own. It is non-commercial and unaffiliated with Nintendo, Creatures Inc. or GAME FREAK.
