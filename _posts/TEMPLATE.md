---
layout: post
author: Erika's Husband
title: "TITLE"
published: false # delete this line (or set to true) to publish
---

<!--
  TEMPLATE: copy this file to _posts/YYYY-MM-DD-1.md, then delete the parts you don't need.
  Jekyll never publishes this file because its name has no date.
  Image widths: 100% for the top image, 75% for most images, 60-65% for smaller ones.
-->

<figure style="text-align: center;">
	<img src="{{ "assets/images/IMAGE_NAME.JPEG" | relative_url }}" alt="ALT TEXT" style="max-width:100%; height:auto;">
	<figcaption style="font-style: italic; font-size: 0.9em; text-align: center;">CAPTION</figcaption>
</figure>

**_<center>[The following events occurred sometime in MONTH of YEAR.]</center>_**

FIRST PARAGRAPH. This is what shows as the preview on the home page.

<!-- more -->

PARAGRAPH with an [_inline link_](https://LINK) and a <span class="spoiler" tabindex="0">SPOILER TEXT</span> in it.

---

<figure style="text-align: center;">
	<img src="{{ "assets/images/IMAGE_NAME.JPEG" | relative_url }}" alt="ALT TEXT" style="max-width:75%; height:auto;">
	<figcaption style="font-style: italic; font-size: 0.9em; text-align: center;">CAPTION</figcaption>
</figure>

_LYRIC LINE ONE<br>
LYRIC LINE TWO<br>
LYRIC LINE THREE_

- BULLET
- BULLET

1. NUMBERED ITEM
2. NUMBERED ITEM

**_<center>[Some days later...]</center>_**

<!-- Spotify, large player (TRACK_ID is the code after /track/ in the share link) -->
<iframe data-testid="embed-iframe" style="border-radius:12px" src="https://open.spotify.com/embed/track/TRACK_ID?utm_source=generator" width="100%" height="352" frameBorder="0" allowfullscreen="" allow="autoplay; clipboard-write; encrypted-media; fullscreen; picture-in-picture" loading="lazy"></iframe>

<!-- Spotify, compact player -->
<iframe data-testid="embed-iframe" style="border-radius:12px" src="https://open.spotify.com/embed/track/TRACK_ID" width="100%" height="152" frameBorder="0" allowfullscreen="" allow="autoplay; clipboard-write; encrypted-media; fullscreen; picture-in-picture" loading="lazy"></iframe>

<!-- YouTube (VIDEO_ID is the code after watch?v= in the link) -->
<iframe width="100%" height="352" style="border-radius:12px" src="https://www.youtube.com/embed/VIDEO_ID" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen loading="lazy"></iframe>

<!-- Spoiler styling: keep this at the end of any post that uses a spoiler -->
<style>
.spoiler { background:#222; color:transparent; border-radius:3px; padding:0 2px; cursor:pointer; }
.spoiler:hover, .spoiler:focus { color:inherit; background:#ddd; outline:none; }
</style>
