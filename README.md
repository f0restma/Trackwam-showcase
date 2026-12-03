<div align="center">

# TrackWAM

**Language-Guided Target Selection and Tracking**

[English](README.md) · [简体中文](README_zh.md) · [Overview](#overview) · [Results](#refine-evt-bench-results) · [Real-World Experiments](#real-world-experiments)

</div>

TrackWAM is a research project built on [MiniCPM-RobotTrack](https://github.com/OpenBMB/MiniCPM-Robot). It adapts the [ReferTrack](https://github.com/MedlarTea/referTrack) candidate-selection protocol to the MiniCPM tracking backbone, combining explicit language-guided target selection, target-conditioned trajectory prediction, static referring QA, optional future-feature distillation, and corrected EVT-Bench evaluation.

This is the public project showcase: method overview, reported results and demonstration videos. The implementation is maintained in a private repository. TrackWAM is an independent derivative; the original MiniCPM-Robot models and their reported results belong to the upstream project.

## Highlights

- **Select a target, then plan.** A candidate classifier selects a person from the language instruction and encoded boxes. The predicted candidate token conditions ACT and the trajectory head at inference; navigation training uses the ground-truth candidate token. The default output is eight `[x, y, yaw]` waypoints.
- **Sharded training.** OmTrack-style episode manifests and memory-mapped token shards support locality-aware sampling, distributed training, checkpoint resume, and task mixing.
- **Optional future distillation (TrackWAM).** Auxiliary future queries run in a separate distillation forward. They do not enter the Refer target-selection/action sequence. The joint-training entry supports cached future targets, including direct matching with 256 queries;
- **Reliable EVT-Bench avatar switching.** The `refine_evt_bench` backend includes a Habitat-Sim native patch that fixes crashes caused by repeated humanoid skeleton deletion and stale rig references. This enables per-episode avatar replacement instead of retaining a previous episode's appearance, keeping the rendered target consistent with the language instruction. The target semantic ID is refreshed each episode so detection follows the current person.
- **Consistent semantic rendering and facing checks.** The evaluation pipeline corrects the MP3D semantic-scene coordinate frame relative to RGB rendering and world coordinates, and refreshes the detector's target identity. These fixes address incorrect target masks and `facing` judgments caused by coordinate-frame or identity mismatches. See [the evaluation fixes](#semantic-rendering-before-vs-after).
- **Evaluation tools.** STT / DT / AT evaluation, resumable split scheduling, and live statistics.

## Per-Episode Avatar Refresh: Before vs. After

The first **15 seconds of STT chunk 0**, using the same 85,000-step baseline checkpoint, split order, 20 FPS and 256×256 visualization. Left: a new run through host 210's `scripts/eval.sh` with the **original EVT-Bench task/sensor and stock Habitat-Sim**. Right: the first 15 seconds of the existing refined-backend video specified for this comparison. Both retain the semantic-coordinate alignment, so this comparison focuses on episode avatar refresh rather than the separate rendering fix below.

| Original EVT-Bench: instructions change, avatar stays | Refined backend: avatar follows each episode |
| :---: | :---: |
| [![Original EVT-Bench episode transitions](assets/episode-avatar/original.gif)](https://github.com/f0restma/Trackwam-showcase/raw/refs/heads/main/assets/episode-avatar/original.mp4) | [![Refined EVT-Bench episode transitions](assets/episode-avatar/refined.gif)](https://github.com/f0restma/Trackwam-showcase/raw/refs/heads/main/assets/episode-avatar/refined.mp4) |
| [15-second MP4 — original](https://github.com/f0restma/Trackwam-showcase/raw/refs/heads/main/assets/episode-avatar/original.mp4) | [15-second MP4 — refined](https://github.com/f0restma/Trackwam-showcase/raw/refs/heads/main/assets/episode-avatar/refined.mp4) |

The original run's reset log confirms the mismatch at both transitions:

| Video time | Episode | Requested avatar | Original backend's actual avatar |
| --- | --- | --- | --- |
| 0.00 s | 157 | `female_34` | `female_34` |
| 5.10 s | 323 | `male_60` | `female_34` |
| 8.85 s | 79 | `male_63` | `female_34` |

At 5.10 s the instruction requests a black leather jacket with gold buttons; at 8.85 s it requests a black/silver Darth Vader outfit. The refined clip changes the visible avatar accordingly. The original run was stopped after 300 recorded frames; it is a diagnostic preview, not a completed benchmark. These clips use the earlier baseline policy, not the newly introduced Refer QA policy.

## Semantic Rendering: Before vs. After

The same scene (`2n8kARJN3HM`), episode 157, and saved action sequence are replayed before and after the MP3D semantic-coordinate fix. In each clip, **left is RGB, right is semantic rendering; red marks the target person and blue marks other people**. Click a preview or the MP4 link for the full video.

| Before: misaligned semantic scene | After: aligned semantic scene |
| :---: | :---: |
| [![Before the fix: RGB and misaligned semantic rendering](assets/semantic-rendering/before.gif)](https://github.com/f0restma/Trackwam-showcase/raw/refs/heads/main/assets/semantic-rendering/before.mp4) | [![After the fix: RGB and aligned semantic rendering](assets/semantic-rendering/after.gif)](https://github.com/f0restma/Trackwam-showcase/raw/refs/heads/main/assets/semantic-rendering/after.mp4) |
| [Full MP4 — before](https://github.com/f0restma/Trackwam-showcase/raw/refs/heads/main/assets/semantic-rendering/before.mp4) | [Full MP4 — after](https://github.com/f0restma/Trackwam-showcase/raw/refs/heads/main/assets/semantic-rendering/after.mp4) |

At **step 1**, the target is visible in RGB in both runs. Before the fix, the displaced static semantic geometry incorrectly occludes it in the semantic view; after alignment, its red mask is restored:

| Step 1 measurement | Before | After |
| --- | ---: | ---: |
| Target semantic pixels | 0 | 3680 |
| `human_following` (saved as `facing`) | 0 | 1 |
| Robot–target distance | 2.499 m | 2.499 m |

Both videos contain 67 frames at 10 FPS (the initial observation plus 66 action steps). Replayed distances match the original record exactly. This demonstrates a rendering/metric correction with fixed actions, rather than a new policy-performance evaluation. See the measurements above and [the implementation notes](#semantic-rendering-before-vs-after).

### Refine-EVT-Bench Results

<p>
  Results are reported as <b>SR / TR / CR</b>: success rate and tracking rate are higher-is-better, while collision rate is lower-is-better. All values are percentages.
</p>

<table align="center">
  <thead>
    <tr>
      <th rowspan="2">Method</th>
      <th rowspan="2">Model Size</th>
      <th colspan="3">STT</th>
      <th colspan="3">DT</th>
      <th colspan="3">AT</th>
    </tr>
    <tr>
      <th>SR ↑</th><th>TR ↑</th><th>CR ↓</th>
      <th>SR ↑</th><th>TR ↑</th><th>CR ↓</th>
      <th>SR ↑</th><th>TR ↑</th><th>CR ↓</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>TrackVLA</td>
      <td>7.8B+</td>
      <td>85.1</td><td>78.6</td><td>1.7</td>
      <td>57.6</td><td>63.2</td><td>5.8</td>
      <td>50.2</td><td>63.7</td><td>17.1</td>
    </tr>
    <tr>
      <td>TrackVLA++</td>
      <td>7.8B+</td>
      <td>86.0</td><td>81.0</td><td>2.1</td>
      <td>66.5</td><td>68.8</td><td><b>4.7</b></td>
      <td>51.2</td><td>63.4</td><td>15.9</td>
    </tr>
    <tr>
      <td>Qwen-RobotNav</td>
      <td>4.4B+</td>
      <td>77.4</td><td>90.0</td><td>6.4</td>
      <td>&mdash;</td><td>&mdash;</td><td>&mdash;</td>
      <td>&mdash;</td><td>&mdash;</td><td>&mdash;</td>
    </tr>
    <tr>
      <td>OmTrackVLA</td>
      <td>1.0B+</td>
      <td>81.4</td><td>82.8</td><td>5.1</td>
      <td>41.5</td><td>58.8</td><td>11.3</td>
      <td>60.0</td><td>73.9</td><td><b>7.6</b></td>
    </tr>
    <tr>
      <td>MiniCPM-RobotTrack</td>
      <td>0.9B</td>
      <td>83.14</td><td>89.0</td><td>3.07</td>
      <td>52.79</td><td>74.0</td><td>14.5</td>
      <td>53.86</td><td>79.0</td><td>10.29</td>
    </tr>
    <tr>
      <td>TrackWam</td>
      <td>1.0B</td>
      <td>83.79</td><td>91.0</td><td>6.43</td>
      <td>40.29</td><td>65.0</td><td>17.64</td>
      <td>58.5</td><td>81.0</td><td>12.93</td>
    </tr>
    <tr>
      <td>ReferMini</td>
      <td>1.0B</td>
      <td>83.79</td><td>91.0</td><td>6.43</td>
      <td>52.79</td><td>74.0</td><td>14.5</td>
      <td>53.86</td><td>79.0</td><td>10.29</td>
    </tr>
    <tr>
      <td>ReferTrack</td>
      <td>4B</td>
      <td><b>89.4</b></td><td><b>92.5</b></td><td><b>1.6</b></td>
      <td><b>73.3</b></td><td><b>81.8</b></td><td>7.6</td>
      <td><b>74.1</b></td><td><b>85.7</b></td><td>7.7</td>
    </tr>
  </tbody>
</table>
<p>
  ReferTrack numbers are quoted from the <a href="https://github.com/MedlarTea/referTrack#comparison-with-recent-vla-policies">official ReferTrack results</a> on EVT-Bench, rather than a new Refine-EVT-Bench run. The other rows retain this repository's reported values. Only the best value in each metric column is bold (SR/TR ↑, CR ↓).
</p>

<p>
  MiniCPM-RobotTrack is additionally reported to reach 80.35 TR on AT with a 0.5B backbone.
</p>

## News

- **2026-11-20:** Initial standalone source release, with portable training launchers, evaluation tools, third-party notices, and bilingual documentation.

## Contents

- [Overview](#overview)
- [Results](#refine-evt-bench-results)
- [Per-Episode Avatar Refresh: Before vs. After](#per-episode-avatar-refresh-before-vs-after)
- [Semantic Rendering: Before vs. After](#semantic-rendering-before-vs-after)
- [Real-World Experiments](#real-world-experiments)
- [Acknowledgements and License](#acknowledgements-and-license)

## Overview

The two diagrams separate method attribution: **the QA / target-selection protocol is adapted from [ReferTrack](https://github.com/MedlarTea/referTrack)**; **future distillation is the TrackWAM method developed in this project**. They share the MiniCPM / Qwen backbone but use separate training forwards.

### 1. ReferTrack: QA and Target-Conditioned Navigation

```text
ReferTrack: QA and Target-Conditioned Navigation

language instruction + candidate tokens / bbox embeddings
                     + vision tokens / TI / TVI / TVBI
                                  |
                         shared MiniCPM / Qwen
                                  |
                    candidate prediction at reasoning-open
                                  |
              +-------------------+--------------------+
              |                                        |
     Static QA (training only)                   Navigation
       candidate CE: L_QA                 candidate CE: L_cot (training)
       no ACT / trajectory head                      |
                                           selected candidate token
                                           + reasoning-close + ACT
                                                     |
                                          same backbone + trajectory head
                                                     |
                                           target-conditioned waypoints

Selected candidate: ground truth in training; prediction at inference.
```

**Attribution: ReferTrack method, adapted to MiniCPM-RobotTrack.** The candidate catalog, 27 special tokens and TI/TVI/TVBI mechanisms follow ReferTrack; they are not claimed as TrackWAM's original method. ACT is the learned `control_query`. The fixed Refer prefix cannot be reordered with `--vision-first`.

Static QA is a training-only branch that stops at candidate classification. Navigation training reads candidate logits **before** the ground-truth answer token, then uses that token to condition the trajectory; inference instead uses the **predicted** candidate. Here “CoT” denotes a structured target-selection step, not free-form reasoning text. Inference performs target selection followed by a cached second pass for `[predicted candidate, reasoning-close, ACT]`, with no target ground truth.

### 2. TrackWAM: Future Distillation

```text
TrackWAM: Future Distillation (optional, separate training forward)

vision tokens + language instruction           future RGB frames
     + [future queries] + ACT                   (training only)
                 |                                    |
     shared MiniCPM / Qwen backbone           frozen video teacher
                 |                                    |
      future-query hidden states               future DINO targets
                 |                              (optionally cached)
     feature alignment / prediction                   |
                 |                                    |
                 +------------------+-----------------+
                                    |
                       future-distillation loss

Future queries do not enter the ReferTrack QA / action sequence.
```

**Attribution: TrackWAM future-distillation method.** Learned future queries predict future teacher features to provide auxiliary training supervision. The queries and distillation forward are **optional** and do not enter the ReferTrack classification/action prefix in diagram 1. Future frames and teacher targets are used only during training; Refer inference uses neither future queries nor future ground-truth observations. With 256 queries the ordered DINO features can be matched directly; smaller query sets use the alignment head.

Joint training combines target-conditioned trajectory prediction, navigation candidate classification, static QA and optional future distillation:

```text
L_total = beta_nav * L_trajectory + nav_cot_weight * L_cot
        + qa_weight * L_QA + L_future_distill
```

## Real-World Experiments

| Experiment 1 | Experiment 2 |
| :---: | :---: |
| [![Real-world experiment 1](assets/real-world/experiment-1.gif)](https://github.com/f0restma/Trackwam-showcase/raw/refs/heads/main/assets/real-world/experiment-1.mp4) | [![Real-world experiment 2](assets/real-world/experiment-2.gif)](https://github.com/f0restma/Trackwam-showcase/raw/refs/heads/main/assets/real-world/experiment-2.mp4) |
| [Full video](https://github.com/f0restma/Trackwam-showcase/raw/refs/heads/main/assets/real-world/experiment-1.mp4) | [Full video](https://github.com/f0restma/Trackwam-showcase/raw/refs/heads/main/assets/real-world/experiment-2.mp4) |

## Acknowledgements and License

TrackWAM builds on [OpenBMB/MiniCPM-Robot](https://github.com/OpenBMB/MiniCPM-Robot).
The QA / target-selection protocol and TI/TVI/TVBI design adapt
[MedlarTea/referTrack](https://github.com/MedlarTea/referTrack), revision
`80f8529e182c6a5cb6984d8a6b7d3e8cb1f3a588`; these upstream mechanisms are
credited to ReferTrack. Future distillation is the TrackWAM method presented
here. See [NOTICE](NOTICE) and [LICENSE](LICENSE) for retained attribution and
Apache-2.0 terms. Third-party scene, humanoid and model assets retain their
providers' terms; this showcase does not distribute their datasets or weights.
