# Play-test checklist

The automated checks (`tests/`, CI) cover the scripts, the HLE runtime and the tables, but not
what the game does on screen. These are the spots worth visiting after a sync, because the fixes
this fork carries were made for them. Anything you send back (a log line, the chapter, the
settings) is enough for me to compare against the upstream report.

Logs: `user/last_run.log` (the launcher keeps the last five). Turn on *Advanced -> Write
performance details to the log* (`BB_FRAME_STATS=1`) when frame rate is the question.

## Uncharted 1

- **Customs House (chapter 10)** and any cutscene after a checkpoint: the `iSubMesh` crashes were
  the mesh-racer copies; they are on for U1 (`BB_SCALAR_COPY64_SYNC=2`). No `Fault:` line, no
  stop.
- **Sanctuary?**: the compute-ring raycaster (`Async chain: graphics-family queue 1` in the log).
  Watch the frame rate at the portico and the area before it, and watch for missing or flickering
  geometry.
- **Jet ski (chapter 8)**: barrels should drop and tip over above 60 FPS, and grenades should not
  kill Nate instantly.
- **Quick-time prompts** with an Xbox pad: A and X (square) prompts.
- **The boat details and the sun shadow pass** with TAA/FSR/DLSS: no flicker.

## Uncharted 2

- **Chapter 21, the convoy**: Elena's truck must stay on the road after bumps. U2 runs with
  accurate GPU memory (`BB_GPU_MERGE=0`) and the small read-backs on.
- **Aiming at an enemy**: only the foreground blurs; the enemy stays sharp at every render size.
- **Checkpoint jumps and loads**: no crash from half-written texture descriptions; a
  `Samplers:` or `Texture` error line in the log would be the clue.
- **Busy fights** (the lighting pass): frame rate, and no black or untextured guns.

## Uncharted 3

- **Cartagena square**: characters standing on the ground, not sinking or floating; frame rate
  with the default sinking fix and with the full one (`BB_READBACK_SMALL_GATE=1` in *Advanced ->
  Environment*, costs FPS).
- **Chateau, the wave**: no rows of blue dots with an upscaler on; no black boxes on screen.
- **Fort climb (chapter 8)** and **Syria**: no stop on `m_lookAt.X() == m_lookAt.X()`.
- **Load Game**: no hang (the event-queue timer race).
- **London Underground**: frame rate steady with 8 GB or more of video memory.

## Every session

- **120 FPS** for a while: the NVIDIA workgroup fix (`device lost` above ~55 FPS) and the action
  pool (`pAction != NULL`).
- **Close the window**: the process must exit on its own (`Window closed`), not hang.
- **Switch games from the collection menu**: the next game must start (the quit path flushes the
  log and saves the shader cache first).
- **Render resolution** set on the Display page: the picture is really larger/wider, cutscenes
  are not green, the HUD stays at its size, and the frame rate is still acceptable.

## Reporting a crash

The fault report names the thread, the caller and the stack's code addresses, and writes
`user/crash.dmp`. Quote the `Fault:` block and the lines around it; `guest offset` values can be
matched against the tables in `patches/redzone.json` and the callback patterns in
`src/runtime_pad.c`.
