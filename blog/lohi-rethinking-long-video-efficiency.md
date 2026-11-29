---
title: "NeurIPS'26 | LoHi: Rethinking Long-Video Efficiency with Low-Res Video + High-Res Images"
date: "2026-10-03"
description: "How much of an hour-long video can a model see with the token budget for 16 full-size frames? LoHi revisits frame selection and token pruning, and measures the cost of decoding the video before the model can answer."
tags: ["Video Understanding", "Vision-Language Models", "Efficient Inference", "Long Video", "NeurIPS 2026"]
image: "images/blog/lohi/framework.jpg"
---

# NeurIPS'26 | LoHi: Rethinking Long-Video Efficiency with Low-Res Video + High-Res Images

An hour of dashcam footage, one red car, one question: **Which exit did it take?** If your video model has room for 16 full-size frames, you might pick the 16 most promising moments. But the car could have left the highway between samples. Shrink the frames and you can afford to look much more often. Now you have a different problem: can you still read the exit sign?

That question led us to **LoHi**, our NeurIPS 2026 work with colleagues at UCF, Meta Reality Labs and Axon. We studied two decisions together: how to divide visual tokens between moments and pixels, and how many moments to request from the compressed file in the first place. A frame you discard can still cost time to find and decode.

- **Paper** — [Rethinking Long-Video Efficiency: A Joint Allocation Perspective on Frames, Pixels, and Front-End Latency](https://arxiv.org/abs/2610.04318)
- **Code and evaluation** — [LongVideo-Eval on GitHub](https://github.com/LongVideo-Intelligence/LongVideo-Eval)
- **Interactive examples** — [LoHi project page](https://sixundong.com/projects/lohi)

## TL;DR

On VideoMME without subtitles, we gave Qwen3-VL-4B about 5,760 visual tokens. **Low-Res-Base**, 256 uniformly spaced frames at one-quarter width and height, scored **64.44%**. Choosing 16 full-size frames with BOLT scored **60.81%**; pruning tokens with FlashVid scored **59.30%**. Simply resizing was a strong baseline.

**LoHi-SemDiv** uses the same token budget differently. It requests 128 timestamps, sends all 128 pictures through the video pathway at low resolution, and reuses eight of them at full resolution through the image pathway. Accuracy rose to **66.81%**. Including CPU decoding, profiled time to first token fell from **5.96 s to 3.91 s** relative to Low-Res-Base. The extra detailed views came from frames already in memory.

## 1. Core Motivation

Long-video understanding is where VLMs are heading: the evidence for a question can be anywhere in an hour of video, and the decisive cue can be tiny (a number on a scoreboard) or fleeting (two seconds of an action).

Every VLM has a visual-token budget. Under that budget, there are two ways to spend tokens:

- **More frames** give the model more chances to catch a short event.
- **Higher resolution** gives the model a better chance to read the small print in a frame it catches.

The current efficient long-video methods mostly treat this as an **informative token selection** problem at **fixed native resolution**:

1. **Keyframe selection** (AKS, BOLT, CLIP top-K) scores candidate frames and keeps 16 in our matched-budget setup.
2. **Token pruning** (including VisionZip, FlashVid and MMTok) runs the vision encoder before reducing the sequence sent to the language model.

Most comparisons match the number of visual tokens reaching the language model. At that point, a keyframe selector has already read its candidate frames, and a token pruner has already encoded the pixels it plans to discard. To compare these choices, we held the backbone and token budget fixed and asked how much visual evidence each pipeline delivered and how much work it took to deliver it.

## 2. Three Lessons

Formally, a VLM spends a token budget *B* on one configuration *(N, r)*: *N* frames at resolution scale *r* (relative to native, *r* = 1), with *N · τ(r) ≤ B*, where *τ(r)* is tokens per frame. Since *τ(r)* scales with *r²*, halving the resolution buys you 4× more frames.

<figure style="text-align: center; margin: 2rem 0;">
  <div style="display: grid; grid-template-columns: repeat(3, 1fr); gap: 1rem; max-width: 1000px; margin: 0 auto;">
    <img src="images/blog/lohi/fig1a.png" alt="A new simple recipe" style="width: 100%; height: auto;">
    <img src="images/blog/lohi/fig1b.png" alt="Resolution sensitivity" style="width: 100%; height: auto;">
    <img src="images/blog/lohi/fig1c.png" alt="The overlooked decode latency" style="width: 100%; height: auto;">
  </div>
  <figcaption style="margin-top: 0.5rem; font-style: italic; color: #666;">Paper Figure 1. Three practical lessons. (a) At matched token budgets, dense low-resolution sampling substantially outperforms the default baseline. (b) Resolution-sensitive tasks (OCR, Attribute Perception) drop under aggressive downscaling; Action Recognition and Temporal Reasoning remain robust. (c) Bars show end-to-end latency. The dark red decode component grows from 8.5 to 53.3 seconds for dense 1-fps sampling (D) as the clips grow from 10 to 60 minutes. For 256 uniformly spaced timestamps (U), decode time grows from 4.7 to 7.2 seconds.</figcaption>
</figure>

### Lesson 1: Dense, low-resolution sampling is the new recipe

We compare three allocations under the same ~5,760-token budget: (16, 1.0), (64, 0.5) and (256, 0.25).

| Setting | Qwen3-VL-4B VideoMME | MLVU | LVBench | Qwen3-VL-8B VideoMME | MLVU | LVBench |
|---|---|---|---|---|---|---|
| 16F&#64;1.0 (default) | 57.78 | 58.89 | 38.61 | 60.04 | 58.95 | 38.22 |
| 64F&#64;0.5 | 62.30 | 65.40 | 40.93 | 65.96 | 66.41 | 41.83 |
| **256F&#64;0.25** | **64.44** | **69.36** | **43.71** | **67.04** | **71.29** | **44.80** |

For Qwen3-VL-4B, (256, 0.25) improves over the default by **+6.66** on VideoMME, **+10.47** on MLVU and **+5.10** on LVBench. For intuition, a model that sees 16 evenly spaced frames from an hour-long video gets only one look about every four minutes. The gain varies across benchmarks, which also differ in their videos and questions.

We call (256, 0.25) **Low-Res-Base**. Spoiler: it has no selection logic at all, and it already beats every keyframe-selection and token-pruning baseline on average (Section 4).

The average goes up. What happens to questions whose answer is printed in small type?

### Lesson 2: Resolution sensitivity is task-dependent

In the road-sign demo, the large **EXIT 24** is still recognizable in the small frame. The smaller lettering that tells you how far it is to Atlanta becomes hard to read. A model can catch the right second of footage and still miss the answer. [Try the resolution slider.](https://sixundong.com/projects/lohi#l2)

Holding the input at 16 frames and reducing both width and height to one quarter lowered OCR accuracy by **10.1 percentage points** and attribute perception by **9.9** on VideoMME (Figure 1b). At a matched token budget, the result depends on the question. For OCR and attributes, 64 higher-resolution frames scored **72.73%** versus **71.89%** for 256 small frames. On the remaining questions, the denser sequence won **61.76%** to **58.54%**.

<figure style="text-align: center; margin: 2rem 0;">
  <div style="display: grid; grid-template-columns: repeat(2, 1fr); gap: 1rem; max-width: 760px; margin: 0 auto;">
    <img src="images/blog/lohi/fig2b.png" alt="Frame-resolution allocation" style="width: 100%; height: auto;">
    <img src="images/blog/lohi/fig2a.png" alt="Frame density monotone gain" style="width: 100%; height: auto;">
  </div>
  <figcaption style="margin-top: 0.5rem; font-style: italic; color: #666;">From paper Figure 2(a–b). Left — under a matched budget, resolution-sensitive questions favor 64F&#64;0.5, everything else favors 256F&#64;0.25. Right — at fixed r = 0.25, accuracy rises monotonically with frame count from 16 to 256.</figcaption>
</figure>

That suggests reserving some pixels for the few frames that carry the fine detail. How much time would it take to find those frames in an hour of compressed video?

### Lesson 3: Front-end latency cannot be overlooked

Ask a player for the picture at **P6** in the animation below. An **I-frame** carries the information needed to reconstruct a picture independently. A **P-frame** can reuse parts of previously reconstructed pictures, with motion and residual information describing how to update them. In this example each P-frame depends on the frame directly before it, and the decoder starts with an empty cache.

<figure style="text-align: center; margin: 2rem 0;">
  <img src="images/blog/lohi/p-frame-seek.gif" width="960" height="508" alt="One frame requested, seven pictures reconstructed. The decoder starts at I0 and rebuilds P1 through P6 in order. Only P6 goes to the model." style="width:100%;max-width:960px;height:auto;">
  <figcaption>The orange outline marks the requested frame. Follow the red car as the decoder works forward from I0. Only the last picture is returned to the model. <a href="https://sixundong.com/projects/lohi#l3">Choose a different frame in the interactive example.</a></figcaption>
</figure>

P6 needs P5, which needs P4, and so on. By the time the model receives one frame, the decoder has reconstructed seven pictures. Real videos can use other reference patterns, and a warm cache can shorten a seek. The example shows why counting the pictures in a prompt misses work done on the way there.

For the simple group-of-pictures (GoP) model used in the paper, that cost is approximately:

<p style="text-align:center;font-size:1.15em;"><em>T<sub>dec</sub> ≈ G · t<sub>I</sub> + (Σ<sub>k</sub> d<sub>k</sub>) · t<sub>P</sub></em></p>

where *G* is the number of GoPs touched, *d<sub>k</sub>* is the in-GoP depth of each sampled frame, and *t<sub>I</sub>*, *t<sub>P</sub>* are the per-frame decode costs of I- and P-frames.

We profiled two sampling policies with the CPU decoder. Taking one sample per second requests 3,600 timestamps over an hour. The uniform policy requests 256 over the same span. The decoder may reconstruct intervening pictures for either policy. The table reports seeks to groups of pictures (GoPs) and the pictures actually reconstructed. The final pair of rows averages over VideoMME clips of different lengths. [Decode-only profile, Figure 2(c).](https://arxiv.org/html/2610.04318v1#S3.F2)

| Video length | Sampling | GoP seeks | Decoded frames | Decode latency |
|---|---|---|---|---|
| 10 min | Dense | 600 | ~18K | 8.5 s |
| | Uniform | 256 | ~15K | 4.7 s |
| 30 min | Dense | 1,800 | ~54K | 25.3 s |
| | Uniform | 256 | ~27K | 6.5 s |
| 60 min | Dense | 3,600 | ~108K | **53.3 s** |
| | Uniform | 256 | ~27K | **7.2 s** |
| VideoMME average | Dense | ~272 | ~24K | 14.6 s |
| | Uniform | ~136 | ~9K | 3.9 s |

Those **53.3 s and 7.2 s measure decoding alone on hour-long clips**. The 3.9 s in the VideoMME row is also decode-only, averaged over that separate profiling run. Section 4.2 uses the CPU decode timings collected on the TTFT test node. Resizing pictures after they arrive saves vision-encoder work. To save decode time as well, we can request fewer timestamps and reuse the pictures we already have.

## 3. Method: LoHi

### Cross-resolution decomposition

Put the three lessons together and the recipe almost writes itself: **start from dense low-resolution temporal coverage, then add only a small amount of high-resolution evidence, while keeping the decoded pool small.**

We split the single configuration *(N, r)* into two complementary streams that share one budget:

<p style="text-align:center;font-size:1.15em;"><em>N · τ(r<sub>ℓ</sub>) + K · τ(r<sub>h</sub>) ≤ B</em> &nbsp;(token budget, L1 + L2), &nbsp;&nbsp; <em>N<sub>dec</sub> = N</em> &nbsp;(decode budget, L3)</p>

- **Lo-V** (low-resolution video): *N* = 128 frames at *r<sub>ℓ</sub>* = 0.25 → temporal coverage (L1);
- **Hi-I** (high-resolution images): *K* = 8 frames at *r<sub>h</sub>* = 1.0 → spatial detail (L2);
- The *K* Hi-I indices are **a subset of the Lo-V grid**. Each of the *N* requested pictures arrives at native resolution and can be reused at both scales. The number of requested timestamps is fixed, while the actual number of reference pictures reconstructed depends on the codec and seek pattern.

<figure style="text-align: center; margin: 2rem 0;">
  <img src="images/blog/lohi/framework.jpg" alt="LoHi Framework" style="width: 95%; max-width: 1000px; height: auto; display: block; margin: 0 auto;">
  <figcaption style="margin-top: 0.5rem; font-style: italic; color: #666;">Figure 3: Overview of LoHi. Compared with previous work (A), which prunes or selects within a native-resolution pathway, LoHi (B) decomposes one decoded video into two complementary streams: dense low-resolution Lo-V via the video pathway and sparse high-resolution Hi-I via the image pathway. (C) The LoHi-SemDiv selector picks Hi-I indices via greedy MAP.</figcaption>
</figure>

### Two native pathways, one sentence of glue

Modern unified VLMs (e.g., the Qwen-VL series) already expose two input pathways that share the same vision tower:

- a **video pathway** with 3D temporal-spatial mRoPE, where every frame gets a globally consistent temporal position, so motion keeps its natural rate;
- an **image pathway**, where each image gets its own 2D positions.

LoHi routes Lo-V through the video pathway and Hi-I through the image pathway, so the high-resolution frames never disturb the video timeline. Then we simply tell the model how they relate:

> _[Video] The above low-resolution video provides temporal context. The following K high-resolution images show selected key frames: [img₁], …, [img_K]._

The model uses its existing inputs and keeps its original weights.

### Plug-and-play Hi-I selectors

Which *K* frames get the high-resolution treatment? We provide three selectors with different cost–accuracy trade-offs:

**✅ LoHi-Uniform**  
Pick *K* frames at regular intervals on the Lo-V grid. This uses simple indexing. On VideoMME it raises accuracy from 64.44% for Low-Res-Base to 65.78% at the same token budget.

**🎬 LoHi-Anchor (codec-guided)**  
I-frame positions can coincide with scene changes. Anchor uses those positions as a low-cost cue for where a detailed view might be useful. For each uniform position, Anchor finds the nearest I-frame from pre-computed indices and selects the Lo-V grid frame closest to it. No extra pixel decoding, no CLIP, no question parsing.

**🧩 LoHi-SemDiv (diversity-aware)**  
Inspired by the subset-selection view in MMTok, but with a twist: temporal coverage is already supplied by Lo-V, so the *K* Hi-I slots should be (i) **query-relevant** and (ii) **mutually diverse**. A quality–similarity determinantal point process (DPP) unifies both. With CLIP frame embeddings *e<sub>j</sub>* and a sharpened query relevance *q<sub>j</sub>*:

<p style="text-align:center;font-size:1.15em;"><em>L = diag(q) · E E<sup>⊤</sup> · diag(q)</em>, &nbsp;&nbsp; <em>S* = argmax<sub>|S| = K</sub> log det(L<sub>S</sub> + I)</em></p>

Diagonals encode relevance, off-diagonals penalize near-duplicate frames. The objective is monotone submodular, so greedy selection gives the classic (1 − 1/e) guarantee. Cost: one CLIP pass over 128 *small* frames.

### Bonus: Adaptive LoHi

We also tested a two-pass option on VideoMME. The model first answers from Lo-V. If its answer distribution has high entropy, it gets a second pass with Hi-I. We tuned the threshold on a held-out 10% split. Table 18 reports **65.71%** accuracy with a second pass on **37%** of questions. The always-on comparator, LoHi-Uniform with eight detailed views for every question, scored **65.78%**.

---

## 4. Experimental Results

**Setup.** VideoMME (w/o subtitles), MLVU and LVBench. Main backbone Qwen3-VL-4B; we also test Qwen3-VL-8B, Qwen3.5-4B, Qwen2.5-VL-7B, VideoChat3-4B and VideoLLaMA3-7B. In the main Qwen3-VL-4B comparison, each method requests at most 256 timestamps per video and shares the token budget of the default (16, 1.0) recipe (~5,760 tokens). Keyframe baselines request 256 candidate frames at *r* = 1.0 and keep 16; token-pruning baselines request 256 at *r* = 1.0 and prune 93.75% of tokens. LoHi uses 128F&#64;0.25 + 8 Hi-I, i.e., **half as many requested timestamps as the 256-frame baselines**.

### 4.1 Main Results

| Method | Samples (pool → kept) | Setting | VideoMME | MLVU | LVBench | Avg. |
|---|---|---|---|---|---|---|
| Qwen3-VL-4B | 16 | 16F&#64;1.0 | 57.78 | 58.89 | 38.61 | 51.76 |
| *Dense low-res* | | | | | | |
| Low-Res-Base | 256 | 256F&#64;0.25 | 64.44 | 69.36 | 43.71 | 59.17 |
| *Keyframe selection* | | | | | | |
| CLIP-TopK | 256 → 16 | 16F&#64;1.0 | 57.19 | 69.36 | 44.74 | 57.10 |
| AKS | 256 → 16 | 16F&#64;1.0 | 57.26 | 69.22 | 44.67 | 57.05 |
| BOLT | 256 → 16 | 16F&#64;1.0 | 60.81 | 68.11 | 42.48 | 57.13 |
| *Token pruning* | | | | | | |
| VisionZip | 256 | 256F&#64;1.0 | 57.00 | 62.46 | 35.13 | 51.53 |
| FlashVid | 256 | 256F&#64;1.0 | 59.30 | 63.70 | 34.09 | 52.36 |
| *LoHi (ours)* | | | | | | |
| LoHi-Uniform | 128 | 128F&#64;0.25 + Hi-I | 65.78 | 67.62 | 44.09 | 59.16 |
| LoHi-Anchor | 128 | 128F&#64;0.25 + Hi-I | 65.89 | 68.40 | 44.42 | 59.57 |
| **LoHi-SemDiv** | 128 | 128F&#64;0.25 + Hi-I | **66.81** | **74.38** | **45.90** | **62.36** |

**Some interesting results:**

- **Low-Res-Base**, with zero selection logic, already outperforms every keyframe-selection and token-pruning baseline on average (59.17 vs. at most 57.13);
- LoHi-SemDiv is the best on all three benchmarks: **+10.60** average over the vanilla recipe, **+5.23** over the strongest prior baseline (BOLT);
- SemDiv > Anchor > Uniform on every benchmark, with the largest selector gain on MLVU (**+6.76** over Uniform);
- LoHi uses **128 requested timestamps**, compared with 256 for the keyframe, pruning and low-resolution baselines in this comparison.

### 4.2 End-to-End Efficiency

For Table 5 we combined separately measured CPU decode time with profiled downstream stages on an H100 node to estimate time to first token (TTFT). The keyframe row uses the shared selection profile and reports BOLT’s accuracy. Appendix B.3 reports that machine load differed from the separate decode-only profile in Lesson 3. [Profiling protocol, Appendix B.3.](https://arxiv.org/html/2610.04318v1#A2.SS3)

| Method | Decode (s) | Select (ms) | ViT (ms) | TTFT (ms) | TFLOPs | VideoMME |
|---|---|---|---|---|---|---|
| 256F&#64;0.25 | 5.4 | 50 | 216 | 5,963 | 82.2 | 64.44 |
| Keyframe (AKS / BOLT / CLIP-TopK) | 5.4 | 130 | 151 | 5,978 | 89.3 | 60.81 |
| VisionZip | 5.4 | 4 | 2,486 | 8,186 | 464.3 | 57.00 |
| FlashVid | 5.4 | 808 | 2,486 | 8,990 | 464.3 | 59.30 |
| LoHi-Uniform / Anchor | **3.3** | 51 | **195** | **3,836** | 84.6 | 65.78 / 65.89 |
| LoHi-SemDiv | **3.3** | 120 | **195** | 3,906 | 85.8 | **66.81** |

- Reducing the requested timestamps from 256 to 128 cut measured CPU decode time from **5.4 s to 3.3 s**.
- Token pruning hits a **vision-tower bottleneck** (464.3 TFLOPs, 2,486 ms of ViT) because it encodes native-resolution frames *before* pruning. LoHi cuts ViT latency by ~**12×**;
- Versus the dense low-res baseline, LoHi-SemDiv goes from 64.44% to **66.81%** while TTFT drops from 5,963 to **3,906 ms** — better *and* faster.

Uniform and Anchor were slightly faster than SemDiv (3.836 s versus 3.906 s). SemDiv gave the highest accuracy of the three.

### 4.3 Rethinking Token Pruning for Video VLMs

This one hurt a little, since I also work on token pruning (MMTok). We compared pruning methods against a **naive resize** at the same number of tokens reaching the LLM:

| Method | Setting | VideoMME | LVBench | MLVU | Avg. |
|---|---|---|---|---|---|
| Qwen3-VL-4B | 16F&#64;1.0 | 57.78 | 38.61 | 58.89 | 51.76 |
| *25% budget (~1,440 tokens)* | | | | | |
| VisionZip | 16F&#64;1.0 | 55.56 | 34.47 | 53.75 | 47.93 |
| MMTok | 16F&#64;1.0 | 55.19 | 34.80 | 54.82 | 48.27 |
| FlashVid | 16F&#64;1.0 | 55.11 | 35.44 | 54.54 | 48.36 |
| **Resize** | 16F&#64;0.5 | **56.26** | **35.51** | **57.95** | **49.91** |
| *50% budget (~2,880 tokens)* | | | | | |
| VisionZip | 128F&#64;1.0 | 54.44 | 35.51 | 58.99 | 49.65 |
| MMTok | 128F&#64;1.0 | 59.56 | 36.86 | 62.24 | 52.89 |
| FlashVid | 128F&#64;1.0 | 58.19 | 35.77 | 60.67 | 51.54 |
| **Resize** | 128F&#64;0.25 | **63.00** | **39.25** | **66.34** | **56.20** |

Simple resizing matches or beats every dedicated pruning method, and it is far cheaper: resizing downsamples frames up front, while pruning pays for native-resolution encoding and then throws tokens away.

One possible explanation is that resizing preserves a regular image grid across time, while patch selection can break spatial and temporal continuity. The comparisons above measure the accuracy difference; they do not isolate its cause.

### 4.4 Ablations

**Robust across K and selectors.** Four training-free selectors × K ∈ {2, 4, 8}:

| Selector | K=2 | K=4 | K=8 |
|---|---|---|---|
| LoHi-Uniform | 65.44 | 65.52 | 65.78 |
| LoHi-Anchor | 65.22 | 65.85 | 65.89 |
| LoHi-CLIP Top-K | 65.37 | 66.00 | 66.44 |
| **LoHi-SemDiv** | **65.59** | **66.22** | **66.81** |

All 12 configurations land in **65.22–66.81%**, above the 128-frame Lo-V-only baseline (63.00%). The gain is not specific to one lucky selector or one budget.

**Lo-V and Hi-I are complementary.** At 5,760 tokens: Lo-V only (256 frames) = 64.44%; Hi-I only (16 SemDiv images) = 63.74%; 128 Lo-V + 8 Hi-I = **66.81%**. Dense temporal context and precise spatial detail are not interchangeable.

**LoHi resolves the R vs. ¬R trade-off.**

| Config (same budget) | R | ¬R | All |
|---|---|---|---|
| 64F&#64;0.5 | 72.73 | 58.54 | 62.30 |
| 256F&#64;0.25 | 71.89 | 61.76 | 64.44 |
| LoHi-Uniform | 76.64 | 61.86 | 65.78 |
| LoHi-Anchor | 75.38 | 62.47 | 65.89 |
| **LoHi-SemDiv** | **77.06** | **63.12** | **66.81** |

Single configurations must pick a side; every LoHi variant beats both of them on both subsets.

### 4.5 Generalization

LoHi transfers **without retuning any hyperparameter**:

- **Qwen3-VL-8B** with only K = 4 (about 25% *fewer* tokens): LoHi-Anchor reaches **67.70** on VideoMME, LoHi-SemDiv reaches **75.34** on MLVU and **46.80** on LVBench, all above the strongest prior baseline;
- **Qwen3.5-4B**: dense low-res wins again (+6.67 / +9.39 / +2.91 over 16F&#64;1.0), and LoHi-SemDiv reaches **68.15 / 70.42 / 46.68**, beating 256F&#64;0.25 everywhere;
- **Qwen2.5-VL-7B, VideoChat3-4B, VideoLLaMA3-7B**: the dense low-res base beats the 16-frame recipe on every backbone, and LoHi-SemDiv improves over it in 7 of 9 model–benchmark pairs (the other two within 0.3).

### 4.6 What do the Hi-I frames actually recover?

<figure style="text-align: center; margin: 2rem 0;">
  <img src="images/blog/lohi/lov_case.png" alt="Hi-I frames restore fine detail" style="width: 85%; max-width: 900px; height: auto; display: block; margin: 0 auto;">
  <figcaption style="margin-top: 0.5rem; font-style: italic; color: #666;">Figure 4: The answer depends on a small detail on the interviewee's chin. Lo-V alone is wrong at 16, 32, 128 and 256 frames — the detail is simply blurred. The four Hi-I frames chosen by LoHi-SemDiv restore it.</figcaption>
</figure>

<figure style="text-align: center; margin: 2rem 0;">
  <img src="images/blog/lohi/vis_lohi.jpg" alt="Anchor and SemDiv examples" style="width: 95%; max-width: 1000px; height: auto; display: block; margin: 0 auto;">
  <figcaption style="margin-top: 0.5rem; font-style: italic; color: #666;">Figure 5: (A) LoHi-Anchor replaces a black frame with the Lo-V grid frame closest to the nearest I-frame, recovering the scoreboard that answers the question. (B) LoHi-SemDiv picks two query-relevant frames spanning the museum before and after the bombing.</figcaption>
</figure>

---

## 5. Some Questions We Got

**Q: "Coverage vs. detail" sounds intuitive. What is new?**  
For the representative keyframe and pruning baselines above, native-resolution pixels are encoded or selected before the LLM sees its budgeted tokens. Moving the resolution decision earlier introduces a simple control: spend fewer tokens per timestamp to cover more moments. LoHi then reuses a few of those moments at native resolution and tests the result at matched token cost with decoding included.

**Q: What if the selector misses the key frame?**  
If the event was sampled, its low-resolution view remains in Lo-V, though the model may still miss fine detail. If the event falls between two of the 128 timestamps, neither stream sees it. One open question is how to sample more densely around useful moments while accounting for the time spent locating them.

**Q: Does it need training?**  
LoHi uses the model’s existing video and image pathways. SemDiv scores candidates with a frozen CLIP encoder. Both models keep their original weights.

---

## What I would measure next time

I would run two controls before claiming that a long-video method is efficient. First, compare it with uniform sampling plus resize at a matched visual-token budget. Second, count the work starting from the compressed video: which timestamps were requested, which pixels reached the vision tower, and how long the user waited for the first token. A method can do well on one of those comparisons and poorly on the other.

We made **LongVideo-Eval** so others can run those controls on the same backbone and videos. The released harness includes Low-Res-Base, the LoHi dual stream, and representative keyframe and token-pruning methods. Each question gets both a prediction and a cost record. If you are developing a selector, you can see which questions it answers better than resizing and how much time it saves or adds. [LongVideo-Eval project](https://sixundong.com/projects/longvideo-eval) · [code](https://github.com/LongVideo-Intelligence/LongVideo-Eval).

---

## References

- **Paper:** [Rethinking Long-Video Efficiency: A Joint Allocation Perspective on Frames, Pixels, and Front-End Latency](https://arxiv.org/abs/2610.04318) · [OpenReview](https://openreview.net/forum?id=a9xLyT4hG4)
- **Project Page:** [sixundong.com/projects/lohi](https://sixundong.com/projects/lohi)
- **Related:** [MMTok: Multimodal Coverage Maximization for Efficient Inference of VLMs](https://arxiv.org/abs/2508.18264)
- **Personal Homepage:** [Sixun Dong - Academic Homepage](https://sixundong.com/)

---

## Citation

If you find this work useful, please consider citing:

```bibtex
@inproceedings{dong2026lohi,
  title     = {Rethinking Long-Video Efficiency: A Joint Allocation Perspective on Frames, Pixels, and Front-End Latency},
  author    = {Dong, Sixun and Li, Wei and Deng, Andong and Qian, Qi and Zhu, Victor and Ji, Zhengping and Chen, Chen},
  booktitle = {Advances in Neural Information Processing Systems (NeurIPS)},
  year      = {2026},
  eprint    = {2610.04318},
  archivePrefix = {arXiv},
  url       = {https://arxiv.org/abs/2610.04318}
}
```
