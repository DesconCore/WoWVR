# Building WoWVR with GitHub Actions

GitHub lends a Windows machine, compiles WoWVR there and returns a ready ZIP.
You do not need to compile anything on your own PC.

## Test build (no Release)

1. Open the repository on GitHub.
2. Go to **Actions** -> **Build WoWVR** -> **Run workflow**.
3. Leave the tag field **empty** and confirm.
4. Wait for the run to finish green, open it and download the
   **WoWVR-package** artifact at the bottom. Artifact downloads require
   being logged in to GitHub; the artifact is kept for 30 days.

## Release build

1. **Actions** -> **Build WoWVR** -> **Run workflow**.
2. In the tag field write only the version, for example `v1.0.0`
   (no name, no spaces).
3. Confirm. The workflow compiles, creates the `v1.0.0` tag and publishes
   a public Release with `WoWVR-v1.0.0.zip` attached. Anyone can download
   a Release ZIP without logging in.
4. If the tag already exists, the run fails in seconds: use the next
   version, for example `v1.0.1`.

Pushing a `v*` tag by hand also builds and releases that tag.
Normal pushes to `main` do not build anything.

## What the build does

- Runs on a Windows Server 2022 runner with Visual Studio 2022.
- Fetches the OpenVR SDK as a sparse checkout (headers + win32 binaries
  only) into `third_party/openvr`, the same way the README describes.
- Configures CMake with `-G "Visual Studio 17 2022" -A Win32`. Win32 is
  mandatory: the WoW 3.3.5a client is 32-bit, so the proxy `d3d9.dll`
  must be 32-bit too. The workflow verifies the built DLL really is x86.
- Builds only the `wowvr_d3d9` target in Release. The `deploy` target is
  for a local client folder and is not used in CI.

## What is in the ZIP

- `d3d9.dll` — the WoWVR proxy, compiled in the run.
- `openvr_api.dll` — the 32-bit OpenVR runtime. It is delay-loaded, so a
  missing or broken SteamVR install degrades to "the game runs flat"
  instead of "the game will not start".
- `README.md` and `LICENSE`.

`WoWVR.ini` is not in the ZIP on purpose: the DLL creates it next to
itself on first run, with commented options.

## Installing the ZIP

1. Extract the ZIP.
2. Copy `d3d9.dll` and `openvr_api.dll` into a **copy** of your 3.3.5a
   client folder, next to `Wow.exe`. Test on a copy first, not on your
   main client, and do not mix it with another `d3d9.dll` proxy (such as
   a graphics renderer) in the same folder — only one proxy can own that
   filename.
3. Start SteamVR, then start the game from that copy.
4. To remove WoWVR, delete `d3d9.dll` from the client folder. The client
   reverts to stock.

WoWVR needs a SteamVR headset (it is aimed at the Valve Index). Without
a headset there is nothing to see in VR; the game just runs flat on the
monitor. Movement and targeting stay on mouse and keyboard — there are
no motion controls.
