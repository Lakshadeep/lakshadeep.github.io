---
layout: page
title: "MY-MM: multi-view pose tracking dataset"
description: "A dataset for benchmarking object pose tracking while a mobile robot is still approaching the object."
img: assets/img/mymm-dataset.jpg
importance: 3
permalink: /research/2023-11-30-ycb-mm-dataset/
---

<div class="paper-head">
<p class="paper-title">MY-MM: Multi-view YCB object pose tracking dataset for Mobile Manipulation</p>
<p class="paper-authors">Lakshadeep Naik, Thorbjørn Mosekjær Iversen, Jakob Wilm, Norbert Krüger</p>
<p class="paper-affiliation">Described in our article in Frontiers in Robotics and AI, 2026</p>
<p class="paper-links">
<a href="https://nextcloud.sdu.dk/index.php/s/eQitCanx9ztLZwg">Download</a>
<a href="https://github.com/Lakshadeep/mymm-utils">Tools on GitHub</a>
<a href="https://doi.org/10.3389/frobt.2025.1683931">Paper</a>
<a href="#bibtex">BibTeX</a>
</p>
</div>

Accurate object poses are usually only available once a robot is close to the object, which is why navigation and manipulation are done one after the other. MY-MM makes it possible to measure **how well poses can be estimated while the robot is still driving towards the object**, using the robot's own camera together with fixed cameras in the room.

<ul class="paper-facts">
<li><strong>100</strong> sequences with ground-truth 6D poses</li>
<li><strong>10</strong> YCB objects with different shapes and textures</li>
<li><strong>3</strong> cameras per sequence: the robot's eye-in-hand camera and two external ones</li>
</ul>

## Explore the sequences

<div class="clip-viewer">
<div class="ob-tabs" role="group" aria-label="Example">
<button type="button" data-id="h5z4iLnnCkk" aria-pressed="true">Example 1</button>
<button type="button" data-id="Tls1xaX39j0" aria-pressed="false">Example 2</button>
<button type="button" data-id="J9P8sZl5gvo" aria-pressed="false">Example 3</button>
<button type="button" data-id="K0-RsRDUglI" aria-pressed="false">Example 4</button>
</div>
<iframe src="https://www.youtube.com/embed/h5z4iLnnCkk?autoplay=1&amp;mute=1&amp;loop=1&amp;playlist=h5z4iLnnCkk&amp;controls=0" title="Dataset example" allowfullscreen></iframe>
</div>

## What is in it

- **Views that change during the approach.** The eye-in-hand camera sees little of the object at first and more as the robot gets closer; the external cameras keep the same view throughout.
- **Occlusions.** Objects can become hidden behind others as the robot moves, so the robot has to use its motion to get a better view.
- **Everything needed to fuse the cameras.** For each sequence: the object's 6D pose in the robot camera frame, both external views, the transformations between all cameras at every time step, and the intrinsic calibration of each camera.

<details class="paper-abstract">
<summary>Why another dataset?</summary>
<p>Existing real-world object pose benchmarks, such as the YCB-Video dataset, mostly consist of short single-camera sequences without significant changes in the object's view. The camera is positioned very close to the objects, as if the robot were already in place to grasp. MY-MM fills that gap for mobile manipulation, with about ten sequences per object.</p>
</details>

## BibTeX
{: #bibtex}

```bibtex
@article{naik2026multiview,
  title   = {Multi-view object pose distribution tracking for pre-grasp planning on mobile robots},
  author  = {Naik, Lakshadeep and Iversen, Thorbj{\o}rn Mosekj{\ae}r and Wilm, Jakob and Kr{\"u}ger, Norbert},
  journal = {Frontiers in Robotics and AI},
  volume  = {12},
  year    = {2026},
  doi     = {10.3389/frobt.2025.1683931}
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
