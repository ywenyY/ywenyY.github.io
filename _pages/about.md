---
layout: about
title: about
permalink: /
subtitle: Brunel University London &amp; Chongqing University of Posts and Telecommunications

profile:
  align: right
  image: # put a photo at assets/img/prof_pic.jpg and write prof_pic.jpg here
  image_circular: false

selected_papers: true # includes a list of papers marked as "selected={true}"
social: true # includes social icons at the bottom of the page

announcements:
  enabled: false # set to true once there are news items in _news/

latest_posts:
  enabled: false
---

I work on **modulo analogue-to-digital converters (modulo ADCs)** for high-dynamic-range signal acquisition. A conventional ADC clips any input that exceeds its full-scale range, and the clipped amplitude cannot be recovered afterwards. A modulo ADC folds out-of-range excursions back into the converter window and reconstructs the original signal digitally. My PhD research, carried out at Brunel University London jointly with Chongqing University of Posts and Telecommunications, covers the recovery theory, the quantisation design, and the hardware realisation of such systems.

**Research interests**

- **Single-channel modulo sampling:** difference-based recovery with tightened oversampling bounds and robustness to quantisation noise and timing jitter.
- **Multi-channel modulo sampling:** robust Chinese remainder theorem (CRT) reconstruction, closed-form moduli selection, layered designs, and complex-valued I/Q systems.
- **Quantisation and bit-depth:** bit-efficient encoding for multi-channel modulo-sampling systems.
- **Hardware:** FPGA-calibrated modulo ADC prototypes with real-time folding and reconstruction.
- **Applications:** synthetic aperture radar, IRS-aided mmWave MIMO communications, and speech acquisition.
