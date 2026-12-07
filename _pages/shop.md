---
title: "Shop"
permalink: /shop/
layout: splash
header:
  overlay_image: /assets/images/home-banner.jpg
  overlay_filter: 0.2
excerpt: "Handmade crochet keychains and bookmarks, made with love."
---

<style>
.shop-wrap{max-width:1100px;margin:0 auto;padding:0 12px}
.launch-banner{background:linear-gradient(135deg,#5f7464 0%,#8fa68a 100%);border-radius:20px;padding:26px 22px;text-align:center;margin:1.5em 0;box-shadow:0 6px 18px rgba(95,116,100,.28)}
.launch-banner .launch-kicker{display:inline-block;background:#b8924a;color:#fff;font-size:.75em;font-weight:700;letter-spacing:.12em;text-transform:uppercase;padding:5px 14px;border-radius:999px;margin:0 0 10px}
.launch-banner .launch-title{margin:0 0 6px;font-size:1.6em;font-weight:700;line-height:1.25;color:#fff}
.launch-banner .launch-text{margin:0;font-size:1em;color:#f3f7f2}
.shop-steps{display:grid;grid-template-columns:repeat(3,1fr);gap:16px;margin:1.5em 0}
@media (max-width:700px){.shop-steps{grid-template-columns:1fr}}
.shop-step{background:#faf6ee;border:1px solid #eadfca;border-radius:14px;padding:16px;text-align:center}
.shop-step b{display:inline-block;width:32px;height:32px;line-height:32px;border-radius:50%;background:#5f7464;color:#fff;margin-bottom:8px}
.shop-step p{margin:0;font-size:.95em;color:#2f4a3a}
.shop-note{text-align:center;color:#6b6b6b;font-size:.9em;margin:2em 0 1em}
</style>

<div class="shop-wrap">

<div class="launch-banner">
<span class="launch-kicker">Launch celebration</span>
<p class="launch-title">Special launch prices on every handmade piece</p>
<p class="launch-text">We're just getting started, so every item has a special launch price. The crossed-out price is the regular price.</p>
</div>

<div class="shop-steps">
<div class="shop-step"><b>1</b><p>Pick your favourite handmade piece.</p></div>
<div class="shop-step"><b>2</b><p>Tap <strong>Order on WhatsApp</strong>.</p></div>
<div class="shop-step"><b>3</b><p>We confirm the details and delivery with you.</p></div>
</div>

{% include shop-grid.html filters=true %}

<p class="shop-note">Every piece is handmade, so small differences in color and size are part of the charm.</p>

</div>
