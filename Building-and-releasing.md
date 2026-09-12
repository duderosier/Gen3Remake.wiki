# Building a release (protected) and packaging for Android

## 1. Protect the source: ship LuaJIT bytecode, not .lua

A `.love` is a zip — anyone can read the Lua inside. LÖVE's LuaJIT loads **precompiled, stripped bytecode**
directly, so the release `.love` can contain no readable source. Mods still work (they load from `mods/`).

```
tools/build_release.sh 236        # -> dist/gen_3_remake_v236.love (bytecode) + dist/game.love (for Android)
```

What it does: copies the tree, runs `luajit -b -s in.lua out.lua` on every `.lua` (keeps the filename so
`require` paths don't change), drops `CLAUDE.md`, `docs/`, `tools/`, `.git`, then zips.

Caveats
- Bytecode from a 64-bit host loads on **arm64** love-android and 64-bit desktop LÖVE. It does **not** load
  on 32-bit ARM. Build the APK `arm64-v8a` only (default in love-android 11.5) — see `abiFilters` in `app/build.gradle`.
- Compile with the same LuaJIT major version LÖVE uses (2.1). `apt install luajit` on Ubuntu 24 is 2.1.
- Bytecode is obfuscation, not encryption — a determined person can still decompile. Combined with an
  all-rights-reserved LICENSE and keeping the **source repo private**, it is the practical ceiling.

## 2. Repo layout on GitHub (public)

Keep source **private**. The public repo holds only:
```
README.md   LICENSE   docs/MODDING.md   docs/RELEASE_AND_ANDROID.md
Releases/   gen_3_remake_vN.love (bytecode)   gen_3_remake_vN.apk
```
Enable the GitHub **Wiki** tab and paste `docs/MODDING.md` as the home page.

## 3. Android APK (love-android, same approach as Gen1Recomp)

One-time setup (Linux/macOS/WSL):
1. Install **JDK 17** exactly, CMake ≥ 3.21, Android SDK API 34, NDK **26.1.10909125**; set `ANDROID_HOME`.
2. `git clone --recurse-submodules https://github.com/love2d/love-android && cd love-android`
   (`git checkout 11.5` for the stable branch).

Per release:
3. `mkdir -p app/src/embed/assets && cp /path/to/dist/game.love app/src/embed/assets/game.love`
   (the file **must** be named `game.love`).
4. Edit `gradle.properties`:
   ```
   app.name=Gen 3 Remake
   app.application_id=com.yourname.gen3remake
   app.version_code=236
   app.version_name=0.236
   app.orientation=sensor
   ```
5. Replace icons in `app/src/main/res/mipmap-*/`.
6. Storage: the game needs to read a user-picked ROM outside its sandbox. Leave `android:requestLegacyExternalStorage="true"`
   and the `READ_EXTERNAL_STORAGE` permission that love-android already declares; on Android 13+ users pick the
   file with the in-game picker from `Download/` or copy it into `Android/data/<app id>/files/save/gen_3_remake/`.
7. Build: `./gradlew assembleEmbedNoRecordRelease`
   → `app/build/outputs/apk/embedNoRecord/release/app-embed-noRecord-release-unsigned.apk`
8. Sign:
   ```
   keytool -genkey -v -keystore gen3.keystore -alias gen3 -keyalg RSA -keysize 2048 -validity 10000
   $ANDROID_HOME/build-tools/34.0.0/zipalign -v 4 app-embed-noRecord-release-unsigned.apk aligned.apk
   $ANDROID_HOME/build-tools/34.0.0/apksigner sign --ks gen3.keystore --out gen_3_remake_v236.apk aligned.apk
   ```
   Keep the keystore forever — updates must be signed with the same key or Android refuses to install over the old one.

Quicker alternatives
- **No toolchain:** install "LÖVE for Android" from the Play Store, put `gen_3_remake_vN.love` on the phone,
  open it with the LÖVE app. Good for testers, not for a "real app" feel.
- **APKTool method** (love2d.org wiki "Game Distribution/APKTool"): unpack the official `love-11.5-android-embed.apk`,
  drop `assets/game.love` in, rebuild, sign. Faster than gradle but can't change the app id cleanly.
- **CI:** the `love-actions/love-actions-android` GitHub Action does steps 2–8 from a `game.love` in the repo.

## 4. Demo gating (what the demo build changes vs. the full engine)
- `src/core/demo.lua` — `ENABLED = true` + allowed map set: Littleroot → Petalburg → Petalburg Woods → Rustboro,
  Route 116 / Rusturf Tunnel, Devon Corp, all interiors of those towns. Route 115/105 and Mr. Briney's cottage are out,
  so the boat to Dewford never starts.
- Crossing a map edge, taking a warp, or a script teleport into a map outside the set is refused and shows
  "The DEMO ends here." — the player simply stays put.
- Saves carry `demo = true` so a full build can detect them. Title screen shows a DEMO tag.
- Set `Demo.ENABLED = false` (or delete the file's gates) to get the full engine — nothing else differs.
