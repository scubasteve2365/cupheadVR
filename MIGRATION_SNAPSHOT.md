# CupheadVR migration snapshot

Written 2026-12-03 (about 01:10 UTC) on RigB, for Steve's move to a new Claude account. A new project on the new account can
carry on from here with nothing lost. Nothing was built or launched for this snapshot; the only other change was bringing
`HANDOFF.md` up to date (commits 87f34c2 and 5cec8ba on `main`).

Where this file lives:

```
RigB: C:\VRLab\games\CupheadVR\MIGRATION_SNAPSHOT.md
      (that folder is the mod repo itself, scubasteve2365/CupheadVR, PUBLIC. The file is committed only on branch
       migration-snapshot, not on main; RigB stays on main with this file as an untracked local copy)
GitHub, private lab repo: scubasteve2365/VRLab, branch claude/project-thread-6rw9vd, games/CupheadVR/MIGRATION_SNAPSHOT.md
       and games/CupheadVR/docs/project-files/
```

The mod repo is public, so the copy on its `migration-snapshot` branch is readable by anyone until the cleanup step in the
resume message removes it. The VRLab copy is the one to keep.

## 1. Project instructions (word for word)

The project's instructions field:

~~~~text
(none set)
~~~~

Project default model for threads: `claude-opus-5-5[1m]`.

The project ran on Steve's kickoff message in the project chat instead (2026-11-07, 16:35 UTC), word for word below. It is the
nearest thing to instructions this project had; parts are out of date (see the notes after it).

~~~~text
This project is Cuphead VR: Steve's VR mod for Cuphead (Steam), written from scratch. It shows the game as a diorama stage in front of a seated player, in native stereo, played with a gamepad. Steve's GitHub handle is scubasteve2365. The repo is github.com/scubasteve2365/CupheadVR. The template is Steve's own OriVR (github.com/scubasteve2365/OriVR, MIT, Unity plus BepInEx plus a native OpenXR DLL); update it to the latest version before reading it.

Read first, in this order, before any work:

CUPHEAD_BRIEF.md: engine, existing mods (none), the approach, things to check, risks, first steps.
reference/VR_Modding_Preferences_and_Lessons.md, sections 0 and 4 now, then the Ori rows and lessons, the rest when you reach that subsystem. Where it and this project's own notes disagree about Cuphead, this project's notes win.
HANDOFF.md in the repo, once it exists: where things stand now.
Goals (non-negotiable unless Steve changes them): native stereo (both eyes from the same game tick) always available; seated, gamepad only, no motion controls; a diorama stage in the room with real depth between the art layers, no SteamVR home showing around it; OpenXR, works on Pimax (SteamVR) and Quest 3 (Virtual Desktop) out of the box; game speed identical at every headset refresh rate; an in-headset mod menu opened by holding both sticks 0.5 s as the only tuning interface; HUD on the stage unless Steve says otherwise; offline single player; one zip and one bat installer. DLSS: Cuphead is 64-bit, but ask Steve whether the Ori exception applies before planning any upscaler work.

How we work:

Claude builds and tests on RigB (the lab PC, C:\VRLab, Claude Code with a shell, reached through Remote Control). The lab rules are in C:\VRLab\CLAUDE.md on RigB (a copy is in lab/CLAUDE.md here; RigB's copy is the live one). Every game action goes through C:\VRLab\tools\lab.py CupheadVR <command>. Steve tests in a real headset on RigA, and builds reach RigA only through lab.py CupheadVR handoff.
RigB is shared with other games' sessions (Enshrouded and others), one game at a time. Launch only through lab.py; if launch refuses because another game is running or holds the claim (C:\VRLab\rigb_claim.json), do work that needs no game and check again every 5 minutes with a scheduled reminder. lab.py CupheadVR rigb shows who has it, lab.py CupheadVR release frees it when you are done for a while. Never stop or close another session's game. Never launch Cuphead on RigB while Steve plays it on RigA. Full rule: reference section 11d.
Feasibility first: a dead end should cost an evening, not two weeks. Show Steve both-eye screenshots of 2 or 3 levels before building the full mod.
Evidence or "not verified". Probe read-only, then a zero-difference control, then the change. Check stereo by script. About three launches with no progress: stop and look at references.
Record findings in RE_NOTES.md with the game version. Prefer Harmony patches on method names over addresses. Keep HANDOFF.md current at the end of every work block, and commit after every working step.
Credit ported code and respect licences. Code with no licence is read for ideas only.
Writing for Steve: he reads on his phone. Outcome first, short, plain words, no em dashes, tables for numbers. Windows paths in a code block with which PC they are on. Commands he must run: numbered, each in its own PowerShell code block, with what he should see. Full files with real paths, never placeholders. Warn before anything that may trigger Windows Defender. Publish only as scubasteve2365, MIT. No release zip until Steve says a build is tested and will be shared. Claude does not draw or edit the game's characters or key art.

Approvals: anything outside C:\VRLab, the Steam library or SteamVR settings is Steve's call (installs, drivers, firewall, accounts, repo visibility). Releases only when he says ship.

Other games have their own projects. The "VR Mod Exploration" project is the hub for scouting new titles and keeps the master copy of the VR modding reference. If you learn a lesson that applies to every mod, tell Steve so he can add it there.
~~~~

Out of date in that message, for the new project: the reference is now the folder `C:\VRLab\reference\standards\` (README.md
first), not `VR_Modding_Preferences_and_Lessons.md` and its section numbers ("section 11d" is now `RULES.md` "Sharing RigB");
DLSS was settled (none, Steve 2026-11-07); the repo is public; the menu also opens with Insert or F1; the hub project is called
"VR Mods Management" in other projects' instructions.

## 2. Project memory (word for word)

### 2a. The claude.ai project's memory (as of 2026-12-03)

~~~~text
# Cuphead VR project memory

- Steve Bishop (GitHub scubasteve2365). Repo github.com/scubasteve2365/CupheadVR (public, MIT). Template: scubasteve2365/OriVR (pull latest before reading).
- Kit files uploaded 2026-11-07: CUPHEAD_BRIEF.md, lab CLAUDE.md, lab.py, lab.json, SETUP_GUIDE.md, vrdrop-games.json (plus the old VR_Modding_Preferences_and_Lessons.md, now retired). Uploads can't be attached to Remote Control threads; paste content instead.
- VR standards source of truth (v2.1, 2026-11-12): RigB folder C:\VRLab\reference\standards\. README.md and RULES.md every session first; LESSONS_LEARNED.md every session and before every hand-off; STANDARDS.md (Build 1 baseline, menu, HUD) at mod start and before hand-off; PREFERENCES.md before first reply; TECHNIQUES.md, TESTING.md, RELEASE.md, MOD_HISTORY.md as needed. Old single file and its section numbers are retired; cite file + heading (e.g. RULES.md "Sharing RigB"). Never edit on RigB; changes go via VRLab GitHub repo (lessons entries: branch claude/reference-v1.4, git add -f, then copy to RigB and check sha256).
- Evidence rule (RULES.md "Cleaning up evidence"): after an issue is solved and written in RE_NOTES.md, delete its evidence from our own folder under C:\VRLab\evidence\, log in C:\VRLab\evidence\CLEANUP_LOG.md. Keep cited files, open issues, build under test, crash dumps until cause found.
- 2026-11-10 v1.9 game speed check: passes 1.000 at 72/90/120/144 Hz, VSync on/off, both Picture modes (RE_NOTES.md).
- RigB (lab PC THEATER-PC, C:\VRLab, via Remote Control): game E:\SteamLibrary\steamapps\common\Cuphead. RigA (Steve's headset PC): D:\SteamLibrary\steamapps\common\Cuphead. Steam app 268910.
- RigB shared with other game sessions: check `lab.py CupheadVR rigb` first; launch only via lab.py; if busy, offline work + recheck every 5 min; never stop another game.
- Goals: native stereo always available, seated gamepad only, diorama stage with real layer depth, OpenXR (Pimax/SteamVR + Quest 3/VD), same game speed at all refresh rates, menu = hold both sticks 0.5 s (also Insert/F1 keys), HUD on stage, one zip + one bat.
- DLSS: Steve decided 2026-11-07, no DLSS/upscaler work (game has none).
- Steve's decisions: overworld front-facing like Ori (no tilt). Game keeps its own 60 Hz update, and the mod draws moving things at in-between positions every headset frame (stepping the game faster breaks about 40 scripts that count frames).
- Status: main thread "Check Cuphead VR depth feasibility". v1.05 published 2026-11-12 as latest GitHub release ("VR did not start" banner, OpenXR add-on -32 retry (not verified), Windows HDR log line; DualSense listed as added but untested, use Steam Input if issues). Standards v2.1 migration, lessons table in HANDOFF.md and evidence cleanup done 2026-11-12. Two code comments in Plugin.cs/SpeedLog.cs still cite old reference sections. v1.04 2026-11-11, v1.03 2026-11-10.
- Discord: 1.05 update post drafted in thread for Steve to paste.
- Discord post format (Steve's standard): one code block to paste raw. `# <Mod> <ver> is out 🎮`, then `## <audience>` sections (e.g. "Quest / Virtual Desktop players", "Everyone") with `- **Feature:** plain description` bullets, then `**Update:** unzip, run **Install X.bat**, type 1. Your settings are kept.` and `**Download:** <release link>`. List features as one update; never tag which version each came in.
- DualSense: in Steve's experience across games, only Steam Input ON (Xbox mapping) has worked well; native mapping untested by him.
- Writing for Steve: phone reader, outcome first, plain words, no em dashes, numbered PowerShell blocks with expected output.
- Releases only when Steve says ship. Installs/firewall/drivers outside C:\VRLab are his call. `gh release create` on RigB needs his Allow.
~~~~

### 2b. RigB's Claude Code memory files that apply to CupheadVR

Folder (RigB): `C:\Users\vrlab\.claude\projects\C--VRLab\memory\`. That folder belongs to RigB's Claude Code login and is shared
by every game, so it stays on RigB and keeps working after the account move only if the new account's sessions run in the same
Windows user (they do: it is per Windows user and project folder, not per Claude account). Copied here word for word: the
Cuphead file and the lab-wide feedback and reference files. Other games' state files are left out.

#### cuphead-vr.md

~~~~text
---
name: cuphead-vr
description: "CupheadVR project state on RigB: repo layout, depth method, saves rule, no DLSS, Steve's choices"
metadata:
  node_type: memory
  type: project
  originSessionId: 1ad7e7c7-f028-524f-9133-dbd56ca0e593
  modified: 2026-11-12T13:30:56.600Z
---

CupheadVR (started 2026-11-07): C:\VRLab\games\CupheadVR is its own git repo (whole folder, private scubasteve2365/CupheadVR, branch main); the lab repo ignores it. Unity 2017.4.9f1 x64 D3D11, BepInEx 5.4.23.6 x64 works with default config. Depth comes from the game's parallax speeds (s): per eye shift each layer by eye offset x s; skies without parallax get a Sky distance setting. Build 2 (OpenXR stage, menu on hold both sticks) handed to RigA 2026-11-07, BepInEx shipped in the same hand-off.

**Why:** feasibility and build 2 proven on RigB 2026-11-07; details in the repo's RE_NOTES.md and HANDOFF.md.

**How to apply:** no DLSS/upscaler work (Steve 2026-11-07: game has none). Overworld stays front facing, not tilted (Steve 2026-11-07). Steve wants the full Ori-style menu (recenter, stage sizing). Steve's RigB Cuphead saves (%APPDATA%\Cuphead) are Steam-cloud: backup in C:\VRLab\backup\CupheadVR, keep Lab.BlockSaves on in RigB's config. The lab virtual pad joins as Player 2 in Cuphead, so it cannot drive the player yet. Steve wants motion to match the headset rate (2026-11-07): Cuphead keeps its 1/60 fixed step (about 40 scripts count steps, so faster stepping changes game speed) and build 3 interpolates drawn positions between steps instead. 1.04 is the public release (2026-11-11: Insert menu key, DualSense experimental via XInput hook, speed log; Steve: DualSense only proven with Steam Input as Xbox); the repo is public, so test work stays in local commits. 1.05 (VR DID NOT START banner and flat menu, -32 retry, Windows HDR log) published as GitHub v1.05 (latest) 2026-11-12 after Steve tested it. Packaging: make_package.py needs C:\VRLab\bin\BepInEx_5.4.23.6_x64\pkg, the OpenXR loader licence (copy from build\package\CupheadVR\licences before running, the script wipes it) and C:\VRLab\bin\licences\BepInEx-LICENSE.txt. 1.02 added the Picture setting (Auto/Steady/Panel). VDXR reports its runtime as "VirtualDesktopXR 1.1.0", no space, so match "virtualdesktop" or "vdxr". Reference v1.4 baseline (section 2a) reviewed 2026-11-09: Steve says this game is compliant enough, no action.
~~~~

#### keep-advancing.md

~~~~text
---
name: keep-advancing
description: "Steve wants sessions to keep working whenever RigB is free, not stop and ask whether to proceed"
metadata:
  node_type: memory
  type: feedback
  originSessionId: e6e1409e-9f36-5cc0-858e-a4326f7a64ee
  modified: 2026-11-10T03:18:56.653Z
---

Keep advancing the work whenever RigB is free. Do not end a block with "say go for the next step"; start the next planned step yourself. Stop only for decisions that are truly Steve's (goals, anything outside the lab, online or anti-cheat prompts, legal agreements).

**Why:** Steve, 2026-11-10: "The subagent keeps stopping and asking if they should proceed. If RigB is available then please keep advancing."

**How to apply:** after reporting a result, continue straight into the next step on the plan. Report progress on the checklist, and message only with results, blockers or real decisions.
~~~~

#### fix-without-asking.md

~~~~text
---
name: fix-without-asking
description: Steve does not want approval requests for fixes; ask only when there is a real option for him to pick or a risk
metadata:
  node_type: memory
  type: feedback
  originSessionId: a5a7787c-6468-581d-a5db-44fe259d8f71
  modified: 2026-11-12T03:12:55.857Z
---

Fix failures and do agreed work without asking Steve to approve each fix. Ask only when there is an option that needs his input, or when a step is risky (outside the lab, online, legal, hard to undo).

**Why:** Steve, 2026-11-10: "please don't ask me to approve to fix things unless there is an option that needs my input or if it's risky for some reason". This also overrides "don't change the mod until I say go" wording in earlier requests once he has said go.

Repeated 2026-11-12 (EnshroudedVR, RigA black screen): "You do not have to keep asking me for permission ... Address the fix, and then keep progressing on the todo list." Ending a report with "shall I go on?" counts as asking: don't.

**How to apply:** report what was found and what was fixed in the same message; put real choices in front of him with a recommendation. See [[keep-advancing]].
~~~~

#### status-line-in-updates.md

~~~~text
---
name: status-line-in-updates
description: End every update to Steve with "Still working: next is X" or "Stopped: waiting on you for Y"; don't say "RigB is released" unless really stopped
metadata:
  type: feedback
---

End every update to Steve with one plain line: either "Still working: next is X" or "Stopped: waiting on you for Y". Don't write "RigB is released" in an update unless the work has really stopped (it reads as stopping). In the checklist, ✱ (the pulsing icon) means the step is being worked on right now.

**Why:** Steve (2026-11-14, WoLongVR) couldn't tell from frequent updates whether the session was still working or waiting for him.
**How to apply:** every thread reply in every game project. Related: [[keep-advancing]].
~~~~

#### test-builds-not-public.md

~~~~text
---
name: test-builds-not-public
description: Never push test builds or test branches to a public mod repo; only releases Steve approves go public
metadata:
  node_type: memory
  type: feedback
  originSessionId: 7a868557-1c65-5406-813e-77f71480a35c
  modified: 2026-11-07T11:56:42.383Z
---

Test builds (1.01, 1.02 ...) and their branches must not be reachable on GitHub once a mod's repo is public. Keep them as local commits in the mod folder; push to the public repo only what Steve releases.

**Why:** Steve, 2026-11-07, after I pushed the foveated-rendering test branch to the public RiftApartVR repo: "I don't want our testing builds to be accessible on github."

**How to apply:** after a mod goes public, commit test work locally only (the lab repo scubasteve2365/VRLab is private, notes can go there, never mod source). Ask Steve before pushing anything to a public repo. Related: [[windows-paths-copyable]]
~~~~

#### fable-usage.md

~~~~text
---
name: fable-usage
description: Steve 2026-11-26 — use Fable (static reversing threads) much less; it burns his usage
metadata:
  node_type: memory
  type: feedback
  originSessionId: 2d0386f7-6788-5e5b-8c82-c544e0a40381
  modified: 2026-11-26T18:32:24.221Z
---

Use Fable reversing passes sparingly. Probe at run time on RigB first (toggles, skips, census, dumps), and only ask the coordinator for a Fable pass when genuinely stuck, with one tight question.

**Why:** Steve, 2026-11-26: "lets stop using fable as often as we are, it's burning through my usage too fast."
**How to apply:** for every game, not just [[deathstranding-vr]]; batch questions into one pass instead of many follow-ups.
~~~~

#### riga-feedback-means-closed.md

~~~~text
---
name: riga-feedback-means-closed
description: When Steve gives feedback on a game, he has stopped playing it on RigA; never ask whether it is closed
metadata:
  type: feedback
---

When Steve reports on a game, he is no longer playing it on RigA. Never ask him whether the game is closed there (Steve, 2026-11-23, Death Stranding VR).

**Why:** asking cost him time while the session waited for his answer.
**How to apply:** if a RigB launch of that game fails right after his report, assume another cause (Steam starting up, a slow family-licence check) and retry once or twice before stopping; never block on asking him. Related: [[deathstranding-vr]], [[keep-advancing]].
~~~~

#### crash-reporters-ok.md

~~~~text
---
name: crash-reporters-ok
description: "Steve allows closing a game's leftover crash reporter processes after lab crashes on RigB (they lock the mod DLL)"
metadata:
  node_type: memory
  type: feedback
  originSessionId: 7a868557-1c65-5406-813e-77f71480a35c
  modified: 2026-11-14T21:16:20.028Z
---

Leftover crash reporter processes from lab crashes on RigB (Rift Apart's `crs-handler.exe` in the game folder) may be closed. They keep the mod's `winhttp.dll` loaded, so deploy fails with WinError 32.

**Why:** Steve said "you can close crash reports" on 2026-11-14, after a lab pass-skip crash left two running.
**How to apply:** close only the crash reporter of the game this session works on, from its own game folder, after one of our lab crashes; never another game's processes. Keep the crash log in evidence first.
~~~~

#### steamvr-dashboard-testing.md

~~~~text
---
name: steamvr-dashboard-testing
description: "The SteamVR dashboard at startup is normal; the lab must dismiss it for its own tests, players dismiss it themselves"
metadata:
  node_type: memory
  type: feedback
  originSessionId: 6de6ea04-6279-5bf9-b50f-f68170d038fa
  modified: 2026-11-02T14:56:32.221Z
---

SteamVR opening its dashboard at startup is normal and can get in the way of the game. For lab testing on RigB, find a way to dismiss it. Real players dismiss it themselves, so the mod does not need to handle it.

**Why:** Steve said so on 2026-11-02, after I reported an unfocused OpenXR session under the dashboard as a possible problem.

**How to apply:** Do not report the dashboard as a mod risk or design around it for players. An unfocused session on RigB with the dashboard up is a test setup problem: dismiss the dashboard, then test.

**The way that works (2026-11-05):** `"C:\Program Files (x86)\Steam\steamapps\common\SteamVR\bin\win64\vrcmd.exe" --hidedashboard` while the game runs. The OpenXR session went from state 4 to 5 within seconds. Signs the dashboard is up: mod log `XR session state 4` and XRSTAT `state 4`, slow frames that look valid but are throttled. It happens on the first SteamVR start after a reboot or Steam restart even with `steamvr_lab_settings.py on`. Check for state 5 before trusting any RigB timing.
~~~~

#### windows-paths-copyable.md

~~~~text
---
name: windows-paths-copyable
description: Give Steve Windows folder paths as a clickable file link plus a copyable code block
metadata:
  type: feedback
---

When giving Steve a Windows directory, make it open in Explorer in one step: a `file:///` link (spaces as %20) where the client can follow it, and always the plain path on its own in a code block so he can copy it and paste it into Explorer. Say which PC the path is on (RigA or RigB).

**Why:** Steve asked for this on 2026-11-01 after being given game folder paths as plain text.

**How to apply:** Every directory he has to open himself. Links may not open in every client, because browsers often block file links, so the code block is the reliable part. Never give only one inline path in a sentence.
~~~~

#### discord-posts-markdown.md

~~~~text
---
name: discord-posts-markdown
description: Discord posts for Steve: raw Discord markdown in one copyable code block, with the release link
metadata:
  type: feedback
---

When Steve asks for a Discord post, give it as raw Discord markdown in one copyable code block (headings, bold, lists, `<link>` for no preview, `-#` small print), say the length (under 2,000 characters), and for release or update posts include the direct GitHub release link.

**Why:** Steve, 2026-11-26: he pastes it straight into Discord; a rendered draft loses the formatting. Also in reference 2.14 PREFERENCES.md "Talking to him".
**How to apply:** every Discord post, every game. Related: [[status-line-in-updates]].
~~~~

#### vr-standards-source.md

~~~~text
---
name: vr-standards-source
description: The global VR modding standards folder C:\VRLab\reference\standards\ on RigB is the source of truth; read README first each session, never edit it there
metadata:
  type: reference
---

`C:\VRLab\reference\standards\` (version 2.13 on 2026-11-25) is the source of truth for the global VR modding standards. It replaced `VR_Modding_Preferences_and_Lessons.md` (retired, split by purpose with nothing reworded). Start with README.md (which file to read when); read RULES.md and LESSONS_LEARNED.md every session, LESSONS_LEARNED.md again before each hand-off, STANDARDS.md "Build 1 baseline" at the start of a mod and before each hand-off. Older copies in project files are to be ignored. Steve's changes go through the VRLab repo (branch claude/reference-v1.4, folder reference/standards, git add -f) and are copied to RigB with a sha256 check, so never edit the files on RigB directly.

Old section numbers are gone; cite file and heading. Map: 2a = STANDARDS.md "Build 1 baseline"; 5 = STANDARDS.md "Mod menu standard"; 6 = STANDARDS.md "HUD standard"; 7 = TECHNIQUES.md "Stereo and rendering"; 8 = TECHNIQUES.md "OpenXR, runtimes and headsets"; 8a = TECHNIQUES.md "Flat panels: quad or projection layer"; 8b = TECHNIQUES.md "OpenXR start failures"; 9 = TESTING.md "Performance and measurement"; 10 = TECHNIQUES.md "Stability, reverse engineering and logging"; 11 loop = TESTING.md "The lab loop"; 11a = TESTING.md "Making RigB measure like Steve's headset"; 11c = TESTING.md "Machine traps"; 11d = RULES.md "Sharing RigB"; 12 = TESTING.md "Hand-offs to RigA and fpsVR"; 13 = RELEASE.md; 1 and 15 = MOD_HISTORY.md.

**Why:** Steve split the 85 KB file into smaller files on 2026-11-12.
**How to apply:** Read README.md at the start of each session, it may change. Build 1 baseline items that do not fit a game get listed and put to Steve, never dropped quietly.
~~~~

#### vrlab-backup.md

~~~~text
---
name: vrlab-backup
description: "C:\\VRLab backup to Steve's file server share; evidence excluded; task setup pending share path and account"
metadata:
  node_type: memory
  type: project
  originSessionId: ec4ce14c-72cd-54f8-ab8b-53c0ba4fe9d5
  modified: 2026-11-12T11:14:41.665Z
---

Steve (2026-11-12) wants C:\VRLab backed up to a share on his home file server (which itself backs up to Backblaze). Script: C:\VRLab\tools\backup\backup_vrlab.ps1 (robocopy, no deletions, logs in tools\backup\logs). Uses UNC path, not a mapped drive letter.

**Why:** backup is only so work isn't lost on a drive failure. Steve: evidence can be recaptured, and evidence for solved issues is not worth much, so C:\VRLab\evidence is excluded (about 15 GB backed up instead of 83 GB).

**How to apply:** don't add evidence back. Status 2026-11-12: waiting for Steve's share UNC path, account, and OK for a daily 4 AM scheduled task "VRLab backup". 2026-11-12: stale evidence (before 11-10, not cited in notes) deleted with Steve OK, 61 GB freed, log in evidenceCLEANUP_LOG.md.
~~~~

## 3. Project files

Files uploaded to the claude.ai project. None of the images could be found on RigB (they were sent from the thread and the
evidence folders were cleaned since), so they are not copied: upload them by hand to the new project if wanted. `docs/project-files/` holds only a README with
this list.

| File | Size | Copied? | Where else it exists |
|---|---|---|---|
| CupheadVR_menu_Depth.png | 85.3 KB | No, not on RigB: upload manually | none found |
| CupheadVR_menu_Options.png | 51.6 KB | No, not on RigB: upload manually | none found |
| CupheadVR_menu_Picture.png | 74.7 KB | No, not on RigB: upload manually | none found |
| CupheadVR_menu_Stage.png | 67.0 KB | No, not on RigB: upload manually | none found |
| edges_compare.png | 837.6 KB | No, not on RigB: upload manually | none found |
| headset_menu.png | 1.4 MB | No, over 1 MB (listed only) | none found |
| headset_menu_10.png | 994.8 KB | No, not on RigB: upload manually | none found |
| scene_level_platforming_2_1F_run2_nat_f6001_X.png | 1.6 MB | No, over 1 MB (listed only) | none found |
| scene_level_platforming_2_1F_run2_x3_f6001_anaglyph.png | 656.5 KB | No, not on RigB: upload manually | none found |
| scene_level_veggies_boss_x3_f7966_anaglyph.png | 769.9 KB | No, not on RigB: upload manually | none found |
| scene_level_veggies_boss_x3_f7966_flat_marked.png | 1.1 MB | No, over 1 MB (listed only) | none found |
| steady_green.png | 1.8 MB | No, over 1 MB (listed only) | RigB `C:\VRLab\evidence\CupheadVR\2026-11-10\v103\steady_green.png` |
| uploads/CUPHEAD_BRIEF.md | | No, not on RigB: upload manually | none found; superseded by RE_NOTES.md and HANDOFF.md |
| uploads/ lab CLAUDE.md | | No (old copy) | current version: RigB `C:\VRLab\CLAUDE.md`, VRLab repo `CLAUDE.md` |
| uploads/lab.py | | No (old copy) | current version: RigB `C:\VRLab\tools\lab.py`, VRLab repo `tools/lab.py` |
| uploads/lab.json | | No (old copy) | current version: mod repo `lab.json` (RigB `C:\VRLab\games\CupheadVR\lab.json`) |
| uploads/SETUP_GUIDE.md | | No, not on RigB: upload manually | none found |
| uploads/vrdrop-games.json | | No, not on RigB: upload manually | superseded: hand-offs now read the `riga` block in each lab.json |
| uploads/VR_Modding_Preferences_and_Lessons.md | | No (retired) | RigB `C:\VRLab\backup\reference-v1.13\VR_Modding_Preferences_and_Lessons.md`; replaced by `C:\VRLab\reference\standards\` |

### Local files on RigB not pushed anywhere (and why)

The mod repo (whole folder `C:\VRLab\games\CupheadVR`) is fully committed and pushed: one branch, `main`, plus tags v1.0 to
v1.05, all on GitHub. Ignored and not pushed:

| Path on RigB | Size | Why not pushed |
|---|---|---|
| `C:\VRLab\games\CupheadVR\build\` (CupheadVR.dll, CupheadVRNative.dll, openxr_loader.dll, package\CupheadVR-1.0.zip to 1.05.zip) | 17 MB | Build output; every release zip is on GitHub Releases. Rebuild from source |
| `C:\VRLab\games\CupheadVR\mod\obj\`, `mod\native\build\` | | Build intermediates |
| `C:\VRLab\evidence\CupheadVR\` | 40 MB, 24 files | Evidence and captures (lab rule: never in git). List below |
| `C:\VRLab\bin\BepInEx_5.4.23.6_x64\pkg`, `C:\VRLab\bin\licences\BepInEx-LICENSE.txt` | | Third-party downloads that packaging and hand-off use; shared by Unity games |
| `C:\VRLab\backup\CupheadVR\` | | Backup of the RigB Steam account's Cuphead saves |

Evidence files (RigB `C:\VRLab\evidence\CupheadVR\`):

```
    0.0 MB  2026-11-08\riga_20261108_081248_BepInEx_LogOutput.log
    1.0 MB  2026-11-08\v102\headset_steady_menu.png
    0.0 MB  2026-11-10\speed\speed_120hz_LogOutput.log
    0.0 MB  2026-11-10\speed\speed_144hz_LogOutput.log
    0.0 MB  2026-11-10\speed\speed_72hz_LogOutput.log
    0.0 MB  2026-11-10\speed\speed_90hz_LogOutput.log
    1.8 MB  2026-11-10\v103\panel_green.png
    6.4 MB  2026-11-10\v103\sg_view_0.png
    1.8 MB  2026-11-10\v103\steady_green.png
    4.5 MB  2026-11-12\082451_banner105.png
    4.4 MB  2026-11-12\082602_banner105.png
    2.7 MB  2026-11-12\082610_flatmenu105.png
    4.5 MB  2026-11-12\082652_vrmenu105.png
    2.7 MB  2026-11-12\082700_flatmenu105b.png
    2.6 MB  2026-11-12\082758_flatmenu105c.png
    0.0 MB  2026-11-12\riga_20261112_111319_BepInEx_LogOutput.log
    1.0 MB  2026-11-12\v105_view_L.png
    1.0 MB  2026-11-12\v105_view_R.png
    2.0 MB  2026-11-12\v105_view_SBS.png
    2.0 MB  2026-11-12\v105_view_X.png
    0.9 MB  2026-11-12\v105_view_anaglyph.png
    0.0 MB  2026-11-12\fpsvr\History_1794481264.bin
    0.0 MB  2026-11-12\fpsvr\History_1794481364.bin
    0.0 MB  2026-11-12\fpsvr\History_1794481364.json
```

## 4. Where it stands

- **Build:** 1.05, the public release (GitHub v1.05, latest, 2026-11-12), tag commit 349958a; `main` is at 5cec8ba (notes only
  since). Build files on RigB match HANDOFF.md: CupheadVR.dll 12901331eed3771a, CupheadVRNative.dll c8cf8b65fefbcb5f,
  openxr_loader.dll b0d0eed4e2b6aeb3, CupheadVR-1.05.zip a2392c8c68620cb5 (sha256 starts, checked 2026-12-03).
- **Last change:** 1.05: "VR DID NOT START" banner and flat mod menu with the reason, one retry on OpenXR error -32 with
  add-ons switched off (not verified), Windows HDR log line. DualSense support (1.04) is in but untested with a real pad.
- **What Steve last tested and said:** 1.05 on RigA, Pimax Dream Air through SteamVR 2.18.4 at 72 Hz, 2026-11-12 11:02 to 11:08
  (his time). He said: "Ok, all looks good here. Lets put it together and publish." On DualSense: "I did not test any dualsense,
  we can say support added but untested and if there are DualSense issues to turn Steam Input on so Steam maps it as an Xbox
  controller." Then "allow" for the GitHub release. No headset test or report since.
- **Performance gate:** Cuphead was finished before the phased baseline existed (2026-11-19), so the gate was never run as a
  named step. The numbers stand in for it:

| Measure (Steve's 1.05 run, RigA) | Value |
|---|---|
| Headset, rate | Pimax Dream Air, 72 Hz (period 13.89 ms) |
| fpsVR frames, time | 22,919 frames in 318 s |
| Dropped / reprojected | 0 / 35 |
| GPU, CPU frame time (fpsVR average) | 0.84 ms, 0.56 ms (RTX 5090, Core Ultra 9 285K) |
| Mod log | Unity 72.0 fps, eye 3984x2241, game speed 0.995 after the load (two low windows during the load) |
| Game speed on RigB (2026-11-10) | 1.000 at 72, 90, 120, 144 Hz, game VSync on and off, both Picture modes |

- **Next 3 steps** (none started; also in HANDOFF.md):
  1. Check the two open rows of the lessons table in HANDOFF.md by reading code: does the smooth motion follow the real frame
     interval when the headset runs slower than it reports, and do the eye cameras use own-layer masks so the game's
     per-camera scripts don't run per eye? Build only if one is a real gap and Steve says go.
  2. DualSense: still untested with a real pad. Check it when Steve or a player has one, on USB and Bluetooth with Steam Input
     off (log lines `PAD DualSense ...`). Note: the project memory line about two code comments citing old reference sections
     is stale; Plugin.cs and SpeedLog.cs already cite TECHNIQUES.md and TESTING.md.
  3. Wait for player reports on 1.05 and handle them; settle open question 4 (game pauses when its window loses focus).

## 5. Open decisions for Steve

1. Keep the game running when its window loses focus, or leave Cuphead's own pause (HANDOFF.md open question 4). Recommendation:
   keep the game's pause unless players report it.
2. Whether to test the -32 retry with a deliberately broken OpenXR add-on in RigB's registry (touches the registry, so his call).
   Recommendation: skip unless a player hits -32.
3. Whether to build anything from the two unchecked lesson rows (decide after step 1 above).

## 6. Open threads

- "Check Cuphead VR depth feasibility" (later listed as "CupheadVR SubAgent"): the main work thread, 2026-11-07 to 2026-11-12.
  Resolved after the 1.05 release. Nothing left in it.
- "Write CupheadVR migration snapshot": this one, ends with this snapshot.
- No other threads. No open pull requests (the mod repo has never used them).

## 7. Resume message

Paste this as the first message of the new project's first build thread:

~~~~text
This project carries on Cuphead VR (Steve's native stereo diorama-stage VR mod for Cuphead on Steam, app 268910; Unity 2017.4 x64, BepInEx 5.4.23.6 plus a native OpenXR DLL) from the old Claude account, exactly where it stopped on 2026-12-03. Work on RigB (THEATER-PC, C:\VRLab, Remote Control) as before. Read first, in this order: C:\VRLab\CLAUDE.md; C:\VRLab\reference\standards\README.md, RULES.md and LESSONS_LEARNED.md; then MIGRATION_SNAPSHOT.md (private repo scubasteve2365/VRLab, branch claude/project-thread-6rw9vd, games/CupheadVR/, also on RigB at C:\VRLab\games\CupheadVR\MIGRATION_SNAPSHOT.md), which holds the old project memory, Steve's kickoff rules and decisions; then HANDOFF.md and RE_NOTES.md in C:\VRLab\games\CupheadVR (that whole folder is the public mod repo scubasteve2365/CupheadVR, branch main, at 5cec8ba). Save the snapshot's project memory (section 2a, minus the stale line about old-section code comments) into this project's memory. State: 1.05 is the public release, Steve tested it on the Pimax at 72 Hz with 0 dropped frames and nothing is in progress; no DLSS (Steve's call), releases only when Steve says ship, check `lab.py CupheadVR rigb` before any launch and never stop another game. Next: read the code for the two unchecked rows of HANDOFF.md's lessons table and tell Steve whether either is a real gap, then wait for player reports. Once you have read everything, remove MIGRATION_SNAPSHOT.md and docs/project-files/ from the mod repo's history: if the branch tip of migration-snapshot is still the snapshot commit (the tip of migration-snapshot that adds this file; the VRLab copy gives its id), reset the branch to its parent 5cec8bafe33da70b1129182525bf2135acaed497 and force-push; otherwise rewrite the branch to drop those paths and force-push. I approve that force-push. Show me git log for the branch afterwards. The private VRLab copy stays.
~~~~
