---
layout: page
title: "OrthoBaSe: base-pose sequences from top-down views"
description: "Planning where a mobile manipulator should stop, and in which order, directly from top-down views of the scene."
img: assets/img/orthobase/card.jpg
importance: 0
permalink: /orthobase/
---

<div class="paper-head">
<p class="paper-title">OrthoBaSe: Learning Base-Pose Sequences for Multi-Object Mobile Manipulation from Top-Down Orthographic Scene Projections</p>
<p class="paper-authors">Lakshadeep Naik, Adam Fischer, Daniel Duberg, Danica Kragic</p>
<p class="paper-affiliation">Department of Robotics, Perception and Learning (RPL), KTH Royal Institute of Technology</p>
<p class="paper-status">arXiv preprint, 2026</p>
<p class="paper-links">
<a href="https://arxiv.org/abs/2612.20144">Paper (arXiv)</a>
<a href="{{ '/assets/video/orthobase/orthobase.mp4' | relative_url }}">Full video (2 min)</a>
<a href="#bibtex">BibTeX</a>
<!-- Add when available:
<a href="CODE_URL">Code</a>
-->
</p>
</div>

A mobile manipulator that has to pick up objects spread over several tables must decide **where to stop and in which order**. OrthoBaSe learns this directly from a top-down view of the scene: one network proposes where the robot could stand to grasp each object, and a second chooses which stop to make next.

<ul class="paper-facts">
<li><strong>23 / 23</strong> real scenes completed, against 20 for expected-cost solvers</li>
<li><strong>1–3%</strong> above the minimum route cost over the candidate stops, when feasibility is known</li>
<li><strong>0.5 s</strong> to replan after every stop</li>
</ul>

## Follow the robot

The plan below needs three stops for four cubes on two tables. Pick a stop to watch the robot drive there and grasp; it looks at the scene again and replans after each one.

<div class="stop-viewer" id="stop-viewer">
<div class="ob-tabs" role="group" aria-label="Stop">
<button type="button" data-stop="1" aria-pressed="true">Stop 1 · one cube</button>
<button type="button" data-stop="2" aria-pressed="false">Stop 2 · one cube</button>
<button type="button" data-stop="3" aria-pressed="false">Stop 3 · two cubes</button>
</div>
<video muted playsinline controls preload="metadata" poster="{{ '/assets/video/orthobase/stop1.jpg' | relative_url }}" src="{{ '/assets/video/orthobase/stop1.mp4' | relative_url }}"></video>
</div>

## Compare with baselines

Every method gets the same candidate stops and the same feasibility predictions. Choose a scene and a baseline to watch both plans unfold stop by stop; the numbered circles are stops in visiting order, and red arrows are failed grasp attempts.

<div class="ob-compare" id="ob-compare" data-base="{{ '/assets/img/orthobase/cmp/' | relative_url }}">
<div class="ob-tabs ob-scenes" role="group" aria-label="Scene">
<button type="button" data-scene="sim2" aria-pressed="true">Simulation · two tables</button>
<button type="button" data-scene="sim1" aria-pressed="false">Simulation · one table</button>
<button type="button" data-scene="real14" aria-pressed="false">Real scene A</button>
<button type="button" data-scene="real07" aria-pressed="false">Real scene B</button>
<button type="button" data-scene="real19" aria-pressed="false">Real scene C</button>
</div>
<div class="ob-panels">
<figure>
<div class="ob-tabs ob-methods" role="group" aria-label="Baseline">
<button type="button" data-method="dist" aria-pressed="true">Min-distance</button>
<button type="button" data-method="stops" aria-pressed="false">Min-stops</button>
<button type="button" data-method="vlm" aria-pressed="false">VLM</button>
</div>
<img class="ob-left" alt="Plan of the selected baseline" src="{{ '/assets/img/orthobase/cmp/sim2/dist.jpg' | relative_url }}">
</figure>
<figure>
<div class="ob-tabs" aria-hidden="true"><span class="ob-ours-label">OrthoBaSe (ours)</span></div>
<img class="ob-right" alt="Plan of OrthoBaSe" src="{{ '/assets/img/orthobase/cmp/sim2/ours.jpg' | relative_url }}">
</figure>
</div>
<div class="ob-steps">
<button type="button" class="ob-play">Play</button>
<input type="range" class="ob-slider" min="0" max="1" step="1" value="1" aria-label="Step">
<span class="ob-step-label"></span>
</div>
<p class="ob-note"></p>
</div>

In aggregate, OrthoBaSe fails fewer grasp attempts and needs fewer stops than the expected-cost solvers on real scenes, at the price of longer paths. Real scene C shows that trade-off.

## How it works

<figure class="paper-fig">
<img src="{{ '/assets/img/orthobase/overview.jpg' | relative_url }}" alt="Overview of the two stages on a scene with three objects over two decision steps" loading="lazy">
<figcaption><strong>Stage 1</strong> (an equivariant TransporterNet) predicts candidate base poses for each object from the top-down depth image, each with a calibrated probability that the grasp is feasible. <strong>Stage 2</strong> (a graph neural network trained with reinforcement learning) weighs travel cost, how many objects a stop covers and grasp confidence to pick the next stop. Both are trained only in simulation.</figcaption>
</figure>

<details class="paper-abstract">
<summary>Abstract</summary>
<p>Mobile manipulators must decide where to position their base and in which order to grasp objects distributed across one or more workspaces. Existing sequential planners rely on explicit object poses and accurate feasibility estimates, whereas visual base-placement methods address a single manipulation goal. We present OrthoBaSe, a two-stage framework that plans base-pose sequences from top-down orthographic scene projections. OrthoBaSe separates where the robot can manipulate from where it should go next: an equivariant TransporterNet predicts object-conditioned candidate poses and calibrated manipulation-feasibility probabilities, and a graph-based reinforcement learning policy selects stops by reasoning about navigation cost, overlapping object coverage, and observed outcomes. With ground-truth feasibility, OrthoBaSe achieves navigation costs within 1–3% of the candidate-set minimum while using fewer stops. Under prediction and base-placement errors, its standard and robustness-aware variants trade navigation efficiency against failed attempts. In an offline evaluation on 23 real-scene reconstructions, OrthoBaSe completes all scenes versus 20 for expected-cost solvers, with half as many failed attempts and fewer stops, but longer paths. We also demonstrate closed-loop execution on a real robot. Our results show that manipulation-oriented base-pose sequencing can be learned directly from top-down orthographic scene projections.</p>
</details>

## BibTeX
{: #bibtex}

```bibtex
@article{naik2026orthobase,
  title   = {OrthoBaSe: Learning Base-Pose Sequences for Multi-Object Mobile Manipulation from Top-Down Orthographic Scene Projections},
  author  = {Naik, Lakshadeep and Fischer, Adam and Duberg, Daniel and Kragic, Danica},
  journal = {arXiv preprint arXiv:2612.20144},
  year    = {2026}
}
```

<script>
(function () {
  function press(group, btn) {
    group.querySelectorAll("button").forEach(function (b) {
      b.setAttribute("aria-pressed", b === btn ? "true" : "false");
    });
  }

  // Follow the robot: one clip per stop, moving on to the next when a clip ends
  var sv = document.getElementById("stop-viewer");
  if (sv) {
    var video = sv.querySelector("video");
    var stopButtons = sv.querySelectorAll("button");
    var dir = video.getAttribute("src").replace(/stop1\.mp4.*$/, "");
    var showStop = function (n, autoplay) {
      press(sv, sv.querySelector('button[data-stop="' + n + '"]'));
      video.poster = dir + "stop" + n + ".jpg";
      video.src = dir + "stop" + n + ".mp4";
      video.dataset.stop = n;
      if (autoplay) video.play();
    };
    video.dataset.stop = "1";
    stopButtons.forEach(function (b) {
      b.addEventListener("click", function () { showStop(b.dataset.stop, true); });
    });
    video.addEventListener("ended", function () {
      var next = Number(video.dataset.stop) + 1;
      if (next <= stopButtons.length) showStop(next, true);
    });
  }

  // Baseline comparison. steps = number of step images per method (0 = final plan only)
  var cmp = document.getElementById("ob-compare");
  if (!cmp) return;
  var scenes = {
    sim2: { steps: { dist: 18, stops: 11, vlm: 9, ours: 8 }, note: "Ten objects on two tables with ten obstacles (simulation)." },
    sim1: { steps: { dist: 4, stops: 4, vlm: 4, ours: 4 }, note: "Five objects on one table with five obstacles (simulation)." },
    real14: { steps: { dist: 11, stops: 11, vlm: 7, ours: 6 }, note: "Five cubes on two tables (real scene). The feasibility predictions are confidently wrong at the lower table, and the expected-cost solvers use up their ten stops retrying there." },
    real07: { steps: { dist: 6, stops: 6, vlm: 6, ours: 4 }, note: "Five cubes on two tables (real scene)." },
    real19: { steps: { dist: 8, stops: 8, vlm: 6, ours: 5 }, note: "Five cubes on two tables (real scene). Here OrthoBaSe needs the fewest stops, but its route is the longest." }
  };
  var base = cmp.dataset.base;
  var left = cmp.querySelector(".ob-left");
  var right = cmp.querySelector(".ob-right");
  var slider = cmp.querySelector(".ob-slider");
  var stepsRow = cmp.querySelector(".ob-steps");
  var label = cmp.querySelector(".ob-step-label");
  var note = cmp.querySelector(".ob-note");
  var play = cmp.querySelector(".ob-play");
  var state = { scene: "sim2", method: "dist" };
  var timer = null;

  function file(method, count, step) {
    if (!count || step >= count - 1) return base + state.scene + "/" + method + ".jpg";
    var s = String(step);
    return base + state.scene + "/" + method + "_s" + (s.length < 2 ? "0" + s : s) + ".jpg";
  }

  function render() {
    var sc = scenes[state.scene];
    note.textContent = sc.note;
    if (sc.steps) {
      var nl = sc.steps[state.method];
      var nr = sc.steps.ours;
      var last = Math.max(nl, nr) - 1;
      slider.max = last;
      if (Number(slider.value) > last) slider.value = last;
      var v = Number(slider.value);
      left.src = file(state.method, nl, v);
      right.src = file("ours", nr, v);
      label.textContent = v >= last ? "Finished plans" : "After " + v + (v === 1 ? " stop" : " stops");
      stepsRow.hidden = false;
    } else {
      left.src = file(state.method, 0, 0);
      right.src = file("ours", 0, 0);
      stepsRow.hidden = true;
    }
  }

  function stop() {
    if (timer) { clearInterval(timer); timer = null; }
    play.textContent = "Play";
  }

  var calm = window.matchMedia("(prefers-reduced-motion: reduce)").matches;

  function start() {
    stop();
    slider.value = 0;
    render();
    play.textContent = "Pause";
    timer = setInterval(function () {
      if (Number(slider.value) >= Number(slider.max)) { stop(); return; }
      slider.value = Number(slider.value) + 1;
      render();
    }, 900);
  }

  // show the finished plans; animate unless the visitor prefers reduced motion
  function reset(animate) {
    stop();
    slider.value = slider.max = 99;
    render();
    if (animate && !calm && scenes[state.scene].steps) start();
  }

  cmp.querySelectorAll(".ob-scenes button").forEach(function (b) {
    b.addEventListener("click", function () {
      state.scene = b.dataset.scene;
      press(cmp.querySelector(".ob-scenes"), b);
      reset(true);
    });
  });
  cmp.querySelectorAll(".ob-methods button").forEach(function (b) {
    b.addEventListener("click", function () {
      state.method = b.dataset.method;
      press(cmp.querySelector(".ob-methods"), b);
      reset(true);
    });
  });
  slider.addEventListener("input", function () { stop(); render(); });
  play.addEventListener("click", function () {
    if (timer) { stop(); return; }
    start();
  });
  reset(false);
  if ("IntersectionObserver" in window && !calm) {
    var seen = new IntersectionObserver(function (entries) {
      if (entries[0].isIntersecting) { seen.disconnect(); start(); }
    }, { threshold: 0.6 });
    seen.observe(cmp.querySelector(".ob-panels"));
  }
})();
</script>
