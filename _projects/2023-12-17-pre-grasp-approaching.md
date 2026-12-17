---
layout: page
title: "Pre-grasp approaching on mobile robots"
description: "Choosing the base pose and arm configuration while the robot is still approaching, so that grasping takes less time."
img: assets/img/ral-pre-grasp.jpg
importance: 2
permalink: /research/2023-12-17-pre-grasp-approaching/
---

<div class="paper-head">
<p class="paper-title">Pre-grasp approaching on mobile robots: a pre-active layered approach</p>
<p class="paper-authors">Lakshadeep Naik, Sinan Kalkan, Norbert Krüger</p>
<p class="paper-affiliation">IEEE Robotics and Automation Letters (RA-L), 2024</p>
<p class="paper-links">
<a href="https://portal.findresearcher.sdu.dk/files/253491726/RAL24-pre-grasp-approaching.pdf">Paper</a>
<a href="https://doi.org/10.1109/LRA.2024.3358077">DOI</a>
<a href="https://github.com/Lakshadeep/pre-grasp-approaching">Code</a>
<a href="https://www.youtube.com/watch?v=e1W-owaG_I4">Video</a>
<a href="#bibtex">BibTeX</a>
</p>
</div>

Mobile manipulation is usually done in two separate steps: drive, then grasp. This work lets the robot prepare the grasp **while it is still approaching**, by learning a suitable base pose and pre-grasp arm configuration even though the object's pose is still uncertain.

<iframe src="https://www.youtube.com/embed/e1W-owaG_I4" title="Supplementary video for the RA-L paper" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>

## How it works

- **Layered learning.** A reinforcement learning policy first learns base poses for grasping, then pre-grasp arm configurations, which guides exploration and keeps learning sample-efficient.
- **Dense rewards from what was already learned.** A predictor network trained on the learned base poses provides dense rewards that speed up learning of the arm configuration.

<details class="paper-abstract">
<summary>Abstract</summary>
<p>In Mobile Manipulation (MM), navigation and manipulation are generally solved as subsequent disjoint tasks. Combined optimization of navigation and manipulation costs can improve the time efficiency of MM. However, this is challenging as precise object pose estimates, which are necessary for such combined optimization, are often not available until the later stages of MM. Moreover, optimizing navigation and manipulation costs with conventional planning methods using uncertain object pose estimates can lead to failures and hence requires re-planning. Hence, in the presence of object pose uncertainty, pre-active approaches are preferred. We propose a pre-active approach for determining the base pose and pre-grasp manipulator configuration to improve the time efficiency of MM. We devise a Reinforcement Learning (RL) based solution that learns suitable base poses for grasping and pre-grasp manipulator configurations using layered learning that guides exploration and enables sample-efficient learning. Further, we accelerate learning of pre-grasp manipulator configurations by providing dense rewards using a predictor network trained on previously learned base poses for grasping.</p>
</details>

## BibTeX
{: #bibtex}

```bibtex
@article{naik2024pregrasp,
  title   = {Pre-grasp approaching on mobile robots: a pre-active layered approach},
  author  = {Naik, Lakshadeep and Kalkan, Sinan and Kr{\"u}ger, Norbert},
  journal = {IEEE Robotics and Automation Letters},
  year    = {2024},
  doi     = {10.1109/LRA.2024.3358077}
}
```

<p class="paper-ack">This research was supported by the Innovation Fund Denmark in the context of the FacilityCobot project.</p>
