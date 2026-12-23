# Milestone 0: just enough concepts

Budget about 2–3 hours. If you have the *AI in Robotics: From Thinking to Doing* deck (ask the team for it), go through its sections on the classical stack, VLAs, world models, data and simulation. Then spend 1 h on this page. Then go straight to [02-hands-on.md](02-hands-on.md).

You don't need to master any of this before starting. Each hands-on step has a short **Read first** box that adds detail when you need it.

---

## 1. The loop

```
 cameras + joint state ──► MODEL ──► action chunk ──► controller ──► joint targets ──► PD loop ──► motors
        ▲                  ~5–15 Hz                   (IK / OSC)       ~50–200 Hz        ~1 kHz        │
        └───────────────────────── the world moves; the cameras see the result ──────────────────────┘
```

In simulation, a physics engine stands in for the motors and the world, and a renderer stands in for the cameras. Everything else stays the same.

## 2. Model families, in one table

| Family | In → out | Examples |
|---|---|---|
| **VLM** | image + text → text | [PaliGemma](https://arxiv.org/abs/2407.07726), [Qwen3-VL](https://github.com/QwenLM/Qwen3-VL). Used as planners and to judge task success |
| **VLA** | images + instruction + joint state → **actions** | [SmolVLA](https://arxiv.org/abs/2506.01844) (450M, runs on a Mac), [π0](https://arxiv.org/abs/2410.24164) / [π0.5](https://arxiv.org/abs/2504.16054) / [π1](https://www.physicalintelligence.company/), [GR00T](https://github.com/NVIDIA/Isaac-GR00T) |
| **World model** | state + action → **next frames** | [Cosmos](https://github.com/nvidia/cosmos), [Genie 3](https://deepmind.google/discover/blog/genie-3-a-new-frontier-for-world-models/), [V-JEPA 2](https://arxiv.org/abs/2506.09985) |
| **World action model** | predicts future video **and** actions | [DreamZero](https://arxiv.org/abs/2602.15922), [GR00T 2](https://research.nvidia.com/labs/gear/gr00t-2/), π1 |
| **Reward model** | video + instruction → progress / success score | [Robometer](https://robometer.github.io), [TOPReward](https://arxiv.org/abs/2602.19313) |

Most VLAs output a **chunk** of continuous actions (about the next 1 s), not one step at a time.

## 3. The layers that drive a robot

| Layer | Rate | Does |
|---|---|---|
| Planner (VLM) | ~1–10 Hz | Task → sub-tasks ("grasp the handle") |
| Policy (VLA) | ~5–200 Hz | Sub-task + images → action chunk |
| Controller | ~1 kHz | Action → torques (PD, IK, OSC) |

In many sim setups, the policy runs as a **server** in its own process or container, and the simulator calls it. That's the same shape as a real robot calling a remote model.

## 4. What the model outputs

| Action type | Example | Converted by |
|---|---|---|
| Joint positions | SmolVLA: 6 joint targets for SO-101 | PD controller |
| End-effector (hand) pose / delta | [LIBERO](https://libero-project.github.io/), [Phantom](https://phantom-human-videos.github.io) | **Inverse kinematics** → joints → PD |

*Forward kinematics:* joints → hand position (one answer). *Inverse kinematics:* hand position → joints (zero, two or many answers). You'll write an IK solver in milestone 2.

## 5. Cameras

Monocular (one RGB image, no depth), **stereo** (two images, depth from disparity), **RGB-D** (measured depth), egocentric (head-worn). On an arm, the usual setup is one **exterior** camera plus one **wrist** camera. Policies memorise where the cameras were during training: moving π0.5's wrist camera by about 1 cm has been reported to break a task it otherwise solves 10/10 times.

## 6. Scene files

**[URDF](https://wiki.ros.org/urdf)** describes one robot. **[MJCF](https://mujoco.readthedocs.io/en/stable/XMLreference.html)** describes a whole MuJoCo world. **[USD](https://openusd.org/release/intro.html)** is a scene graph (geometry, lights, cameras) plus physics schemas; it's Isaac Sim's format. Skim [sample_scene.usda](sample_scene.usda) now. It's about 50 lines.

## 7. Ways to control a robot (and the data each produces)

**Scripted** (your code) · **teleoperated** (a human with a leader arm or VR: the best training data) · **model-controlled** (the policy: rollouts to evaluate) · **human video** (cheap, needs converting to robot actions) · **sim-generated** (unlimited, but there's a gap to reality). You'll do the first three this week and convert human video in milestone 6.

## 8. Where Artha fits

Training a robot model mirrors training an LLM: pre-train on video, then fine-tune on teleop demos, then RL. RL and large-scale evaluation need **simulation environments that match the real world**. Artha builds those: sim-ready scenes from images and video, and robot training data from human video.

---

**Reading list:** browse it during the week, don't front-load it.
- [OpenUSD, UsdPhysics overview](https://openusd.org/dev/api/usd_physics_page_front.html): USD's physics schemas (milestone 4).
- [Lynch & Park, *Modern Robotics*](https://hades.mech.northwestern.edu/index.php/Modern_Robotics), ch. 4–6: FK, Jacobians, IK (milestone 2, as needed).
- [Stanford *Principles of Robot Autonomy II* (AA274B)](https://web.stanford.edu/class/cs237b/): grasping and manipulation lectures, then RL for control, when you need them.
