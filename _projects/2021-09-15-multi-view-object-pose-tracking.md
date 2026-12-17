---
layout: page
title: "Multi-view object pose tracking"
description: "Tracking where an object is, and how uncertain that is, while the robot is still far away."
img: assets/img/multi-view-track.jpg
importance: 4
permalink: /research/2021-09-15-multi-view-object-pose-tracking/
---

<div class="paper-head">
<p class="paper-title">Multi-view object pose distribution tracking for pre-grasp planning on mobile robots</p>
<p class="paper-authors">Lakshadeep Naik, Thorbjørn Mosekjær Iversen, Aljaz Kramberger, Jakob Wilm, Norbert Krüger</p>
<p class="paper-affiliation">IEEE International Conference on Robotics and Automation (ICRA), 2022</p>
<p class="paper-status"><span class="paper-award">Outstanding Manipulation Paper finalist</span></p>
<p class="paper-links">
<a href="https://findresearcher.sdu.dk/ws/portalfiles/portal/206261625/Multi_view_pose_distribution_tracking_ICRA2022_camera_ready_2_.pdf">Paper</a>
<a href="https://doi.org/10.1109/ICRA46639.2022.9812339">DOI</a>
<a href="https://www.youtube.com/watch?v=uRHkKGFxzLM">Talk</a>
<a href="{{ '/files/icra2022-ppt.pdf' | relative_url }}">Slides</a>
<a href="{{ '/files/icra2022-poster.pdf' | relative_url }}">Poster</a>
<a href="{{ '/research/2023-11-30-ycb-mm-dataset/' | relative_url }}">Dataset</a>
<a href="#bibtex">BibTeX</a>
</p>
</div>

If a robot knows an object's 6D pose while it is still approaching, it can plan a grasp that combines base and arm motion. From a distance the robot's own camera sees too little, so this framework **fuses fixed external cameras with the moving robot camera** and tracks the full pose distribution over time, including its several possible modes.

## Examples

Pick a sequence. Each shows the tracked pose distribution as the robot approaches.

<div class="clip-viewer">
<div class="ob-tabs" role="group" aria-label="Sequence">
<button type="button" data-id="1KYpknyz9I8" aria-pressed="true">Sequence 1</button>
<button type="button" data-id="_5iy8cGcwys" aria-pressed="false">Sequence 2</button>
<button type="button" data-id="8sStnKewb7k" aria-pressed="false">Sequence 3</button>
<button type="button" data-id="IfsQxMLLj0g" aria-pressed="false">Sequence 4</button>
</div>
<iframe src="https://www.youtube.com/embed/1KYpknyz9I8?autoplay=1&amp;mute=1&amp;loop=1&amp;playlist=1KYpknyz9I8&amp;controls=0" title="Tracking example" allowfullscreen></iframe>
</div>

An extended journal version, with the <a href="{{ '/research/2023-11-30-ycb-mm-dataset/' | relative_url }}">MY-MM dataset</a>, appeared in <a href="https://doi.org/10.3389/frobt.2025.1683931">Frontiers in Robotics and AI (2026)</a>.

<details class="paper-abstract">
<summary>Abstract</summary>
<p>The ability to track the 6D pose distribution of an object when a mobile manipulator robot is still approaching the object can enable the robot to pre-plan grasps that combine base and arm motion. However, tracking a 6D object pose distribution from a distance can be challenging due to the limited view of the robot camera. In this work, we present a framework that fuses observations from external stationary cameras with a moving robot camera and sequentially tracks it in time to enable 6D object pose distribution tracking from a distance. We model the object pose posterior as a multi-modal distribution which results in a better performance against uncertainties introduced by large camera-object distance, occlusions and object geometry.</p>
</details>

## BibTeX
{: #bibtex}

```bibtex
@inproceedings{naik2022multiview,
  title     = {Multi-view object pose distribution tracking for pre-grasp planning on mobile robots},
  author    = {Naik, Lakshadeep and Iversen, Thorbj{\o}rn Mosekj{\ae}r and Kramberger, Aljaz and Wilm, Jakob and Kr{\"u}ger, Norbert},
  booktitle = {IEEE International Conference on Robotics and Automation (ICRA)},
  year      = {2022},
  doi       = {10.1109/ICRA46639.2022.9812339}
}
```

<p class="paper-ack">This research was supported by the Innovation Fund Denmark in the context of the FacilityCobot project.</p>

<script>
document.querySelectorAll(".clip-viewer").forEach(function (v) {
  var frame = v.querySelector("iframe");
  v.querySelectorAll("button").forEach(function (b) {
    b.addEventListener("click", function () {
      v.querySelectorAll("button").forEach(function (x) { x.setAttribute("aria-pressed", x === b ? "true" : "false"); });
      var id = b.dataset.id;
      frame.src = "https://www.youtube.com/embed/" + id + "?autoplay=1&mute=1&loop=1&playlist=" + id + "&controls=0";
    });
  });
});
</script>
