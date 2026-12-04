---
layout: about
title: home
permalink: /
subtitle: PhD in Electronic and Electrical Engineering · Brunel University of London

profile:
  align: right
  image: prof_pic.jpg
  image_circular: false
  more_info: >
    <p class="contact-line"><i class="fa-solid fa-envelope"></i> <a href="mailto:wenyilas@outlook.com">wenyilas@outlook.com</a></p>
    <p class="contact-line"><i class="fa-solid fa-envelope"></i> <a href="mailto:jssicayan@gmail.com">jssicayan@gmail.com</a></p>
    <p class="contact-line"><i class="ai ai-google-scholar"></i> <a href="https://scholar.google.com/citations?user=oQXJrRYAAAAJ&hl=en" target="_blank" rel="noopener">Google Scholar</a></p>

selected_papers: false
social: true

announcements:
  enabled: false

latest_posts:
  enabled: false
---

My research is on **modulo analogue-to-digital converters (modulo ADCs)** for high-dynamic-range signal acquisition. A conventional ADC clips any input beyond its full-scale range, and the clipped amplitude is lost. A modulo ADC instead folds the input back into the converter window and recovers the original signal digitally. My work develops this idea from theory to hardware: recovery algorithms with provable guarantees for single-channel and multi-channel modulo sampling, moduli selection and robust Chinese-remainder-theorem reconstruction, bit-efficient quantisation, and FPGA-based modulo ADC prototypes, with applications in radar and wireless communications.

I received my PhD from Brunel University of London in 2026, in a joint programme with Chongqing University of Posts and Telecommunications.

<blockquote class="motto">
  <em>I hope to do work that matters, and to find in it a reason for being. Some heights may stay out of reach, yet the heart still turns towards them.</em>
  <span class="motto-zh">虽不能至，心向往之。</span>
</blockquote>

<h2 class="section-title">Publications</h2>

<h3 class="pub-group">Journal articles</h3>
<div class="publications">
{% bibliography --group_by none --query @article %}
</div>

<h3 class="pub-group">Conference papers</h3>
<div class="publications">
{% bibliography --group_by none --query @inproceedings %}
</div>
