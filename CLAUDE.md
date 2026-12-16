# CLAUDE.md

Guidance for Claude Code in this repository.

## Start here
- **Read [HANDOFF.md](HANDOFF.md) first.** It has the current status, the open items and the next steps. Keep it updated when something changes.
- [README.md](README.md) explains how to run things. [NOTES.md](NOTES.md) holds the recorded demo, the sim-to-real gaps and the open measurements.
- **Goal:** build the FR3 pick-and-place in MuJoCo, then run the same policy on the lab's real arm.

## Repository rules
- **Public repo:** github.com/Kvasili/testing-franka, branch `main`. Commit or push only when the user asks.
- **Never commit or publish `videos/` without asking.** It holds ~97 MB of raw lab data: teleoperation videos, the robot log `states.csv`, Scaniverse scans whose `.obj` headers contain GPS coordinates, and photos. `.gitignore` excludes it.
- **MuJoCo Menagerie is not part of this repo.** `scene.py` reads it from the existing clone at `../mujoco-lab/mujoco_menagerie`, or from `$MUJOCO_MENAGERIE` (see `requirements.txt`). Don't copy it in, and don't edit it: it's read-only reference assets.
- **This folder used to be `mujoco-lab/testing-franka`** (moved out on 2026-12-15, fresh git history). `mujoco-lab/` is a sibling folder; leave its `mujoco_menagerie/` where it is.

## Environment
- **Machine:** macOS on Apple Silicon. Conda env `claude-work` (Python 3.11); `requirements.txt` pins `mujoco==3.17.0`, `numpy`, `matplotlib`.
- **Interpreter:** in non-interactive runs, use `~/miniconda3/envs/claude-work/bin/python`.
- **Viewer:** anything that opens the interactive viewer needs `mjpython` (in the same `bin/`). `--no-viewer` runs work with `python`.
- **Conda:** don't accept Anaconda's ToS or edit `~/.condarc` without asking. Create envs with `--override-channels -c conda-forge`.

## Commands (run from inside this folder; the modules import each other as `import scene`)
```
python run_experiment.py --no-viewer --trials 20 --randomize
mjpython run_experiment.py --scenario s2          # one trial in the viewer
python run_experiment.py --list-scenarios
python replay_states.py --no-viewer               # replay the recorded lab demo + table clearance
python make_table_map.py                          # redraw scenarios/table_map.png
```

## Structure
- **`scene.py`:** builds the model with `MjSpec`: Menagerie `franka_fr3/fr3.xml` plus the Panda `hand.xml` attached to the flange at `HAND_YAW` (−45°), a `tcp` site at `TCP_OFFSET`, the platform, the table (a flight case), the block and a visual-only target pad.
  - **Frames:** the world frame is the robot base frame (libfranka "O" frame, origin at the bottom of the base). The table top is at `TABLE_TOP_Z` (+0.03 m), not 0, so heights must be offset by it.
  - **Lab values** are grouped at the top of the file, tagged measured / estimated / verified. Keep new ones there.
  - **`HOME_Q`** is Franka's standard ready pose. Real recordings start there, and it defines yaw 0.
  - **Model details:** the FR3 keyframes are deleted because the extra block freejoint changes the `qpos` size. Arm and hand bodies have `gravcomp = 1` to mimic the FR3 firmware.
- **`robot.py`:** the abstract `Robot` interface (`move_to`, `open_gripper`, `close_gripper`, `get_object_pose`, `tcp_position`).
  - `MujocoRobot` implements it: 6-DoF DLS IK on a scratch `MjData`, cosine-eased straight-line Cartesian moves.
  - `FrankaRobot` is a placeholder for the real arm (planned: franky / libfranka).
- **`policy.py`:** `pick_and_place()` uses only the `Robot` interface, so the same code must run in sim and on hardware. Don't put MuJoCo calls in the policy.
- **`replay_states.py`:** kinematic replay of a real recording (`videos/OneDrive_1_12-9-2026/states.csv`) in the sim scene, plus a table-clearance report. The log's `base_T_ee` is the TCP in the base frame and matches the sim FK exactly.
- **Fingers:** the real hand has soft fin-ray fingers, which aren't modelled. `gripper_width` reads ~0 while holding the cube, and the fingertips reach ~8.5 cm (estimate) below the standard TCP. See `NOTES.md`, "Sim-to-real gaps".
- **Scenarios:** `scenarios/*.json` hold the cube start and target in the TABLE frame: cm from the case's near-right corner, axes parallel to the base frame.
  - `scenario.py` loads and validates them; `scene.table_to_base()` converts.
  - `run_experiment.py --scenario <name|prefix|path>` picks one (default: its `SCENARIO` variable).
  - `make_table_map.py` redraws `scenarios/table_map.png` from the same files and constants. Rerun it after changing scenarios or the layout.
- **`run_experiment.py`:** N trials; success = block resting on the table within 2 cm of the target. `--randomize` moves the block start by up to ±2 cm and turns it by up to ±30°.
