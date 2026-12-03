---
layout: page
title: My Hot Vampire Date Is Trying To Kill Me!
description: <u><b>Designer and Developer</b></u> <br/>
  You can (not) fix her. <br/>
  <i>February - April 2026</i>
img: assets/img/vamp/1.png
importance: 4
category: games
related_publications: false
---

My Hot Vampire Date Is Trying To Kill Me! is a horror card game where a simple game of Go Fish turns into a deadly first date. Your opponent is charming, dangerous, and absolutely playing to win. Fend off her monstrous servants as they attack from all directions, and stay alert for her attempts at cheating. In My Hot Vampire Date Is Trying To Kill Me!, surviving the night will be hard, but winning her heart will be even harder.

<b>Key Features:</b>

1. <b>Go Fish with deception</b> – Your opponent cheats, forcing you to memorize cards and call out cheats at the right moment.
2. <b>Romance with consequences</b> – Manage tension and affection through dialogue choices. Don’t kill the vibe or get her too excited.
3. <b>Real-time horror threats</b> – Defend yourself from monsters attacking from multiple directions while playing.

<b>Controls:</b>

- Left Mouse Button: Interact and change camera view.
- Right Mouse Button: Toggle flashlight.
- Scroll Wheel: Change camera view.
- R: Reset to main menu.

<div class="row justify-content-center mt-4">
    <div class="col-12">
        <div id="vamp-game" style="position: relative; width: 100%; aspect-ratio: 980 / 620; border-radius: 8px; overflow: hidden; background: #1a1a1a url('/assets/img/vamp/1.png') center / contain no-repeat;">
            <button id="vamp-play" type="button" class="btn btn-primary"
                    style="position: absolute; top: 50%; left: 50%; transform: translate(-50%, -50%); white-space: nowrap; font-size: clamp(1rem, 3vw, 1.5rem); padding: 0.6em 1.6em; font-weight: bold; border-radius: 10px; box-shadow: 0 4px 15px rgba(0,0,0,0.5);">
                &#9654; Play in browser
            </button>
        </div>
    </div>
</div>
<div class="caption">
    Playable web demo. Use the arrows in the bottom-right corner of the game for fullscreen.
</div>

<script>
  document.getElementById("vamp-play").addEventListener("click", function () {
    var frame = document.createElement("iframe");
    frame.src = "https://itch.io/embed-upload/17344423?color=1a1a1a&secret=XcW6pHLVSeSVh4vDgAd72NEs";
    frame.title = "My Hot Vampire Date Is Trying To Kill Me! (playable demo)";
    frame.allow = "autoplay; fullscreen *; gamepad";
    frame.allowFullscreen = true;
    frame.style.cssText = "position: absolute; inset: 0; width: 100%; height: 100%; border: 0;";
    var box = document.getElementById("vamp-game");
    box.style.background = "#1a1a1a";
    box.replaceChildren(frame);
  });
</script>

<div class="row d-flex justify-content-center mt-4 mb-5">
    <div class="col-auto">
        <a href="https://jedreg.itch.io/my-hot-vampire-date-is-trying-to-kill-me-web-demo?secret=XcW6pHLVSeSVh4vDgAd72NEs" 
           class="btn btn-primary btn-lg px-5 py-3" 
           target="_blank" 
           style="font-size: 1.5rem; font-weight: bold; border-radius: 10px; box-shadow: 0 4px 15px rgba(0,0,0,0.3);">
           Play on Itch.io
        </a>
    </div>
</div>

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/vamp/2.png" title="win screen" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid path="assets/img/vamp/3.png" title="butler" class="img-fluid rounded z-depth-1" %}
    </div>
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid path="assets/img/vamp/4.png" title="ghost" class="img-fluid rounded z-depth-1" %}
    </div>
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid path="assets/img/vamp/5.gif" title="bat" class="img-fluid rounded z-depth-1" avoid_scaling=true %}
    </div>
</div>
<div class="caption">
    Game art.
</div>

<div class="row mt-5">
    <div class="col-sm">
        <p><b>Made in collaboration with:</b> Steven Ren, Aman Kumar, Emma Trzupek, Steven Xie, Clara Yoder</p>
        <p><b>Developed as part of:</b> USC Games</p>
    </div>
</div>
