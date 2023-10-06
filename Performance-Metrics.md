These numbers were measured using the Post-Processing Stack V2 integration, making them representative for real-world use cases. Because FSR2 has a fixed time cost per frame, these measurements are fairly consistent between tests.

Some of the measurements have gone missing and some of the more relevant resolution pairs have never been formally measured, so this list is incomplete but still gives a good overview of relative performance numbers.

- Note that the RCAS pass is optional, so it could be subtracted from the total runtime. 
- Also, the final blit is not necessary if FSR2 is followed up by more post-processing effects.

### Xbox One S
Note: ESRAM is enabled

| Render resolution | Display resolution | Total FSR2 Dispatch time (ms) | Accumulate pass (ms) | RCAS pass (ms) | Final blit (ms) |
| ----------------- | ------------------ | ----------------------------- | -------------------- | -------------- | --------------- |
| 450p | 900p | 3.96 | 2.80 | 0.40 | 0.11 |
| 529p | 900p | 4.25 | 2.86 | 0.40 | 0.11 |
| 600p | 900p | 4.61 | 2.89 | 0.41 | 0.12 |
| 360p | 1080p | 5.13 | 3.97 | 0.57 | 0.17 |
| 540p | 1080p | 5.81 | 4.03 | 0.59 | 0.17 |
| 720p | 1080p | 7.24 | 4.08 | 0.95 | 0.49 |

### Xbox One X
| Render resolution | Display resolution | Total FSR2 Dispatch time (ms) | Accumulate pass (ms) | RCAS pass (ms) | Final blit (ms) |
| ----------------- | ------------------ | ----------------------------- | -------------------- | -------------- | --------------- |
| 720p | 1440p | 2.77 | 1.74 | 0.35 | 0.17 |
| 960p | 1440p | 3.12 | 1.75 | 0.35 | 0.17 |
| 900p | 1800p | 4.30 | 2.72 | 0.54 | 0.29 |
| 1200p | 1800p | 4.87 | 2.76 | 0.54 | 0.30 |
| 720p | 4K | 5.59 | 3.88 | 0.79 | 0.42 |
| 1080p | 4K | 6.18 | 3.92 | 0.78 | 0.41 |
| 1440p | 4K | 6.97 | 3.95 | 0.80 | 0.42 |

### Xbox Series S
| Render resolution | Display resolution | Total FSR2 Dispatch time (ms) | Accumulate pass (ms) | RCAS pass (ms) | Final blit (ms) |
| ----------------- | ------------------ | ----------------------------- | -------------------- | -------------- | --------------- |
| 540p | 1080p | 1.89 | 1.23 | 0.22 | 0.14 |
| 720p | 1080p | 2.11 | 1.23 | 0.22 | 0.14 |
| 720p | 1440p | 3.31 | 2.18 | 0.39 | 0.24 |

### Xbox Series X
| Render resolution | Display resolution | Total FSR2 Dispatch time (ms) | Accumulate pass (ms) | RCAS pass (ms) | Final blit (ms) |
| ----------------- | ------------------ | ----------------------------- | -------------------- | -------------- | --------------- |
| 900p | 1800p | 1.84 | 1.13 | 0.25 | 0.16 |
| 1200p | 1800p | 2.07 | 1.14 | 0.24 | 0.17 |
| 1080p | 4K | 2.64 | 1.63 | 0.35 | 0.23 |

### PlayStation 4
| Render resolution | Display resolution | Total FSR2 Dispatch time (ms) | Accumulate pass (ms) | RCAS pass (ms) | Final blit (ms) |
| ----------------- | ------------------ | ----------------------------- | -------------------- | -------------- | --------------- |
| 450p | 900p | 2.94 | 1.89 | 0.32 | 0.14 |
| 600p | 900p | 3.31 | 1.92 | 0.32 | 0.14 |
| 540p | 1080p | 4.18 | 2.70 | 0.45 | 0.20 |

### PlayStation 5
| Render resolution | Display resolution | Total FSR2 Dispatch time (ms) | Accumulate pass (ms) | RCAS pass (ms) | Final blit (ms) |
| ----------------- | ------------------ | ----------------------------- | -------------------- | -------------- | --------------- |
| 900p | 1800p | 2.20 | 1.29 | 0.27 | 0.21 |
| 900p | 1800p (FP16) | 2.20 | 1.31 | 0.26 | 0.21 |
| 1200p | 1800p | 2.49 | 1.32 | 0.27 | 0.21 |
| 1080p | 4K | 3.44 | 2.19 | 0.38 | 0.29 |
| 1080p | 4K (FP16) | 3.18 | 1.92 | 0.38 | 0.29 |

### Observations
- Accumulate pass has the most performance impact of all steps
- Time spent on Accumulate and RCAS passes is determined by output resolution
- Time spent on preceding passes (incl. reactive mask) is determined by input resolution
- Ultra Performance mode isn't really worth it: the time savings aren't amazing, and the drop in quality is very noticeable
- Disabling sharpening (RCAS) is a viable option for older consoles to save some GPU time
- Using FSR2 may not be worthwhile for the base last-gen consoles (X1S & PS4) but should be viable for the upgraded consoles (X1X & PS4 Pro)
	- Probably is still viable for the base last-gen consoles but we need to be a bit more conservative on the resolution choices
- Output resolution of either 1440p or 1800p seems to be the sweet spot for the 4K-capable consoles (incl. XSX & PS5)
- Wave occupancy seems really bad on the Accumulate step (about 20-25%) without any obvious bottleneck, so perhaps some tuning could improve performance here
- Using FP16 shaders makes no obvious difference, probably because Unity compiles everything to FP32 anyway
	- It does seem to make an appreciable difference on PS5 which is nice, since I went through the effort to specifically define all the 16-bit types there
	- Base PS4 doesn't support FP16 but it could be a nice boost on PS4 Pro which does support it
- Xbox One S seems to run into a cache trashing bottleneck when upscaling from 720p to 1080p, as RCAS and blitting are way more expensive than normal
- You're better off with a slightly lower display resolution combined with a slightly higher render resolution
- Seems like we're aiming at a reservation of about 10-15% of the total GPU time budget for FSR2
	- That may sound like a lot, but we should also save a lot of GPU time from rendering at significantly lower resolutions