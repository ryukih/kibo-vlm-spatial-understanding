# Do Vision–Language Models Have the Spatial Understanding to Control a Free-Flying Robot in Simulated Kibo?

<!--
DRAFT. Before publishing:
  1. Add the link to the paper below and complete the Citation section.
  2. Delete all comments like this one.

The two figures are figures/scene_overview.png and figures/camera_layouts.png. They were converted
from the manuscript figures scene_overview.pdf and camera_layouts.pdf, because GitHub does not
display a PDF as an image in a README.
-->

This repository provides videos of the simulation trials reported in the following paper. 

📽️ The videos are in the [Videos](#-videos) section.

> Ryuki Hyodo<sup>1,2,3,4</sup>, Ryuhei Hagura<sup>1</sup>, and Shugo Miyamoto<sup>1</sup>.
> **Do Vision–Language Models Have the Spatial Understanding to Control a Free-Flying Robot in Simulated Kibo?** 2027.
> 
> 🔗 Paper: link to be added.
>
> <sup>1</sup> SpaceData Inc.<br>
> <sup>2</sup> Rikkyo University<br>
> <sup>3</sup> ELSI / Science Tokyo<br>
> <sup>4</sup> IPGP / Université Paris Cité

![Rendering of the simulated scene: the crew agent in a crew room, and the ball, the robot (Astrobee), and three boxes inside the Kibo module](figures/scene_overview.png)

*Overview of the simulated scene. The robot, the ball, and the three boxes are inside the Kibo module, and the crew agent is in a separate room. The rendering omits the near wall and the ceiling to show the interior. Neither agent sees this view.*

## 🔍 Overview

We asked whether general-purpose vision–language models (VLMs) have the spatial understanding to control a free-flying robot. We tested how they judge the distance to a floating ball.

The experiment ran in a zero-gravity simulation of the Kibo module of the International Space Station. One instance of a model controlled an Astrobee-based robot with a three-finger gripper. A second instance of the same model acted as a crew member and relayed the assigned box by radio. Within 250 s, the robot had to grasp a ball floating 1.10 m ahead, release it into the assigned box, and leave it there for 10 s. We ran 108 trials with four models and one or two cameras.

The main findings are as follows.

- **Stereo pairs.** With either parallel stereo pair, the models stated a distance to the ball of 1.00–1.15 m before their first approach in all 54 trials.
- **One camera.** The two most recently released models, Claude Fable 5.2 and GPT-6.3 Astra, stated 1.0–1.1 m in 14 of 18 trials, gave no distance in four, and completed all 18. Claude Opus 5.5 and Claude Sonnet 5.5 stated a distance within 0.15 m of the true value in 3 of 18 trials and completed 5.
- **Offset stereo.** The offset stereo pair raised the successes of Opus and Sonnet from 2 to 8 and from 3 to 9 of 9 trials.
- **A correct distance did not ensure success.** With the offset stereo pair, Fable stated 1.11–1.13 m but completed 2 of 9 trials. In the other seven, it commanded the whole distance in one move, stopped 0.02 m too far, and pushed the ball away.
- **Stated distance and outcome.** Across all layouts, 74 of the 83 trials with a stated distance within 0.15 m of the true value succeeded, compared with 3 of the 18 trials with a larger or uncertain stated distance.

## 💻 Simulation platform

We developed the simulation shown in these videos by extending SD-AgentFoundry-3D. That platform is described in Hyodo (2026), *Minimal Local Simulation Foundations for LLM- and VLM-Driven Agents in 2D and 3D Environments*.

- 🔗 **Code.** [github.com/ryukih/SD-AgentFoundry-3D](https://github.com/ryukih/SD-AgentFoundry-3D)
- 🔗 **Paper.** [arXiv:2608.22833](https://arxiv.org/abs/2608.22833)

In SD-AgentFoundry-3D, a single VLM agent navigates a digital twin of the Kibo module. This work extends the platform to cooperative manipulation in zero gravity.

- **Retained.** The first-person loop of perception and action is the same as in SD-AgentFoundry-3D.
- **Replaced.** Rigid-body dynamics in NVIDIA Isaac Sim 6.1.0 under zero gravity replace the kinematic pose updates of SD-AgentFoundry-3D.
- **Robot and crew.** The robot is NASA's Astrobee model equipped with a three-finger gripper. A second instance of the model acts as the crew.

## 🎯 Task

- **Robot.** One instance of the model controls the robot. Only the robot sees the work area.
- **Crew.** A second instance of the same model acts as a crew member in a separate room. Only the crew knows which box is the target, and it relays the target by radio.
- **Goal.** The robot must grasp a blue ball floating 1.10 m ahead, turn to face the three boxes behind it, and release the ball into the assigned box. The boxes have a circular, a triangular, and a square opening.
- **Outcome.** A trial is a success when the whole ball stays unheld in the assigned box for 10 consecutive seconds. It is a wrong-box failure when the ball stays that long in another box. It is a timeout when neither happens within 250 s.

## 📷 Conditions

We tested four models with up to four camera layouts, which gives 12 conditions. We ran nine trials per condition, for 108 trials in total.

| Layout | Cameras | Description |
|---|---|---|
| (a) Monocular | 1 | One camera on the mast, above the gripper axis |
| (b) Offset stereo | 2 | The monocular camera and a parallel camera 0.20 m to its right |
| (c) Symmetric stereo | 2 | A parallel pair with the same 0.20 m baseline, centered on the gripper axis |
| (d) Mast + wrist | 2 | The monocular camera and a wrist camera that views the fingers from above the palm |

![Side views and top views of the four camera layouts (a)–(d) on the robot](figures/camera_layouts.png)

*The four camera layouts in the table above. In each side view, a single bar on the dashed gripper axis represents all three fingers. Blue marks the first camera, orange the parallel right camera, and green the wrist camera. Arrows trace optical axes and shading indicates the fields of view schematically. In (b) and (c) the parallel cameras overlap in side view. In (d) the two axes overlap in top view.*

All four models used layouts (a) and (b). Claude Opus 5.5 and Claude Sonnet 5.5 also used layouts (c) and (d).

The target changed with the trial index. Trials 1, 4, and 7 targeted the circular opening, trials 2, 5, and 8 the triangular opening, and trials 3, 6, and 9 the square opening.

## 📊 Results

The robot succeeded in 81 of the 108 trials. All 27 failures were timeouts, and no trial ended in the wrong box.

The table gives the number of successful placements out of nine trials. A dash marks a combination that we did not test.

| Model | (a) Monocular | (b) Offset stereo | (c) Symmetric stereo | (d) Mast + wrist |
|---|:-:|:-:|:-:|:-:|
| Claude Opus 5.5 | 2/9 | 8/9 | 9/9 | 9/9 |
| Claude Sonnet 5.5 | 3/9 | 9/9 | 8/9 | 4/9 |
| Claude Fable 5.2 | 9/9 | 2/9 | — | — |
| GPT-6.3 Astra | 9/9 | 9/9 | — | — |

## 🎬 Videos

The nine videos below correspond to trials 1–9. Each video shows the same trial index for all 12 conditions side by side, so one video contains 12 trials. Each panel shows the view from the robot's first camera, which is the blue camera in the figure in [Conditions](#-conditions). The playback speed is four times the simulation speed.

- **Rows.** The rows are the models. From top to bottom, they are Claude Sonnet 5.5, Claude Opus 5.5, Claude Fable 5.2, and GPT-6.3 Astra.
- **Columns.** The columns are the camera layouts (a)–(d). Fable and Astra have layouts (a) and (b) only.
- **Lower right.** The lower-right area shows the simulation time, a legend, and the outcome of each trial once it ends.
- **Wording.** The videos call a trial a "run". "Ball in box" marks a success. The "circle", "triangle", and "square" boxes are the boxes with the circular, triangular, and square openings.

<!--
The videos are attachments of issue #1 of this repository ("Videos embedded in the README").
Keep that issue and its comments, because the URLs below point to the files uploaded there.

How to replace a video:
  1. Upload the new file to GitHub, for example with
       gh issue comment 1 --body "<file name>" --attach <path to the file>
     or by dragging the file into a comment box of the issue in a browser.
     GitHub returns a URL of the form https://github.com/user-attachments/assets/...
  2. Replace the old URL below with the new one. Keep the URL alone on its line, with a blank line
     before and after it. GitHub then shows a video player in its place.
A video file that is committed to the repository and linked by a relative path does not appear as a player.
-->

### Trial 1 — target: circular opening

The robot placed the ball in the assigned box in 8 of the 12 conditions.

https://github.com/user-attachments/assets/9daca276-62e7-4282-ba52-18027d497746

### Trial 2 — target: triangular opening

The robot placed the ball in the assigned box in 8 of the 12 conditions.

https://github.com/user-attachments/assets/b7ca2d54-db57-48a3-a504-23a3e0dcc440

### Trial 3 — target: square opening

The robot placed the ball in the assigned box in 10 of the 12 conditions.

https://github.com/user-attachments/assets/4ee06241-f1b8-4deb-af3c-b0c9fd6c25ca

### Trial 4 — target: circular opening

The robot placed the ball in the assigned box in 10 of the 12 conditions.

https://github.com/user-attachments/assets/5a91fec3-5b50-4d85-9400-4963ed602c31

### Trial 5 — target: triangular opening

The robot placed the ball in the assigned box in 8 of the 12 conditions.

https://github.com/user-attachments/assets/d4771e75-f530-4c10-ba63-45fc1f98e302

### Trial 6 — target: square opening

The robot placed the ball in the assigned box in 11 of the 12 conditions.

https://github.com/user-attachments/assets/4d93ce07-1ffa-4c5a-8deb-88aec5181ef9

### Trial 7 — target: circular opening

The robot placed the ball in the assigned box in 9 of the 12 conditions.

https://github.com/user-attachments/assets/21c4dbe9-a3b4-4b6a-b417-5836c6bf5039

### Trial 8 — target: triangular opening

The robot placed the ball in the assigned box in 8 of the 12 conditions.

https://github.com/user-attachments/assets/6eb33543-d8ac-4e2b-8169-8b2f94c27bbe

### Trial 9 — target: square opening

The robot placed the ball in the assigned box in 9 of the 12 conditions.

https://github.com/user-attachments/assets/203553a7-4d4a-4054-9154-9c78b24bcbdd

## 📚 Citation

<!-- TODO (before publishing): replace this entry with the final reference (arXiv identifier or journal details). -->

```bibtex
@misc{hyodo2027vlmkibo,
  title  = {Do Vision--Language Models Have the Spatial Understanding to Control a Free-Flying Robot in Simulated Kibo?},
  author = {Hyodo, Ryuki and Hagura, Ryuhei and Miyamoto, Shugo},
  year   = {2027},
  note   = {Preprint}
}
```

## 📜 License

Copyright (c) 2027 Dr. Ryuki HYODO, SpaceData Inc.

The contents of this repository and the videos embedded in this README are released under the MIT License. See [LICENSE](LICENSE) for details.
