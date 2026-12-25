# Milestones 1–5: hands-on

Order matters, but pace doesn't: move as fast as you can. Each milestone has a **floor** (must do) and a **stretch** (aim for it). Everything here is built from public projects. You write the code yourself, and the **Details to pay attention to** notes point out issues that have been reported with these tools and can cost days if missed.

**The approach:** the robot model comes from online, and you build the scene yourself. Skip ready-made gym environments such as [Gymnasium-Robotics' Fetch](https://robotics.farama.org/envs/fetch/): their mocap control hides the robot (no IK, no joint motors). The model is **[SmolVLA](https://huggingface.co/docs/lerobot/smolvla)** (450M, from [LeRobot](https://github.com/huggingface/lerobot)), which runs on an Apple Silicon Mac (MPS) or an NVIDIA GPU. π0 and π0.5 need an NVIDIA GPU and come in at milestone 5.

```bash
mkdir -p ~/code/week1 && cd ~/code/week1          # your work goes here, outside this repo
python3.11 -m venv .venv && source .venv/bin/activate
pip install "mujoco==3.2.7" lerobot opencv-python imageio[ffmpeg]
git clone https://github.com/TheRobotStudio/SO-ARM100.git        # SO-101 MJCF + URDF + meshes: Simulation/SO101/
```

On macOS, anything using `mujoco.viewer.launch_passive` must run under `mjpython`, not `python`. Pin `mujoco==3.2.7` if you also use `gymnasium-robotics`: 3.3+ breaks its `set_joint_qpos`.

**Not on an Apple Silicon Mac?**
- **Intel Mac:** PyTorch stopped shipping Intel Mac builds after 2.2, so current LeRobot and SmolVLA won't install. Do milestones 1–2 locally. Set up the GPU VM from milestone 4 early, and run milestone 3 on it: render headless with `MUJOCO_GL=egl` and copy the mp4s back to watch them.
- **Windows:** work inside [WSL2](https://learn.microsoft.com/en-us/windows/wsl/install) with Ubuntu, not in native Windows. Ubuntu 24.04 ships Python 3.12, so install 3.11 (for example `uv python install 3.11`). Use `python`, not `mjpython`, which is macOS only. On Windows 11 the MuJoCo viewer window opens through WSLg.
  - **With an NVIDIA GPU:** install only the Windows NVIDIA driver, since [WSL gets CUDA from it](https://docs.nvidia.com/cuda/wsl-user-guide/index.html), and run milestone 3 locally. Don't install a Linux driver inside WSL.
  - **Without one:** run milestone 3 on the VM, as on an Intel Mac.
- **Isaac Sim** (milestones 4–5) runs on the VM on every laptop.

---

## 1. MuJoCo + SO-101: your own scene

> **Read first:** MuJoCo docs: [Overview](https://mujoco.readthedocs.io/en/stable/overview.html), [XML reference](https://mujoco.readthedocs.io/en/stable/XMLreference.html) (`body`, `joint`, `geom`, `camera`, `include`), [Python bindings](https://mujoco.readthedocs.io/en/stable/python.html). Robot files: [SO-ARM100 repo](https://github.com/TheRobotStudio/SO-ARM100).

Load `Simulation/SO101/so101_new_calib.xml` in `python -m mujoco.viewer` and drag every joint. Write down the six joint names (`shoulder_pan`, `shoulder_lift`, `elbow_flex`, `wrist_flex`, `wrist_roll`, `gripper`) and their ranges, in radians. Then write `my_scene.xml` that `<include>`s the robot and adds:
- a table whose top is flush with the robot base,
- a 2 cm cube with a `<freejoint/>`,
- a light,
- three cameras: top-down, front, and a **wrist camera** on the gripper body.

Render all three views to PNGs with `mujoco.Renderer`.

- **Floor:** top, front and wrist images all show the cube.
- **Stretch:** a seeded randomiser for cube pose, table texture and lighting.

**Details to pay attention to:**
- **A table above the base's zero can block `shoulder_pan`.** A table top at z = 0.055 has been reported to do this; z = 0 avoids it.
- **A wrist camera with identity orientation looks along the arm, not down.** The image may show two floating fingers and no table. Give the camera the same rotation as the gripper's frame site, and check the view direction numerically (`data.cam_xmat` after `mj_forward`).
- **There is no mainstream visual MJCF editor.** Expect to hand-edit XML; the viewer is a debugger, not an editor.

---

## 2. Your own controller: IK pick

> **Read first:**
> **FK:** joints → gripper position (`mj_forward`, then `data.site_xpos`). **IK:** gripper target → joints. For a 2-link planar arm the closed form has two answers (elbow up and elbow down):
> ```
> cos θ₂ = (x² + y² − L₁² − L₂²) / (2 L₁ L₂)
> θ₁ = atan2(y, x) − atan2(L₂ sin θ₂, L₁ + L₂ cos θ₂)
> ```
> For a real arm, take small steps with the Jacobian ([`mj_jacSite`](https://mujoco.readthedocs.io/en/stable/APIreference/APIfunctions.html)): `Δq = Jᵀ(JJᵀ + λ²I)⁻¹ Δx` (damped least squares).
> **PD:** SO-101's actuators are position servos, `τ = Kp(q* − q) − Kd q̇`. Send targets through `data.ctrl`. Never write `qpos` mid-episode: that teleports the arm and isn't physical.
> Depth if you need it: [Lynch & Park, *Modern Robotics*](https://hades.mech.northwestern.edu/index.php/Modern_Robotics), ch. 4–6 (free PDF and videos).

Write `my_ik_pick.py`: read the cube pose, move above it, descend, close the gripper, lift, and record an mp4 from each camera.

- **Floor:** the cube leaves the table.
- **Stretch:** it works across your randomised scenes, and you've written **50 episodes as a LeRobot dataset** (3 camera streams, `observation.state`, `action`, task string) using [LeRobot's dataset API](https://huggingface.co/docs/lerobot). You'll need it for milestone 3.

Count the hand-tuned numbers you needed (heights, gripper close value, step sizes). That brittleness is what learned policies are meant to remove.

---

## 3. A model drives the arm

> **Read first:** the [SmolVLA paper](https://arxiv.org/abs/2506.01844) and its [LeRobot docs page](https://huggingface.co/docs/lerobot/smolvla). SmolVLA's contract:
> - 3 camera slots at 256×256;
> - 6 joint values in **LeRobot units** (degrees, or −100…+100 % of each joint's range; gripper 0–100);
> - state and action normalised with the **training dataset's** mean and std;
> - an instruction string.
>
> It returns a chunk of absolute joint targets in those same units.

Run [`lerobot/smolvla_base`](https://huggingface.co/lerobot/smolvla_base) zero-shot in your scene: render the three cameras, build the observation, step the returned chunk through `data.ctrl`. The arm will barely move or will overshoot. **Find out why**: log the raw outputs against what reaches the actuators, layer by layer. Then try a community fine-tune, [`jccj/smolvla_pickup_cube_full_res`](https://huggingface.co/jccj/smolvla_pickup_cube_full_res) (trained on [this dataset](https://huggingface.co/datasets/jccj/so100_block_in_cup_at_home)), with its training prompt "pick up the wooden block and drop it in the cup."

- **Floor:** you can explain, with logged numbers, why the arm moves but doesn't pick.
- **Stretch:** **fine-tune SmolVLA on your 50 sim episodes** (use a GPU VM if your laptop is slow) and report pick success on held-out seeds. Reported results for this are scarce, so any non-zero number is worth sharing.
- **Side quest, if the physical SO-101 arms are free:** teleoperate leader → follower with `lerobot-teleoperate`, record with `lerobot-record`, and calibrate both arms first (`lerobot-calibrate`). See the [LeRobot SO-101 guide](https://huggingface.co/docs/lerobot/so101).

**Details to pay attention to**, roughly in the order they tend to show up:
1. **Units.** MuJoCo uses radians and LeRobot uses degrees or percent. `shoulder_pan`'s sign is flipped. The gripper is 0–100 %, not an angle.
2. **Silent unnormalisation.** After LeRobot moved normalisation out of the model, it has been reported that the stats were saved under `so100.buffer.action` while the postprocessor looked for `action`. Unnormalisation was then silently skipped, so outputs of about 1.0 became joint moves of about 0.01 ([lerobot #4415](https://github.com/huggingface/lerobot/issues/4415)). Feed a known value through the postprocessor and check that it changes.
3. **Home pose.** MJCF zero is mid-range. The training data's home is about [1.6°, 118.7°, 110.8°, 56.6°, −27.3°, 14 %], so a model started at MJCF zero sees an "impossible" pose and may over-correct into the table.
4. **Percent ≠ degrees.** In at least one community dataset, `wrist_flex` reads exactly 100 at a 95° stop. Map −100…+100 onto each joint's real limits.
5. **Cameras.** Fine-tunes bake in their camera placement. Swapping only the images, with the same joints and prompt, has been reported to change predictions by about 5×. Camera key names (`image`, `image2`, `image3`) don't mean the same view across community datasets.
6. **Zero-shot doesn't transfer.** The SmolVLA paper fine-tunes before every evaluation. Reports of an off-the-shelf checkpoint working in a new sim scene without fine-tuning on that scene's data are hard to find.

---

## 4. Isaac Sim on a GPU VM

> **Read first:** [Isaac Sim docs](https://docs.isaacsim.omniverse.nvidia.com/latest/index.html) ([pip install](https://docs.isaacsim.omniverse.nvidia.com/latest/installation/install_python.html), then "Import URDF") · [OpenUSD, UsdPhysics overview](https://openusd.org/dev/api/usd_physics_page_front.html) · [sample_scene.usda](sample_scene.usda): match each prim to the docs.

Isaac Sim needs an NVIDIA RTX GPU (an L4 works; an A100 doesn't, because it has no RT cores) on Linux. It won't run on a Mac. Ask the team for GCP project access, then create **your own** VM: [`g2-standard-8`](https://cloud.google.com/compute/docs/gpus) (1× L4), 250+ GB SSD, from the team's Isaac Sim 6.1 machine image, or a fresh Ubuntu image with `pip install isaacsim`. L4 capacity varies by zone, so try several.

Import the SO-101 **URDF** to USD, then build the milestone-1 scene in Python (table, cube, cameras, light) and render each camera. Load `sample_scene.usda` with your robot USD saved next to it as `so101_new_calib.usd`, render from `TopCamera`, then set its `clippingRange` to `(1, 1000000)` and render again.

- **Floor:** SO-101 + table + cube render and step in Isaac Sim; you've noted three MuJoCo vs Isaac differences you hit yourself.
- **Stretch:** the same IK script drives both simulators, with side-by-side renders.

**Details to pay attention to:**
- **Near clip.** A camera near clip of 1 m makes everything close to the camera invisible while physics says it exists. It has been reported to take many debugging rounds to find ([IsaacSim #752](https://github.com/isaac-sim/IsaacSim/issues/752)).
- **Importers.** The MJCF importer has been reported to produce zero visual meshes for SO-101, so prefer URDF. The URDF importer also marks `/visuals` invisible: turn them back on.
- **Lighting.** There's no default light; renders are black until you add one.
- **Render warm-up.** The renderer needs hundreds of `world.step(render=True)` calls before frames are valid.
- **Drives.** A robot with no joint drives slumps. Set PD drives and send targets; `set_joint_positions()` teleports.
- **Environments.** Installing LeRobot into Isaac's env downgrades packages Isaac pins. Keep a separate venv, or run the model in its own process.
- **VM hygiene.** Your own workspace and env on every VM, and never stop or delete a VM you didn't create.

---

## 5. A real task: Isaac Lab Arena + π0.5

> **Read first:** [IsaacLab-Arena README](https://github.com/isaac-sim/IsaacLab-Arena) · [Isaac Lab](https://github.com/isaac-sim/IsaacLab) · [openpi README](https://github.com/Physical-Intelligence/openpi) · [π0.5 paper](https://arxiv.org/abs/2504.16054) · [DROID dataset](https://droid-dataset.github.io/).

Install Arena on your VM following its README. Run its DROID pick-and-place experiment, where π0.5 puts a Rubik's cube in a bowl. Serve the π0.5-DROID checkpoint from openpi as a **remote policy** in its own Docker container, and have Arena call it over a socket. Keeping the two in separate processes avoids library-pin conflicts, which are common between these stacks.

- **Floor:** the pick-and-place runs. Change one variable (object, bowl, background HDRI, or camera pose via Arena's camera-extrinsics variation), rerun, and record the success rate plus one failure video.
- **Stretch:** pick one. (a) A sweep big enough to support a claim (≥ 20 episodes per arm), e.g. pinpoint the wrist-camera offset at which π0.5 breaks. (b) A **new Arena task** via `TaskBase` (scene, termination, events, metrics), with π0.5 attempting it.

**Reported results, to compare against:**
- Success is three predicates, 0.333 each: objects settled → object above a height → object on the destination. Find them in the task code.
- Across 27 episodes varying object, bowl and HDRI, π0.5-DROID (trained only on real robots) has been reported to succeed 19 times (70 %).
- Wrist camera offset: 10/10 at zero, then 16 failures in 20 from about 10 mm upward. Moving the exterior cameras reportedly didn't cause the same drop.
- π0.5's input is one exterior and one wrist image (224×224), 7 joints + gripper, and a prompt. Its output is 8-d joint targets. Backgrounds are HDRI photos on a dome light, not geometry.
