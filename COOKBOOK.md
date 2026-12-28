
<!-- SPDX-FileCopyrightText: Copyright (c) 2026 NVIDIA CORPORATION & AFFILIATES. All rights reserved.
SPDX-License-Identifier: OpenMDW-1.1 -->

# Cosmora Cookbook

Start with what you want to achieve. This cookbook organizes practical workflows built around NVIDIA Cosmos and the wider Physical AI ecosystem, helping you explore, train, optimize, deploy, and evaluate world models.

**Jump to:** [Inference](#inference) · [Simulation](#simulation) · [Post-training](#post-training) · [Distillation](#distillation) · [Quantization](#quantization) · [Evaluation](#evaluation)

<details>
<summary>Legend: industry and GPU-budget codes</summary>

| Code | Industry | Code | GPU budget |
| :-: | --- | :-: | --- |
| `ANY` | Any industry | `S` | 1 GPU, up to 96 GB |
| `AV` | Autonomous vehicles | `M` | 1 GPU over 96 GB, or 2–8 GPUs |
| `ROB` | Robotics | `L` | 9–64 GPUs |
| `INFRA` | Smart infrastructure | `XL` | More than 64 GPUs |
| `MFG` | Manufacturing and industrial sites | | |
| `AG` | Agriculture | | |
| `MED` | Healthcare | | |

</details>

## Inference

Explore model inference workflows for generation, visual reasoning, action policies, spatial control, and deployment.

| Recipe | Industry | GPU budget |
| --- | :-: | :-: |
| **[Generation][gen]**<br><sub>Text-to-image, text-to-video, image-to-video, video-to-video, with optional audio</sub> | `ANY` | `S` `M` |
| **[Visual Reasoning][reason]**<br><sub>Captioning, VQA, grounding, temporal localization, physical plausibility</sub> | `ANY` `INFRA` | `S` `M` |
| **[Action Policy][action]**<br><sub>Forward dynamics, inverse dynamics, policy</sub> | `AV` `ROB` | `S` |
| **[Transfer][transfer]**<br><sub>Spatial controls: edge, blur, depth, segmentation, world-scenario map, multi-control</sub> | `ANY` `AV` | `S` `M` |
| **[NIM deployment][nim]**<br><sub>Choose a runtime (generation/reasoning), run accelerated inference from one container · [support matrix][nim-matrix]</sub> | `ANY` | `S` `M` |

## Simulation&nbsp;<a href="#simulation"><img src="assets/brand/badge-new.svg" alt="New"></a>

Explore simulation workflows for autonomous driving, robotics, and sim-to-real transfer.

| Recipe | Industry | GPU budget |
| --- | :-: | :-: |
| **[Multi-view multi-sensor driving SDG][transfer-auto]**<br><sub>Fine-tune Cosmos on driving data for multi-view + LiDAR joint generation · [Try example checkpoint][try-transfer-auto]</sub> | `AV` | `L` |
| **[Autoregressive driving simulation][sim-auto]**<br><sub>Build an autoregressive multi-view driving simulator · [Try example checkpoint][try-sim-auto]</sub> | `AV` | `M` |
| **[Autoregressive bimanual simulation][sim-bimanual]**<br><sub>Build an interactive neural simulator for robot policy · [Try example checkpoint][try-bimanual]</sub> | `ROB` | `M` |
| **[Autoregressive sim-to-real transfer][sim-transfer]**<br><sub>Build an autoregressive sim-to-real transfer model · [Try example checkpoint][try-sim-transfer]</sub> | `ROB` | `M` |
| **Surgical simulation**<br><sub>*Coming soon*</sub> | `MED` | |

## Post-training

Adapt supported world models to your datasets, tasks, and applications.

| Recipe | Industry | GPU budget |
| --- | :-: | :-: |
| **[Generation][ft-gen]**<br><sub>Post-train with your captioned video: full SFT or LoRA</sub> | `ANY` | `M` |
| **[Reasoning][ft-reason]**<br><sub>Alignment SFT and physical-plausibility SFT</sub> | `ANY` | `M` |
| **[Action policy][ft-policy]**<br><sub>Post-train a policy, then evaluate it closed-loop: DROID, LIBERO, RoboCasa</sub> | `ROB` | `L` `XL` |
| **[Forward dynamics][ft-fd]**<br><sub>Post-train a forward-dynamics model on DROID</sub> | `ROB` | `M` |
| **Worker safety**<br><sub>*Coming soon* · Flag hazards in industrial video</sub> | `MFG` | `S` |
| **Action Policy (Light)**<br><sub>*Coming soon* · Post-train a LIBERO-10 manipulation policy on one GPU, evaluate it closed-loop</sub> | `ROB` | `M` |

## Distillation

Reduce inference cost and accelerate generation using fewer-step student models.

| Recipe | Industry | GPU budget |
| --- | :-: | :-: |
| **[4-step students][distill]**<br><sub>4-step distillation guide, text-to-image, image-to-video</sub> | `ANY` | `L` |

## Quantization

Explore lower-precision model deployment and optimized inference.

| Recipe | Industry | GPU budget |
| --- | :-: | :-: |
| **[Quantization][quantization]**<br><sub>Static FP8 export and serving: Nano/Super video, Super base and 4-step text-to-image/image-to-video</sub> | `ANY` | `S` `M` |

## Evaluation

Evaluate generation quality, physical consistency, and model reasoning capabilities.

| Benchmarks | Industry | GPU budget |
| --- | :-: | :-: |
| **Generation**<br><sub>[PAI-Bench-G][paibench-g] video · [PAI-Bench-C][paibench-c] controlled video · [PhysicsIQ][physics-iq] physics · [UniGenBench][unigenbench] images · [RBench][rbench] robotics</sub> | `ANY` `ROB` | `M` |
| **Reasoning**<br><sub>[TAR & VANTAGE][vlmevalkit] with VLMEvalKit, on any OpenAI-compatible endpoint</sub> | `INFRA` | `S` |

---

## Explore the upstream resources

[gen]: https://nvda.ws/49eFoNL
[reason]: https://nvda.ws/4jN9eid
[action]: https://nvda.ws/3Y3Bzs3
[transfer]: https://nvda.ws/4B9RkMt
[nim]: https://nvda.ws/3W4aNzd
[nim-matrix]: https://nvda.ws/3U5M3G0
[quantization]: https://nvda.ws/4zcsEl5
[transfer-auto]: https://nvda.ws/4eDpIqn
[try-transfer-auto]: https://nvda.ws/4feDm3n
[sim-auto]: https://nvda.ws/4CaY524
[try-sim-auto]: https://nvda.ws/3XgUuzq
[sim-bimanual]: https://nvda.ws/4t3wkE9
[try-bimanual]: https://nvda.ws/4BdGpS9
[sim-transfer]: https://nvda.ws/4j1EsAB
[try-sim-transfer]: https://nvda.ws/4zQJshL
[ft-gen]: https://nvda.ws/4idFCsq
[ft-reason]: https://nvda.ws/4zCYwji
[ft-policy]: https://nvda.ws/4yAmivs
[ft-fd]: https://nvda.ws/4jA1AIw
[distill]: https://nvda.ws/487r6O2
[paibench-g]: https://nvda.ws/4jCX8ai
[paibench-c]: https://nvda.ws/3WaXpcJ
[physics-iq]: https://nvda.ws/3VOBs31
[unigenbench]: https://nvda.ws/4ACcEun
[rbench]: https://nvda.ws/3WmyAup
[vlmevalkit]: https://nvda.ws/3Xu4uW8

## Attribution and Licensing

Cosmora is an independently maintained community project built upon NVIDIA Cosmos. It is not an official NVIDIA product and is not developed, sponsored, or endorsed by NVIDIA.

The recipes, models, model materials, and technical implementations referenced in this cookbook retain their respective upstream ownership and licensing terms.

NVIDIA Cosmos Model Materials are subject to the applicable **OpenMDW-1.1** license. Preserve the original NVIDIA copyright notices, SPDX identifiers, and license terms when redistributing covered materials.

Third-party projects, datasets, software, and assets may have separate licensing requirements. Always review the terms of the respective upstream resources before use or redistribution.
