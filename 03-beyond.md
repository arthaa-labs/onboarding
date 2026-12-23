# Milestone 6: from the real world to simulation

Milestones 1–5 used scenes and robot data someone else made. Milestone 6 is about making them from real-world input, which is where Artha works:

```
 photo / video of a real place ──► sim-ready scene (USD) ──┐
                                                            ├──► robot rollouts in simulation
 human doing the task on video ──► robot training video ───┘
```

---

## 6. Real → sim: image, video, human demo

Use **your own** captures: your desk, a shelf, your hand picking up a bottle cap. Pick at least one track below for the floor, and aim to chain two for the stretch. These run on a GPU VM (an L4 is enough); give each tool its own env.

### 6a. Image → interactive scene: ACDC ([repo](https://github.com/cremebrule/digital-cousins), [paper](https://arxiv.org/abs/2410.07408))

One RGB image goes through captioning (GPT), boxes ([GroundingDINO](https://github.com/IDEA-Research/GroundingDINO)), masks ([SAM 2](https://github.com/facebookresearch/sam2)), depth ([Depth Anything V2](https://github.com/DepthAnything/Depth-Anything-V2)) and camera intrinsics (PerspectiveFields). Then CLIP and DINOv2 match each object to a [BEHAVIOR](https://behavior.stanford.edu/) asset, and the result is placed in an [OmniGibson](https://github.com/StanfordVL/OmniGibson) scene. It's a *digital cousin*: similar assets, not your exact objects.

**Details to pay attention to:**
- OmniGibson may crash at startup unless set to headless mode, and it can be sensitive to driver versions (it targets the one Isaac Sim 4.5 was validated on).
- Assets only rotate about the vertical axis, and the only relation supported is "on top of".
- There's a single collision pass and no correction loop.
- Wall detection can miss surfaces such as a kitchen backsplash, so wall cabinets may fail to mount.
- Re-captioning can drift: a cabinet may come back as a "refrigerator".

### 6b. Video → 3D geometry: VGGT ([repo](https://github.com/facebookresearch/vggt), [paper](https://arxiv.org/abs/2503.11651)) or Depth Anything 3 ([repo](https://github.com/ByteDance-Seed/Depth-Anything-3), [paper](https://arxiv.org/abs/2511.10647))

These give depth, camera poses and point clouds, but no objects, physics or articulation. To get to a sim scene: point cloud → clean and segment → mesh (Poisson / ball pivoting) → collision mesh → USD → Isaac.

**Details to pay attention to:** on a 24 GB L4, VGGT has been reported to handle about 150 images and run out of memory around 175. Stills may come out better than video frames. Geometry is missing wherever the capture is poor.

### 6c. Human video → robot video: Phantom ([repo](https://github.com/MarionLepert/phantom), [paper](https://arxiv.org/abs/2503.00779), [site](https://phantom-human-videos.github.io))

Hand tracking ([HaMeR](https://github.com/geopavlakos/hamer), 21 keypoints) gives an end-effector position (the midpoint of thumb tip and middle-finger tip) and a gripper width (thumb tip to index tip). Your arm is inpainted out, and a robot doing the same motion is rendered in MuJoCo/[robosuite](https://robosuite.ai/).

**Calibrate first.** Print a [ChArUco board](https://docs.opencv.org/4.x/df/d4a/tutorial_charuco_detection.html) and use OpenCV [`calibrateCamera`](https://docs.opencv.org/4.x/dc/dbb/tutorial_py_calibration.html) for intrinsics and `solvePnP` for the camera pose relative to the robot base you define. With Phantom's bundled camera parameters on a different camera, as few as 77 of 424 frames have been reported to pass its 5 cm error gate. With proper calibration (about 0.5 px reprojection error), most clips can reach zero failed frames.

**More details to pay attention to:**
- Other objects can get detected as "a hand".
- 1080p inpainting may run out of GPU memory; 720p is safer.
- Long clips may run out of host RAM unless frames are streamed to disk.
- Photo mode and video mode on the same phone give different intrinsics. Calibrate in the mode you record in.

### 6d. Video → video: Cosmos Transfer ([repo](https://github.com/nvidia/cosmos), [Transfer1 paper](https://research.nvidia.com/publication/2025-03_cosmos-transfer-1-world-world-transfer-adaptive-multi-control-physical-ai), [demo](https://youtu.be/R-lSM2hzmz0))

Showing a policy sim images instead of real ones, with everything else the same, has been reported to change its actions several-fold. World models such as Cosmos Transfer restyle sim renders to look real (or the other way round) while keeping the geometry. Try it on a milestone-5 failure video and ask whether the restyled version would have fooled the policy.

- **Floor:** one of 6a–6c run on your own capture, plus a written list of everything the output got wrong.
- **Stretch:** **your desk in Isaac Sim with π0.5 attempting a task in it.** Chain 6a or 6b into your milestone-5 setup. Or chain 6c into milestone 3: fine-tune on human demos converted to robot video.

---

## End of week demo (10 minutes)

Videos over slides. Show the artifacts the week produced:

1. **Your arm, two ways:** your IK script picking the cube next to SmolVLA in the same MuJoCo scene. Add the logged numbers that explain SmolVLA's behaviour, or its success rate if you fine-tuned it.
2. **Same arm, two simulators:** MuJoCo and Isaac Sim renders of your scene side by side, plus the differences you ran into.
3. **π0.5 in Arena:** a success-rate table for each variable you changed, plus one failure clip and your explanation of it.
4. **Real vs sim:** your photo or video next to what it became (an ACDC scene, a point cloud, or a robot video from Phantom), with your list of what it got wrong. If you reached the stretch goal, π0.5 attempting a task in your own desk scene.
5. **One debugging story:** the symptom, how you found the cause, and the fix.
6. **What you'd attack next**, and why.
