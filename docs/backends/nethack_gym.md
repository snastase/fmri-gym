# NetHack Gym curricula

The `nethack_gym` backend's curricula play NetHack 3.6.0 through the standalone `nethack-gym` Gymnasium environment, using the NetHackDS fork's native menus, character creation and tiles. `levels/classic.json` retains permadeath; `levels/modern.json` revives the character at a floor-entry checkpoint after death. Each file contains one turn-based game phase, with a 1,800 s block and campaign continuation enabled. These are full adventures rather than individual navigation tasks.

The backend uses the same run loop, rig configuration, triggers and logger as the other games.

## Installation

The `nethack_gym` extra installs the standalone `nethack-gym` PyPI package. Its distribution includes the engine source, tiles and fonts; compile the engine explicitly before playing. Linux and macOS builds need `cc` and `make`; macOS users need the Xcode command line tools. Note the game must be built before playing.

```bash
uv sync --extra nethack-gym
uv run nethack-gym-build
```

## Keys

The action space is `Discrete(8)`. Each value in the phase's `controls` is an action index including gameplay, native prompts and menu navigation:

| action | meaning | supplied keyboard binding | suggested GMPD3 binding |
|---|---|---|---|
| 0 | up | UP | left stick up |
| 1 | right | RIGHT | left stick right |
| 2 | down | DOWN | left stick down |
| 3 | left | LEFT | left stick left |
| 4 | confirm; pick up during gameplay | Z | A |
| 5 | cancel; search during gameplay | X | B |
| 6 | commands; press again for the on-screen keyboard | C | X |
| 7 | inventory during gameplay | V | Y |

Name entry, character selection and additional NetHack commands use the native prompts and on-screen keyboard. Directions select entries; Confirm activates them. The four movement actions are cardinal directions; a diagonal move can be entered through the on-screen keyboard. Keep instruction text consistent with the phase's bindings.

`is_turn_based: true` makes the game advance when a user presses mapped control. The user may navigate a menu without consuming a dungeon turn.

The supplied Classic and Modern curricula use keyboard bindings. For GMPD3 play, use a rig whose inputs include `current_designs_gamepad3`, calibrate its stick using the same checkout, and `*-GMPD3-stick-nav.json` curricula.

## Start, continue and resume

Start a new Modern adventure from the repository root:

```bash
uv run nigym play --subject sub-01 --ses 1 --run 1 \
  --rig configs/examples/rigs/laptop.json \
  --curriculum configs/curricula/nethack_gym/levels/modern.json \
  --dummy-trigger --new-campaign
```

For the next run, keep the same subject, curriculum path and rig data root, use the appropriate session/run numbers, and omit `--new-campaign`:

```bash
uv run nigym play --subject sub-01 --ses 1 --run 2 \
  --rig configs/examples/rigs/laptop.json \
  --curriculum configs/curricula/nethack_gym/levels/modern.json \
  --dummy-trigger
```

This restores the latest campaign checkpoint and starts a fresh block timer. To finish an interrupted curriculum with its previously elapsed block time retained, use `--resume`:

```bash
uv run nigym play --subject sub-01 --ses 1 --run 2 \
  --rig configs/examples/rigs/laptop.json \
  --curriculum configs/curricula/nethack_gym/levels/modern.json \
  --dummy-trigger --resume
```

| option | starting point | block timing |
|---|---|---|
| `--new-campaign` | new character and adventure | fresh |
| neither flag | latest saved campaign | fresh |
| `--resume` | interrupted curriculum and its unfinished episode | previous elapsed block time retained |

`--new-campaign` and `--resume` cannot be combined. A completed curriculum has no remaining portion to resume; continuing an adventure into another full block uses neither flag. `--duration` separately sets the new run's time budget. `--dummy-trigger` is for testing: it bypasses experimenter/scanner waits and advances key-dismissed instructions. For acquisition, choose the actual rig and omit it; it does not disable configured trigger outputs.

## Save states

A checkpoint contains the episode's original random seed, reset options and complete controller-action history, together with the game mode and engine/frontend fingerprints. Restoration resets the environment with that seed and replays the actions internally, displaying the reconstructed final state. Longer histories take longer to restore, and compatible engine and frontend code must be retained for old checkpoints.

Stop normally through the runner's quit control (`Ctrl` + `Esc`) so the block can close and record its final checkpoint. Campaign lookup requires the latest started block to have closed cleanly; a crashed or incomplete latest block is reported rather than silently replaced with an older save. Missing checkpoints and ended Classic episodes also require explicit handling or a new campaign.

The final `block_end` event contains two encoded checkpoints:

| field | meaning |
|---|---|
| `extra.state` | exact state when the block ended |
| `extra.continuation_state` | playable continuation point; normally identical to `state`, but after a confirmed native Save and exit it points to just before initiating that save |

New campaign-enabled runs prefer `continuation_state`; interrupted-curriculum `--resume` uses `state`. After NetHack's own Save and exit, continue with neither flag. The checkpoint values are serialized data compressed with zlib and encoded as Base64, not hashes or filenames. Their deserialization uses Python pickle, so load only trusted recordings.

## Levels
NetHack is one continuous adventure through a dungeon with multiple floors, rather than a series of separate levels. Your character, inventory, and progress carry between floors.

The files in levels/ select the game mode, not a particular dungeon floor:
- `classic.json` uses permanent death: dying ends the adventure.
- `modern.json` revives your character at a floor-entry checkpoint after death.
A run can end partway through the adventure. Continuing the saved campaign in a later run returns you to where you left off.

## Curricula

| file | plays |
|---|---|
| `levels/classic.json` | full NetHack with permadeath and campaign continuation while the character remains alive |
| `levels/modern.json` | full NetHack with floor-entry revival and campaign continuation |

The two curricula are separate campaign identities, and checkpoints cannot be restored into a different game mode.
