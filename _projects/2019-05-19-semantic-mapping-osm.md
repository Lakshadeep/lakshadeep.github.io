---
layout: page
title: "OpenStreetMap for indoor robot navigation"
description: "Using digital navigation maps such as OpenStreetMap for robots that navigate inside buildings."
img: assets/img/osm-icra19.jpeg
importance: 7
permalink: /research/2019-05-19-semantic-mapping-osm/
---

<div class="paper-head">
<p class="paper-title">Semantic mapping extension for OpenStreetMap applied to indoor robot navigation</p>
<p class="paper-authors">Lakshadeep Naik, Sebastian Blumenthal, Nico Huebel, Herman Bruyninckx, Erwin Prassler</p>
<p class="paper-affiliation">IEEE International Conference on Robotics and Automation (ICRA), 2019</p>
<p class="paper-links">
<a href="https://lirias.kuleuven.be/retrieve/536321">Paper</a>
<a href="https://ieeexplore.ieee.org/abstract/document/8793641">IEEE Xplore</a>
<a href="{{ '/files/icra2019-poster.pdf' | relative_url }}">Poster</a>
<a href="#bibtex">BibTeX</a>
</p>
</div>

People navigate with maps that say what things are: corridors, doors, elevators. This work gives robots the same kind of map by **extending OpenStreetMap with the semantic, topological and geometric information a robot needs indoors**, while staying compatible with standard grid-based motion planners.

## See it in use

<div class="clip-viewer">
<div class="ob-tabs" role="group" aria-label="Video">
<button type="button" data-id="aBvui9Fne4s" aria-pressed="true">Multi-floor cart transport</button>
<button type="button" data-id="zrewX6l_O8Q" aria-pressed="false">Semantic navigation</button>
</div>
<iframe src="https://www.youtube.com/embed/aBvui9Fne4s" title="Demonstration video" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>
</div>

- **Multi-floor cart transport.** The map is used to move carts between floors in the ROPOD project.
- **Semantic navigation, a proof of concept.** Knowledge in the map selects and configures the perception and motion control components, turning navigation into a sequence of smaller perception and control problems whose assumptions are continuously monitored.

<details class="paper-abstract">
<summary>Abstract</summary>
<p>In this work a graph-based, semantic mapping approach for indoor robotics applications is presented, which is extending OpenStreetMap (OSM) with robotic-specific, semantic, topological, and geometrical information. Models are introduced for basic indoor structures such as walls, doors, corridors, elevators, etc. The architectural principles support composition with additional domain and application-specific knowledge. As an example, a model for an area is introduced, and it is explained how this can be used in navigation. A key advantage of the proposed graph-based map representation is that it allows exploiting the hierarchical structure of the graphs. Finally, the compatibility of the approach with existing, grid-based motion planning algorithms is shown.</p>
</details>

## BibTeX
{: #bibtex}

```bibtex
@inproceedings{naik2019osm,
  title     = {Semantic mapping extension for OpenStreetMap applied to indoor robot navigation},
  author    = {Naik, Lakshadeep and Blumenthal, Sebastian and Huebel, Nico and Bruyninckx, Herman and Prassler, Erwin},
  booktitle = {IEEE International Conference on Robotics and Automation (ICRA)},
  pages     = {3839--3845},
  year      = {2019}
}
```

<p class="paper-ack">This research was funded by the European Union's Horizon 2020 ROPOD project.</p>

<script>
document.querySelectorAll(".clip-viewer").forEach(function (v) {
  var frame = v.querySelector("iframe");
  v.querySelectorAll("button").forEach(function (b) {
    b.addEventListener("click", function () {
      v.querySelectorAll("button").forEach(function (x) { x.setAttribute("aria-pressed", x === b ? "true" : "false"); });
      frame.src = "https://www.youtube.com/embed/" + b.dataset.id + "?autoplay=1";
    });
  });
});
</script>
