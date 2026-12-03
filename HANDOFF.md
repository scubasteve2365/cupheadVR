# CupheadVR handoff

Updated 2026-12-03 (RigB), for Steve's move to a new Claude account. No code or build change since 2026-11-12.

## Where things stand

1.05 is the public release (GitHub v1.05, latest, published 2026-11-12 on Steve's go-ahead after he tested it on the Pimax: VR DID NOT START message, -32 retry, Windows HDR log; RE_NOTES 1.05).
1.04 was the public release before it (GitHub v1.04, latest, published 2026-11-11 on Steve's go-ahead; Insert key, DualSense experimental and not verified with a real pad, speed log).
1.02 adds the Picture setting (Auto, Steady, Panel; RE_NOTES has the results). Steve tested 1.0 on Pimax Dream Air (SteamVR) and
Quest 3 (Virtual Desktop). 1.01 and 1.02 tested on RigB only.

| File | sha256 starts |
|---|---|
| build/CupheadVR.dll | 12901331eed3771a |
| build/CupheadVRNative.dll | c8cf8b65fefbcb5f |
| build/openxr_loader.dll (Khronos 1.1.65 x64) | b0d0eed4e2b6aeb3 |
| build/package/CupheadVR-1.05.zip | a2392c8c68620cb5 |

The repo is public: test work stays in local commits, and nothing is pushed without Steve's OK.

## Migration (2026-12-03)

Steve is moving to a new Claude account. The full snapshot (project memory, files, where it stands, resume message) is
`MIGRATION_SNAPSHOT.md`: on this repo's branch `migration-snapshot` (to be removed from this public repo once the new project
has read it) and kept in the private lab repo scubasteve2365/VRLab, branch `claude/project-thread-6rw9vd`, folder
`games/CupheadVR/`. Nothing was built or launched for it. Last thing Steve tested: 1.05 on the Pimax Dream Air at 72 Hz,
2026-11-12 (fpsVR: 22,919 frames in 318 s, 0 dropped, 35 reprojected, RTX 5090); he said "all looks good" and shipped it.

## For Steve to test in the headset

1.05: play as normal and check nothing changed. Optional: with SteamVR and Virtual Desktop both closed, start the game: a
"VR DID NOT START" banner should show at the top of the screen, and Insert should open the mod menu on the monitor with the reason.

On Quest 3 through Virtual Desktop: the Picture row should read Auto (Steady); turn your head and check the stage and menu hold still.
On the Pimax: Auto (Panel). Compare Steady and Panel for sharpness and steadiness.

## Open questions

1. Strict zero-difference against the back buffer (0.2% of pixels off by 1).
2. Game speed is by construction (1/60 fixed step kept); 72, 90 and 120 Hz not run on RigB (null driver is 144 only).
3. Local co-op not tested.
4. The game pauses when its window loses focus (RE_NOTES, 1.02). Unchanged; ask Steve whether to keep it running.

## Standards: STANDARDS.md "Build 1 baseline"

Reviewed 2026-11-09 against 1.02. Steve, 2026-11-09: this game is compliant enough as is, no action. The gaps listed in the thread
(auto recenter timing, focus, menu placement rows, resolution now and next, DualSense, ultrawide check and others) are not planned.

## LESSONS_LEARNED.md check (2026-11-12, against 1.04)

| Entry | Answer for Cuphead VR | What a fix would take |
|---|---|---|
| Game's HDR setting on: black splash and menus | Fine, by design. Cuphead has no HDR option (SettingsData fields, static), and Unity 2017.4 here outputs 8-bit. The mod never copies the game's screen: every eye image, the menu and the HUD (inside the stage) are rendered by the mod into its own 8-bit ARGB32 textures (log `eye texture ... format 27`), so a 10-bit or 16-bit back buffer would not reach it. Windows HDR for the game's display is logged from 1.05 | Log Windows HDR for the game's display and the back buffer format at start: small, one build |
| 32-bit game runs flat with -51 | Not applicable: Cuphead is 64-bit | None |
| 32-bit game fails with -32 (64-bit-only add-on) | Not applicable as written. The 64-bit mirror is handled: each implicit layer is checked at start and any non-64-bit one is switched off for this process, every layer logged (`OpenXR layer ...`) | None |
| An add-on of the right bitness refuses to load (-32) | Fixed in 1.05, not verified (needs a broken add-on): retries once with the add-ons' off switches set | On -32, retry once with every implicit layer that has an off switch switched off, log which: small, native only |
| VR fails and the player sees nothing | Fixed in 1.05, verified on RigB with a missing runtime (-51): banner and flat menu show the reason | Show "VR DID NOT START" with the error and a plain step, on the flat screen and in the mod menu: small to medium |
| Head moved away from the recenter point (added from this mod) | Fixed in 1.01 | Already fixed |

## Lessons added to LESSONS_LEARNED.md since that check (read 2026-12-03, version 2.19; code read only, nothing run)

| Entry | First read for Cuphead VR |
|---|---|
| Flat panels stretch and shear on Virtual Desktop | Covered since 1.02: Picture Auto picks Steady (projection) on VDXR (XrRig.cs, RE_NOTES 1.02) |
| DualSense without Steam Input: the mod menu won't open | Covered in code since 1.04 (own HID reader, RE_NOTES 1.04); not verified with a real pad |
| A hook on a DLL the game loads late fails silently | Looks covered: DualSense.cpp loads xinput1_4.dll itself before hooking; a rising hook call counter in the log not checked |
| Game speed changes with the headset's refresh rate | Passed on RigB 2026-11-10 (RE_NOTES "Game speed in VR"); Steve's 2026-11-12 RigA log reads 0.995 after the load |
| The headset runs slower than the refresh rate it reports | Not checked: does the interpolation follow the real frame interval? |
| Every extra Unity camera re-runs the game's per-camera scripts | Partly: the menu camera has its own layer mask and far plane 100 (MenuUI.cs); the eye cameras not checked |
| The game's own VSync or frame cap turned back on during VR | Covered: the mod lifts the game's VSync whenever set during VR (RE_NOTES "Game speed in VR", log "lifted") |

## Next steps (none started; Cuphead is released and quiet)

1. Check the two open lesson rows above (real frame interval vs reported rate, eye cameras' masks and per-camera scripts) by reading the code, and only build if one is a real gap and Steve says go.
2. DualSense: still untested with a real pad. Check it when Steve or a player has one on USB and Bluetooth with Steam Input off (log lines `PAD DualSense ...`). (The two code comments that cited old reference sections were already fixed: Plugin.cs and SpeedLog.cs now cite TECHNIQUES.md and TESTING.md.)
3. Wait for player reports on 1.05; answer Open question 4 (keep running when the window loses focus) when Steve has a view.
