# Suggested extra wiki page: FAQ

### The ROM

**Where do I get the ROM?** Not from here, and please don't ask in Issues — those get locked. You supply your own legally obtained Pokémon Emerald (USA/Europe) ROM, game code `BPEE`.

**Which ROMs work?** Emerald only — `BPEE` (USA/Europe) is the verified target; `BPES`/`BPEJ`/`BPEP` are partially handled. Ruby, Sapphire, FireRed, LeafGreen and ROM hacks are not supported — the engine reads Emerald's specific offsets. A patched or trimmed Emerald ROM will usually load and then break in odd places.

**Is the ROM stored or uploaded anywhere?** No. It's read from the path you pick, in place, every boot. Nothing derived from it is written out in a shareable form and nothing leaves your device.

**Nothing happens when I share the ROM to the app.** Check the file is a raw `.gba`, not a `.zip` or `.7z`. If it still fails, copy it into `Android/data/<app id>/files/save/gen3_engine/` with a file manager and relaunch.

### Saves, mods, updates

**Where are my saves?** Android: `Android/data/<app id>/files/save/gen3_engine/`. Windows: `%APPDATA%\LOVE\gen_3_remake\`. Linux: `~/.local/share/love/gen3_engine/`. macOS: `~/Library/Application Support/LOVE/gen3_engine/`.

**Can I use my demo save later?** Yes — demo saves are tagged and a full build will read them.

**Will updates wipe my save?** No; saves live outside the app package. On Android you must install updates with the same signing key, so use the APKs from Releases rather than a rebuild from elsewhere.

**How do I install a mod?** Drop the mod `.lua` or a `.zip` containing `mod.lua` onto the game window (desktop) or use the in-game importer, or copy it into the `mods/` folder yourself.

**My mod doesn't load.** Mods are read once at boot, so restart. Check the path is `mods/<name>/mod.lua` and watch the console / `adb logcat -s SDL/APP` for `[mod] <name>: <error>`.

### Scope

**How far does the demo go?** Littleroot, Oldale, Routes 101–104, Petalburg, Petalburg Woods, Rustboro City and the first badge, plus Route 116 / Rusturf Tunnel. Leaving that area shows "The DEMO ends here."

**Why does it stop there?** Demo scope, not an engine limit — the engine runs further internally. Contests, Secret Bases, Battle Frontier, link features and the post-game are genuinely not implemented.

**Will there be a full release?** That's the direction. No date, no promises.

**Is the source public?** No. Releases ship stripped LuaJIT bytecode; the mod API is the supported extension surface.

**Why 64-bit only?** The release bytecode is built on a 64-bit host and won't load on 32-bit ARM. The APK is `arm64-v8a`.

### Legal

**Is this legal?** The engine ships no Nintendo assets and reads a ROM you already own. It's non-commercial and unaffiliated with Nintendo, Creatures Inc. or GAME FREAK. Whether your particular ROM is lawful where you live is on you — see DISCLAIMER.md.

**Can I donate / can I sell a build?** No, and no. The project takes no money by design, and the LICENSE forbids redistributing the engine or bytecode. Mods you write are yours.

**Can I re-upload the APK to another site / mirror it?** No — link to the Releases page. Re-hosted copies can't be updated, verified, or pulled if something's wrong, and it's against the LICENSE.

**Can I stream or make videos of it?** Yes. A link back is appreciated, and please don't link ROM sources in the description.
