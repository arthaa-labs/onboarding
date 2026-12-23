# Links

Everything referenced in this repo, grouped by topic.

## Talk

- *AI in Robotics: From Thinking to Doing* (deck): link to be added once it's final.

## Foundations

- [Lynch & Park, *Modern Robotics*](https://hades.mech.northwestern.edu/index.php/Modern_Robotics): book, PDF and videos (FK, Jacobians, IK: ch. 4–6)
- [Stanford *Principles of Robot Autonomy II*](https://web.stanford.edu/class/cs237b/): grasping, manipulation, RL for control

## Models

| Model | Links |
|---|---|
| SmolVLA | [paper](https://arxiv.org/abs/2506.01844) · [LeRobot docs](https://huggingface.co/docs/lerobot/smolvla) · [`smolvla_base`](https://huggingface.co/lerobot/smolvla_base) · [jccj fine-tune](https://huggingface.co/jccj/smolvla_pickup_cube_full_res) |
| π0 / π0.5 / π1 | [π0 paper](https://arxiv.org/abs/2410.24164) · [π0.5 paper](https://arxiv.org/abs/2504.16054) · [openpi](https://github.com/Physical-Intelligence/openpi) · [Physical Intelligence](https://www.physicalintelligence.company/) |
| GR00T / GR00T 2 | [Isaac-GR00T](https://github.com/NVIDIA/Isaac-GR00T) · [GR00T 2](https://research.nvidia.com/labs/gear/gr00t-2/) |
| VLMs | [PaliGemma](https://arxiv.org/abs/2407.07726) · [Qwen3-VL](https://github.com/QwenLM/Qwen3-VL) |
| World models | [Cosmos](https://github.com/nvidia/cosmos) · [Genie 3](https://deepmind.google/discover/blog/genie-3-a-new-frontier-for-world-models/) · [V-JEPA 2](https://arxiv.org/abs/2506.09985) |
| World action models | [DreamZero](https://arxiv.org/abs/2602.15922) · [GR00T 2](https://research.nvidia.com/labs/gear/gr00t-2/) |
| Reward models | [Robometer](https://robometer.github.io) ([LeRobot](https://huggingface.co/docs/lerobot/robometer), [paper](https://arxiv.org/abs/2603.02115)) · [TOPReward](https://arxiv.org/abs/2602.19313) ([LeRobot](https://huggingface.co/docs/lerobot/topreward)) |

## Simulation and robots

- MuJoCo: [overview](https://mujoco.readthedocs.io/en/stable/overview.html) · [XML reference](https://mujoco.readthedocs.io/en/stable/XMLreference.html) · [Python](https://mujoco.readthedocs.io/en/stable/python.html) · [API functions](https://mujoco.readthedocs.io/en/stable/APIreference/APIfunctions.html)
- [SO-ARM100 / SO-101 robot files](https://github.com/TheRobotStudio/SO-ARM100) · [LeRobot SO-101 guide](https://huggingface.co/docs/lerobot/so101)
- [LeRobot](https://github.com/huggingface/lerobot) · [docs](https://huggingface.co/docs/lerobot)
- Isaac Sim: [docs](https://docs.isaacsim.omniverse.nvidia.com/latest/index.html) · [pip install](https://docs.isaacsim.omniverse.nvidia.com/latest/installation/install_python.html) · [near-clip issue #752](https://github.com/isaac-sim/IsaacSim/issues/752)
- [Isaac Lab](https://github.com/isaac-sim/IsaacLab) · [IsaacLab-Arena](https://github.com/isaac-sim/IsaacLab-Arena)
- [GCP GPU machine types](https://cloud.google.com/compute/docs/gpus)
- Formats: [URDF](https://wiki.ros.org/urdf) · [MJCF](https://mujoco.readthedocs.io/en/stable/XMLreference.html) · [OpenUSD intro](https://openusd.org/release/intro.html) · [UsdPhysics](https://openusd.org/dev/api/usd_physics_page_front.html)
- Benchmarks and data: [LIBERO](https://libero-project.github.io/) · [DROID](https://droid-dataset.github.io/) · [Gymnasium-Robotics Fetch](https://robotics.farama.org/envs/fetch/) · [robosuite](https://robosuite.ai/)
- Known bug: [lerobot #4415](https://github.com/huggingface/lerobot/issues/4415) (silent unnormalisation)

## Real → sim

- ACDC: [repo](https://github.com/cremebrule/digital-cousins) · [paper](https://arxiv.org/abs/2410.07408) · [BEHAVIOR](https://behavior.stanford.edu/) · [OmniGibson](https://github.com/StanfordVL/OmniGibson)
- Perception pieces: [GroundingDINO](https://github.com/IDEA-Research/GroundingDINO) · [SAM 2](https://github.com/facebookresearch/sam2) · [Depth Anything V2](https://github.com/DepthAnything/Depth-Anything-V2) · [HaMeR](https://github.com/geopavlakos/hamer)
- VGGT: [repo](https://github.com/facebookresearch/vggt) · [paper](https://arxiv.org/abs/2503.11651)
- Depth Anything 3: [repo](https://github.com/ByteDance-Seed/Depth-Anything-3) · [paper](https://arxiv.org/abs/2511.10647)
- Phantom: [repo](https://github.com/MarionLepert/phantom) · [paper](https://arxiv.org/abs/2503.00779) · [site](https://phantom-human-videos.github.io)
- Camera calibration (OpenCV): [ChArUco](https://docs.opencv.org/4.x/df/d4a/tutorial_charuco_detection.html) · [calibrateCamera](https://docs.opencv.org/4.x/dc/dbb/tutorial_py_calibration.html)
- Cosmos Transfer: [repo](https://github.com/nvidia/cosmos) · [Transfer1 paper](https://research.nvidia.com/publication/2025-03_cosmos-transfer-1-world-world-transfer-adaptive-multi-control-physical-ai) · [demo video](https://youtu.be/R-lSM2hzmz0)

## Evaluating simulation

- [REALM](https://arxiv.org/abs/2512.19562): do sim benchmark scores hold up on real robots?
- [GAUGE](https://arxiv.org/abs/2608.05948): physical fidelity of simulators and video world models against real measurements
