# HANDOFF: where the project stands (read this first in a new session)

Last updated: 2026-12-15. For how to run things see [README.md](README.md); for the recorded demo, gaps and measurements see [NOTES.md](NOTES.md).

Location: `~/Documents/postdoc/Claude_tutorial/testing-franka`. It became its own folder and repo (github.com/Kvasili/testing-franka, public) on 2026-12-15; before that it was `mujoco-lab/testing-franka`. It reads MuJoCo Menagerie from `../mujoco-lab/mujoco_menagerie`, or from `$MUJOCO_MENAGERIE`.

## Goal
Build an FR3 pick-and-place of a 4 cm cube in MuJoCo, then run the same `policy.py` on the lab's real arm. Work here has been paused since 2026-12-11 (last commit) while the UR3e project (`../testing-ur3e`) moved ahead. That project already has a calibrated sim and a policy running on the real robot, and is a good template for the next steps here.

## The setup
- **Arm:** the lab's **right FR3 arm**, mounted upright on a Clearpath mobile base (30 cm platform).
- **Hand:** a standard Franka Hand body with soft **fin-ray fingers**, which aren't modelled.
- **Table:** a black flight case, 47 × 78 cm, top at +3 cm in the base frame, estimated at x ≈ 0.30-0.77 m and centred on y ≈ 0.
- **Lab material from 2026-12-08** in `videos/` (git-ignored): a teleoperated demo (two cameras plus the robot log `states.csv`), two Scaniverse scans and photos.

## What is done
- **Simulation:** FR3 + Panda hand from Menagerie, case, cube and target pad. The scripted `pick_and_place()` works in sim, and the four scenarios s1-s4 are in table cm.
- **Replay of the lab demo** (`replay_states.py`): the logged `base_T_ee` matches the sim FK exactly, which confirms `HAND_YAW` −45° and `TCP_OFFSET` 0.1034. In the demo the fingers stayed ≥ 86 mm from the case top.
- **Sim-to-real gaps documented in NOTES.md:** finger length and the grasp check, the tilted grasp in the demo, and the placeholder platform footprint.

## Open items (from the lab)
- **Case position relative to the robot base:** its distance to the near edge (estimated 0.30 m) and how it's centred left/right. A frame check like testing-ur3e's (`calibration/`, `check_frames.py`) would measure this properly.
- **Mount face:** confirm the arm's mounting face is the top of the 30 cm platform.
- **Fin-ray finger geometry:** ideally the CAD/STL files.
- **Cube:** mass and material.
- **The original `states.csv` export:** the copy here was re-saved by a spreadsheet app, which rounded the timestamps.
- **Driving the real arm:** the lab PC's OS and real-time kernel, the libfranka/firmware versions, network/SSH access, and lab permission. The plan is franky/libfranka on the lab's real-time Linux PC; the Mac can't run the 1 kHz loop.

## Next steps
1. Get the open measurements above into the tagged block at the top of `scene.py`. Consider porting testing-ur3e's frame-check approach: measure a few points with the robot, then fit the frame.
2. Implement `FrankaRobot` in `robot.py` (franky). It needs a grasp check that works with fin-ray fingers, because "width > 0.005" doesn't.
3. Add a dry-run / `--execute` runner like testing-ur3e's `run_on_robot.py`, then run slowly with someone at the stop button.
4. Log every change the real robot needs: that's the experiment's result.
