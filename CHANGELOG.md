# Changelog

## [Unreleased]

- Share Kryon’s checked TypeScript project-host support with app consumers.

- Align the checked toolchain with Kryon’s clipboard lifetime fix.

- Pin the Ziran toolchain to a8a04f96 and Kryon to e90355f1.

- Align Game2D with Ziran 0.10.2 and Kryon e29b5dcbc.

- Align Game2D with Kryon b0636e491's deterministic AVIF pin.

- Align Game2D with Kryon 75745646.

- Align Game2D with Kryon 232fcaa5.

- Align Game2D with Kryon 7dc876a6.

- Align the shared TSX dependencies with Kryon 5a08a314.

- Give SDL surface fixtures private D-Bus sessions as well as private displays,
  without requesting desktop screensaver inhibition.

- Use the shared Ziran 52aa4063 and Kryon 7f9c3c48 toolchain for typed TSX
  components and the native, portable and web host integrations.

- Use Kryon's published Android frame readiness, portable audio and asset fixes.

- Treat the SDL select keysym (Android dpad center) as Enter in `Game2D/Sdl.KeyOf` so Android gamepad-style menus confirm like keyboard Enter.

- Use the compiler fix that stores TS and TSX exports as checked `.zir` modules
  in published ZX libraries.

- Preserve ordered discrete keyboard presses with `Game2D/Sdl.GetKeyPressed` while retaining held and pressed frame snapshots.

- Share the Ziran f065682d and Kryon 55a24a22 cohort with current TSX game hosts so their native widget types resolve through one locked dependency graph.

- `Game2D/Sdl` submits textured triangle lists with `DrawTextureTriangles(texture, positions, uvs, colors)`, validated and batched through the existing geometry queue.

- Share the published GPU image lifecycle with native and WebGL2 hosts.

- Share published Ziran bbaac5e4 and Kryon f2156efb with native GPU image consumers.

- Align published Ziran ef3f600d and Kryon 04a6d240 with maintained game consumers.

- Pin Ziran fe57aa00 and Kryon 0724d828 so game hosts keep one Kryon in the
  graph with typed TSX controls.

- Pin Ziran e265c54e and Kryon f4bda473 so game hosts keep one Kryon in the graph with typed TSX controls.

- Share published Ziran dc3ecf0a and Kryon e2b0fbd8 with native app hosts.

- Expose ControlsChoice, StickIndicator and SwipePreview through Game2D/tsx/controls; keep their native implementations package-private and preserve game state, geometry and interaction results.

- Share the Kryon revision that fixes GPU seams in rounded fills.

- Pin Ziran ba28d7c0 and Kryon 6a41ba74 so applications share the fixed GPU skinning, native entry, web scene compilation and hosted package naming paths.

- Build with Ziran 8133bd41 and Kryon d97c19e8, the Kryon source Breeze, Apps, Entity, Plot, Game2D and CSS share.
- `Game2D/Sdl` queues shapes and pictures that share a texture and blend mode and sends each run to SDL as one geometry call: Kasaival's frames went from about 4,500 SDL calls to a few dozen.
- `Game2D/Sdl` no longer spins waiting for the target frame rate when vsync already presents at that rate.

- `Game2D/Sdl` runs on Android under SDL2's activity (`PLATFORM_ANDROID`): `InitWindow(0, 0)` fills the display, pictures decode as PNG in Ziran and text draws with FreeType.

- `Game2D/Sdl` draws its text with FreeType on Windows and Android (`sdl_text_freetype`), in the system's sans-serif face or the font file `GAME2D_FONT` names, so a static Windows build needs no Pango or Cairo.

- `Game2D/Sdl` builds for the browser (`PLATFORM_WEB` with Emscripten's SDL2 port and Ziran's `web/ziran_web.js`): PNG pictures decode in Ziran, text draws on the page's canvas (`sdl_text_web`), the browser paces frames, and WebAudio starts with the first key or button press. The desktop text moved to `sdl_text_pango`. `malloc` and `memcpy` take `size_t`, so wasm32 builds no longer trap on their first allocation. A page linked with `--use-preload-plugins` reads the pictures the browser decoded before `main`, so large sprite sets load without blocking the page.

- `Game2D/Sdl` draws its text with Pango and Cairo itself (`sdl_text`) instead of importing Kryon's Cairo window raster, so a game that paints Kryon widgets through its own `Raster*` calls links without duplicate symbols, and games no longer carry Kryon's window raster.

- `Game2D/Sdl` reads gamepads (`IsGamepadAvailable`, `IsGamepadButtonDown`, `IsGamepadButtonPressed`, `GetGamepadAxisMovement`), toggles a fullscreen that scales the game at its own size, sets the window icon and its resizable state (`SetWindowState`), and loads pictures (`LoadImage`, PNG bytes with `LoadImageFromMemory`, `GenImageColor`) and music from bytes (`LoadMusicStreamFromMemory`).

- `Game2D/Sdl` replaces `Raylib` and `RaylibNull`: games open an SDL2 window drawn by SDL's renderer, with the same window, drawing, texture, render-target, text, input, timing and audio calls, on Kryon's picture decoding and text and Ziran's core audio. `SetFixedFrameTime` steps headless runs deterministically. Games that ship Ogg Vorbis or MP3 import `std/audio_decode_vorbis` or `std/audio_decode_mp3` and link that codec.

- Use Kryon's public widget modules in shared controls so export-enforced native and portable consumers build cleanly.

- Built on Kryon b9aed758, the Kryon the CSS style package installs into.

- Preserve the surrounding game theme when nested controls finish drawing.

- Swipe steering exposes accepted-step and tap events separately from retained direction.

- A floating touch stick steers in any direction and shows a high-contrast anchor, finger and heading while held.
- Games can share title, pause, settings and movement-control navigation across native and portable hosts.
- A reusable swipe/direction-pad chooser supports continuous touch steering and changing controls during a paused game.
