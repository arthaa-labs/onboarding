# Artha Labs: your first week

**By the end of the week:** you can take a photo of a real table, turn it into a simulation scene, run a robot model in it, and score the result. Along the way you'll run into, and then get past, most of the well-known pitfalls of this stack.

That's a lot for one week. It's meant to be. Plan your own days, move fast, and treat every milestone below as the floor, not the goal. Each one has a **stretch** goal: aim for it every time. The more stretch goals you reach, the better the week went.

**How to work:**
- **Theory is just-in-time.** Read [01-concepts.md](01-concepts.md) first (2–3 hours). After that, each milestone opens with a short **Read first** box. Read that, build, then go deeper only where you got stuck.
- **Set your own goal every morning.** Write one ambitious, checkable goal for the day in your tab of the team's working doc ("π0.5 runs in a scene I built from my own photo"). In the evening, write what happened, with numbers. Missing an ambitious goal is fine. Setting a safe one isn't.
- **Push through failures, then ask.** Most of the useful lessons in this stack come from runs that fail: units, cameras, normalisation, near-clip planes. Spend an hour digging into a failure, then ask. The same failure has often been reported before.

---

## The week's milestones

| # | Milestone | Floor (must do) | Stretch (aim for this) | Doc |
|---|---|---|---|---|
| **0** | Just enough concepts | Read the concepts page (plus the talk deck, if you have it) | Explain the camera → model → controller → motor loop to someone in 2 minutes, from memory | [01-concepts.md](01-concepts.md) |
| **1** | MuJoCo + SO-101 | Your own scene (table, cube, 3 cameras) renders | Randomise cube pose and lighting per episode | [02-hands-on.md §1](02-hands-on.md) |
| **2** | Your own controller | IK script picks the cube | 50 scripted episodes recorded as a LeRobot dataset | [02-hands-on.md §2](02-hands-on.md) |
| **3** | A model drives the arm | SmolVLA runs; you can explain with logged numbers why it fails | **Fine-tune SmolVLA on your 50 sim episodes and get non-zero pick success**. Reported results for this are scarce | [02-hands-on.md §3](02-hands-on.md) |
| **4** | Isaac Sim on a GPU VM | SO-101 + your scene running in Isaac Sim | Your MuJoCo scene ported to USD, side-by-side renders | [02-hands-on.md §4](02-hands-on.md) |
| **5** | A real task: Isaac Lab Arena + π0.5 | `droid_pnp` runs; one variable changed | A sweep big enough to say something (≥ 20 episodes), or a **new Arena task** of your own | [02-hands-on.md §5](02-hands-on.md) |
| **6** | Real → sim | One photo or video of yours → a sim artifact (ACDC scene / VGGT point cloud / Phantom robot video) | **Your desk in Isaac Sim with π0.5 attempting a task in it** | [03-beyond.md §6](03-beyond.md) |
| **7** | Graders | A predicate grader and a model grader scoring your milestone-5 rollouts | Measure agreement with Arena's predicates; close the loop (grade → fix scene → rerun) | [03-beyond.md §7](03-beyond.md) |

**Friday:** give a 10-minute demo to the team. Show what you got working, the best failure you found, and what you'd attack next.

---

## Optional reading

Everything you need for the exercises is in this folder plus public docs. These add context:

| What | Where | Use it for |
|---|---|---|
| **AI in Robotics: From Thinking to Doing** (talk deck) | Ask the team for it. *(Link to be added once the deck is final.)* | The big picture: milestone 0 |
| **Artha thesis** | Internal: ask the team for access | Why the company exists |
| **The team's working doc** | Internal: ask the team for access | Raw notes behind every "Details to pay attention to" note |
| **Lynch & Park, *Modern Robotics*** | [Book, PDF and videos](https://hades.mech.northwestern.edu/index.php/Modern_Robotics) | FK, Jacobians, IK |
| **Stanford *Principles of Robot Autonomy II*** | [Course site](https://web.stanford.edu/class/cs237b/) | Grasping, manipulation, RL for control |

Every paper, repo and doc linked from the milestones is also collected in [LINKS.md](LINKS.md).

## Ground rules

- **Shared GPU VMs:** your own workspace and env on every VM. Never install into another track's env, and never stop or delete a VM you didn't create.
- **Leave the live `/sim` deployment alone.** Robot companies may be using it.
- **Write it down.** Every run gets a line in your tab: command, result, numbers, and a video path.
