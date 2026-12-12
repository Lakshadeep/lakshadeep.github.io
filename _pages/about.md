---
layout: about
title: about
permalink: /
subtitle: Robot learning for mobile manipulation

profile:
  align: right
  image: prof_pic.jpg
  image_circular: false # crops the image to make it circular
  more_info: >
    <p>KTH Royal Institute of Technology</p>
    <p>Stockholm, Sweden</p>

selected_papers: true # includes a list of papers marked as "selected={true}"
social: true # includes social icons at the bottom of the page

announcements:
  enabled: false # set to true and add files to _news/ to show a news list
  scrollable: true
  limit: 5

latest_posts:
  enabled: false
  scrollable: true
  limit: 3
---

Hi, I am Lakshadeep. I am a postdoctoral researcher in the [Department of Robotics, Perception and Learning (RPL)](https://www.kth.se/is/rpl) at [KTH Royal Institute of Technology](https://www.kth.se/en) with [Prof. Danica Kragic](https://www.kth.se/profile/dani). Previously, I completed my PhD at [SDU Robotics](https://www.sdu.dk/en/forskning/sdurobotics), Faculty of Engineering, University of Southern Denmark with [Prof. Norbert Krueger](https://portal.findresearcher.sdu.dk/en/persons/norbert), where I focused on perception and planning for mobile manipulation.

My research focuses on mobile robots that create the conditions for successful manipulation by positioning themselves to make tasks observable and achievable. I pursue this through robot learning, combining reinforcement learning and behavior cloning, in two connected directions:

- **Scene-level decision making:** learning where to position the robot and which tasks to perform next, considering how these decisions affect navigation, perception, and manipulation.
- **Whole-body visuomotor policies:** learning to coordinate the robot's base, arms, and cameras to gather useful visual information and perform manipulation, adapting its movements as the task and scene change.


## research in action
{: .section-heading}

<!-- Clips and stills live in assets/video/robots/. Videos are short, silent loops. -->
<div class="robot-strip">
<figure class="robot-tile">
<video autoplay muted loop playsinline preload="metadata" poster="{{ '/assets/video/robots/kth-grasp.jpg' | relative_url }}?v={{ site.time | date: '%s' }}"><source src="{{ '/assets/video/robots/kth-grasp.mp4' | relative_url }}?v={{ site.time | date: '%s' }}" type="video/mp4"></video>
<figcaption><a href="{{ '/orthobase/' | relative_url }}">Sequential mobile manipulation</a></figcaption>
</figure>
<figure class="robot-tile">
<video autoplay muted loop playsinline preload="metadata" poster="{{ '/assets/video/robots/kth-observer-arm.jpg' | relative_url }}?v={{ site.time | date: '%s' }}"><source src="{{ '/assets/video/robots/kth-observer-arm.mp4' | relative_url }}?v={{ site.time | date: '%s' }}" type="video/mp4"></video>
<figcaption>Whole-body active perception</figcaption>
</figure>
<figure class="robot-tile">
<video autoplay muted loop playsinline preload="metadata" poster="{{ '/assets/video/robots/kth-teleop.jpg' | relative_url }}?v={{ site.time | date: '%s' }}"><source src="{{ '/assets/video/robots/kth-teleop.mp4' | relative_url }}?v={{ site.time | date: '%s' }}" type="video/mp4"></video>
<figcaption>VR whole-body teleoperation</figcaption>
</figure>
<figure class="robot-tile">
<video autoplay muted loop playsinline preload="metadata" poster="{{ '/assets/video/robots/yumi-tray.jpg' | relative_url }}?v={{ site.time | date: '%s' }}"><source src="{{ '/assets/video/robots/yumi-tray.mp4' | relative_url }}?v={{ site.time | date: '%s' }}" type="video/mp4"></video>
<figcaption>Bimanual mobile table clearing</figcaption>
</figure>
<figure class="robot-tile">
<video autoplay muted loop playsinline preload="metadata" poster="{{ '/assets/video/robots/sdu-mobile-manipulator.jpg' | relative_url }}?v={{ site.time | date: '%s' }}"><source src="{{ '/assets/video/robots/sdu-mobile-manipulator.mp4' | relative_url }}?v={{ site.time | date: '%s' }}" type="video/mp4"></video>
<figcaption><a href="{{ '/research/2023-12-17-pre-grasp-approaching/' | relative_url }}">Cafeteria table-clearing robot</a></figcaption>
</figure>
<figure class="robot-tile">
<video autoplay muted loop playsinline preload="metadata" poster="{{ '/assets/video/robots/smooth.jpg' | relative_url }}?v={{ site.time | date: '%s' }}"><source src="{{ '/assets/video/robots/smooth.mp4' | relative_url }}?v={{ site.time | date: '%s' }}" type="video/mp4"></video>
<figcaption><a href="{{ '/research/2021-02-15-drink-serving-robot/' | relative_url }}">Drink-serving robot</a></figcaption>
</figure>
<figure class="robot-tile">
<video autoplay muted loop playsinline preload="metadata" poster="{{ '/assets/video/robots/plant-watering.jpg' | relative_url }}?v={{ site.time | date: '%s' }}"><source src="{{ '/assets/video/robots/plant-watering.mp4' | relative_url }}?v={{ site.time | date: '%s' }}" type="video/mp4"></video>
<figcaption><a href="{{ '/research/2021-09-01-distributed-agency-in-hri/' | relative_url }}">Plant-watering robot</a></figcaption>
</figure>
<figure class="robot-tile">
<video autoplay muted loop playsinline preload="metadata" poster="{{ '/assets/video/robots/ropod-cart.jpg' | relative_url }}?v={{ site.time | date: '%s' }}"><source src="{{ '/assets/video/robots/ropod-cart.mp4' | relative_url }}?v={{ site.time | date: '%s' }}" type="video/mp4"></video>
<figcaption><a href="{{ '/research/2019-05-19-semantic-mapping-osm/' | relative_url }}">Logistics cart transport robot</a></figcaption>
</figure>
</div>
<script>
  // Respect the reduced-motion setting: show the clips paused, with controls.
  if (window.matchMedia("(prefers-reduced-motion: reduce)").matches) {
    document.querySelectorAll(".robot-strip video").forEach(function (v) {
      v.removeAttribute("autoplay");
      v.pause();
      v.controls = true;
    });
  }
</script>
