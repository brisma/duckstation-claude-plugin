---
description: "DuckStation reverse engineering workflows: find code that writes to RAM, trace VRAM rendering, cheat search for unknown values, RAM snapshot comparison, verify ASM patches, automate UI navigation. Use when planning or executing PS1 runtime debugging tasks."
---

# DuckStation Reverse Engineering Workflows

## Workflow A: Find What Code Writes to a RAM Address

Use this when you know the address of a variable and want to find the code responsible for modifying it.

1. `boot_game(path)` -- load the game disc
2. Play until the relevant game state is reached
3. `breakpoint(action="add", type="write", address=0x800XXXXX)` -- set a write watchpoint on the target address
4. `continue()` -- resume and trigger the write in-game
5. Poll `wait_for_pause()` until system pauses on breakpoint hit
6. `read_registers()` -- check the `pc` register to find the writing instruction
7. `disassemble(address=pc-8, count=10)` -- view surrounding code for context
8. Cross-reference the PC address in a static analysis tool to understand the function

**Tip:** For 16-bit values, set the breakpoint on the aligned address. The PS1 CPU triggers write watchpoints on any byte within the word.

## Workflow B: Find What Renders to a VRAM Region

Use this to identify which code draws a specific UI element, sprite, or texture to VRAM.

1. `pause()` -- pause when the target element is visible on screen
2. `dump_vram(path, format="png")` -- inspect the full VRAM to identify exact pixel coordinates
3. `vram_watch(action="add", x=X, y=Y, width=W, height=H)` -- set a VRAM watchpoint on that region
4. `continue()` -- resume and wait for the next frame to redraw the element
5. Poll `wait_for_pause()` until the watchpoint triggers
6. `vram_watch(action="last_hit")` -- returns: the PC of the GPU command, the VRAM coordinates written, full GPR snapshot, and stack context
7. Look up the PC in static analysis to find the rendering function
8. `vram_watch(action="remove", id=ID)` -- clean up when done

**Tip:** If the watchpoint triggers on DMA (GPU linked-list transfer), the PC will point to the DMA kickoff code. Trace backwards through the ordering table to find what built the GPU primitive.

## Workflow C: Find a Game Variable by Value (Cheat Search)

Use this when you can see a value on screen (health, money, items) but do not know its RAM address.

1. `pause()` at a known state (e.g. when the value is displayed as 100)
2. `memory_scan(action="start", operator="equal", value=100, size="halfword")` -- initial scan finds all matching locations
3. `continue()` -- change the value in-game (e.g. take damage so health becomes 85)
4. `pause()`
5. `memory_scan(action="refine", operator="equal", value=85)` -- narrow down to addresses that changed from 100 to 85
6. Repeat steps 3-5 with different values until few candidates remain
7. `memory_scan(action="results")` -- get the final list of matching addresses
8. Verify: `read_memory(address=candidate, size=2)` -- confirm the value matches
9. `breakpoint(action="add", type="write", address=candidate)` -- find the code that writes to it
10. `memory_scan(action="reset")` -- clean up scan state

**Tip:** If the exact value is unknown, use `memory_scan(action="start", operator="any")` for the initial scan, then `memory_scan(action="refine", operator="decreased")` after the value drops.

## Workflow D: Compare RAM Before and After an Action

Use this to understand what a game action (menu selection, item use, battle action) modifies in memory.

1. `pause()` before performing the action
2. `snapshot_memory()` -- capture full RAM baseline
3. `continue()` -- perform the action in-game
4. `pause()` immediately after
5. `diff_memory()` -- compare current RAM with the snapshot
6. Analyze the list of changed bytes: addresses, old values, new values (up to 500 changes reported)

**Tip:** For actions that change many bytes (e.g. loading a new area), focus the snapshot on a specific region: `snapshot_memory(address="0x80100000", size=0x10000)`.

## Workflow E: Verify ASM Patches at Runtime

Use this after building a patched disc image to confirm patches were applied correctly in RAM.

1. Build the patched disc image with your assembler
2. `boot_game(path="path/to/patched.bin")` -- boot the patched disc
3. Wait for the game to load the relevant overlay or reach the patched code area
4. `read_memory(address=patch_address, size=N)` -- read the bytes at the patched location
5. Compare the hex bytes with the expected assembler output
6. `disassemble(address=patch_address, count=M)` -- verify the instruction mnemonics are correct

**Tip:** For overlays loaded from disc at runtime, you may need to advance to the game state that triggers the overlay load. Use `breakpoint(action="add", type="execute", address=overlay_entry)` to detect when the overlay is in RAM.

## Workflow F: Automate UI Navigation

Use this to script repeatable UI interactions for testing menus, dialogs, or game sequences.

1. `boot_game()` or `load_state(slot=N)` -- reach a known starting state
2. `input_sequence(sequence=[...])` -- send a timed sequence of button presses:
   ```json
   [
     {"buttons": ["Start"], "duration_frames": 5},
     {"buttons": [], "duration_frames": 30},
     {"buttons": ["Down"], "duration_frames": 5},
     {"buttons": ["Down"], "duration_frames": 5},
     {"buttons": ["Cross"], "duration_frames": 5}
   ]
   ```
3. `pause()` -- pause after the sequence completes
4. `take_screenshot()` -- verify the resulting screen
5. `dump_vram()` -- inspect VRAM layout if needed

**Tip:** Use `save_state` before a sequence and `load_state` to retry. This makes iterating on input timing much faster.

## Workflow G: Monitor a Variable Over Time

Use this to watch a memory location's value across gameplay without pausing.

1. `memory_watch(action="add", address=0x800XXXXX, description="player HP", size="halfword")` -- add a named watch
2. Play the game normally
3. `memory_watch(action="list")` -- check current values at any time (game continues running)
4. Optionally freeze the value: `memory_watch(action="add", address=0x800XXXXX, description="infinite HP", size="halfword", freeze=true)` -- the emulator writes the current value back every frame, preventing changes

**Tip:** Memory watches persist across pause/continue cycles. Remove them when done with `memory_watch(action="remove", address=0x800XXXXX)` to avoid unintended freezes.
