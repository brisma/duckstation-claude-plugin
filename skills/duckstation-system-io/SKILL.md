---
description: "DuckStation system control, CD-ROM, controllers, save states, cheats, memory cards, game library, capture, shaders, and achievements. Use when managing discs, automating input, working with save states, cheats, or emulator settings."
---

# DuckStation System Control & I/O Tools

## System Control (4 tools)

| Tool | Parameters | Description |
|------|-----------|-------------|
| `boot_game(path, fast_boot?, start_paused?, force_software?)` | fast_boot=false, start_paused=false | Boot a disc image or PS-EXE |
| `reset()` | -- | Reset the system (warm reboot) |
| `shutdown_system(save_resume_state?)` | save_resume_state=true | Shut down the running system |
| `get_status(detail?)` | detail: basic\|full | System status (works even with no game loaded) |

**Detail levels for `get_status`:**
- `basic` (default) -- state (running/paused/shutdown), game title, serial, frame number, tick counter
- `full` -- adds game_path, region, speed, FPS, taints, latency, session time, boot mode

## Speed & Settings (3 tools)

| Tool | Parameters | Description |
|------|-----------|-------------|
| `set_speed(speed?, fast_forward?, turbo?, rewind?)` | speed=1.0 | Control emulation speed |
| `get_settings()` | -- | Read current emulator settings |
| `set_setting(section, key, value)` | section: GPU\|CPU\|Audio\|CDROM | Write a setting by section and key |

## CD-ROM / Disc (3 tools)

| Tool | Parameters | Description |
|------|-----------|-------------|
| `get_cdrom_state(detail?)` | detail: basic\|extended | CD-ROM drive status |
| `get_disc_info()` | -- | Disc track information and TOC |
| `disc_control(action, ...)` | action: insert\|eject\|switch\|list | Manage disc operations |

**Detail levels for `get_cdrom_state`:**
- `basic` (default) -- disc inserted, region, current track, seek position, drive state
- `extended` -- adds precise LBA position, MSF time, full track layout, sub-Q data, total disc size

**Actions for `disc_control`:**
- `insert` -- load disc image (requires `path`)
- `eject` -- remove current disc
- `switch` -- change disc in multi-disc playlist (use `index` or `direction`: next\|previous)
- `list` -- show all discs in current playlist

## Disc Filesystem (3 tools)

| Tool | Parameters | Description |
|------|-----------|-------------|
| `list_disc_files(path?, recursive?)` | path="/", recursive=false | List files on the disc filesystem |
| `read_disc_file(path)` | -- | Read a file from the disc (max 700 MB) |
| `read_disc_sectors(lba, count?)` | count=1 | Read raw 2352-byte sectors (max 4096 sectors, ~9.4 MB) |

## Controllers (6 tools)

| Tool | Parameters | Description |
|------|-----------|-------------|
| `press_button(button, slot?, duration_frames?)` | slot=0 | Press button (auto-release if duration specified) |
| `release_button(button, slot?)` | slot=0 | Release a held button |
| `set_analog(stick, x, y, slot?)` | stick: left\|right, range -1.0 to 1.0 | Set analog stick position |
| `get_controller_state(slot?)` | slot=0 | Read current button and analog state |
| `list_controllers()` | -- | List configured controller types per slot |
| `input_sequence(sequence, slot?)` | slot=0 | Execute timed multi-frame input sequence |

**Button names:** Cross, Circle, Square, Triangle, Up, Down, Left, Right, L1, L2, R1, R2, Start, Select, L3, R3.

**Input sequence format:** Array of steps, each with `buttons` (list of button names) and `duration_frames` (how many frames to hold). Empty buttons list = release all for that duration. Example:
```json
[
  {"buttons": ["Start"], "duration_frames": 5},
  {"buttons": [], "duration_frames": 30},
  {"buttons": ["Down"], "duration_frames": 5},
  {"buttons": ["Cross"], "duration_frames": 5}
]
```

## Save States (7 tools)

| Tool | Parameters | Description |
|------|-----------|-------------|
| `save_state(slot)` | slot: 1-10 | Save to numbered slot |
| `load_state(slot)` | slot: 1-10 | Load from numbered slot |
| `undo_load_state()` | -- | Revert to pre-load state (undo last load) |
| `list_save_states(serial?)` | -- | List available save states |
| `get_save_state_info(slot, serial?, global?)` | -- | Extended save state metadata |
| `get_save_state_screenshot(slot, serial?, global?)` | -- | Extract screenshot from save state |
| `delete_save_states(serial, include_resume?)` | -- | Delete all save states for a game |

## Cheats (9 tools)

| Tool | Parameters | Description |
|------|-----------|-------------|
| `list_cheats(type?)` | type: cheats\|patches\|all | List available cheats and patches |
| `get_cheat_status()` | -- | Active cheats summary |
| `get_cheat_details(name)` | -- | Full cheat details: body, author, description |
| `toggle_cheat(name, enabled?)` | -- | Enable or disable a cheat |
| `apply_cheat(name)` | -- | One-shot RAM write (does not persist) |
| `create_cheat(name, body, type?, activation?)` | type=gameshark, activation: manual\|end_frame | Create a new cheat code |
| `validate_cheat(body, type?)` | type=gameshark | Syntax-check a cheat code without applying |
| `import_cheats(content, format)` | format: duckstation\|pcsx\|libretro\|epsxe | Import cheats from text |
| `export_cheats(path)` | -- | Export all cheats to file |

## Memory Cards (6 tools)

| Tool | Parameters | Description |
|------|-----------|-------------|
| `get_memory_card_info(slot?)` | slot: 0\|1, default=0 | Free blocks, file count, file list |
| `read_memory_card_file(slot, filename)` | -- | Read a save file to temp path |
| `export_memory_card_save(slot, filename, output_path)` | -- | Export a single save to file |
| `import_memory_card_save(slot, input_path)` | -- | Import a save file onto the card |
| `delete_memory_card_file(slot, filename)` | -- | Delete a save file |
| `swap_memory_cards()` | -- | Swap slot 0 and slot 1 memory cards |

## Game Library (5 tools)

| Tool | Parameters | Description |
|------|-----------|-------------|
| `list_games(filter?, sort_by?, max_results?)` | max_results=100 | List games in library |
| `get_game_info(serial?, path?)` | -- | Detailed game information (includes cover path) |
| `refresh_game_list(invalidate_cache?)` | -- | Rescan game directories |
| `list_bios()` | -- | List available BIOS images |
| `get_bios_info(filename)` | -- | BIOS version and region details |

## Capture & Shaders (8 tools)

| Tool | Parameters | Description |
|------|-----------|-------------|
| `capture(action, path?)` | action: start\|stop\|status | Control video/audio recording |
| `list_shaders()` | -- | Available post-processing shaders |
| `get_shader_chain()` | -- | Current shader chain |
| `add_shader(shader_name)` | -- | Add shader to chain |
| `remove_shader(index)` | -- | Remove shader by pipeline stage index |
| `get_shader_options(index)` | -- | Get configurable shader options |
| `set_shader_option(index, option_name, value)` | -- | Set a shader option value |
| `take_screenshot(path?)` | -- | Capture current display output to file. Always returns `{path}` (auto-generated if omitted). |

## Hotkeys (2 tools)

| Tool | Parameters | Description |
|------|-----------|-------------|
| `list_hotkeys(category?)` | -- | List available hotkeys |
| `trigger_hotkey(name)` | -- | Simulate a hotkey press |

## Achievements

| Tool | Parameters | Description |
|------|-----------|-------------|
| `get_achievements_state(detail?)` | detail: basic\|full | RetroAchievements state |

**Detail levels:**
- `basic` (default) -- login status, game ID, hardcore mode, rich presence
- `full` -- adds game metadata, achievement list, detailed login info
