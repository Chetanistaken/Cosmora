
<!-- ============================================================
     HERO
     ============================================================ -->
<div align="center">

<img alt="Cosmora" src="assets/brand/cosmos-logo.png" width="274">

# Cosmora

### World Foundation Models for Physical AI

**One model family that sees, reasons, simulates, and acts.**

[![Upstream](https://img.shields.io/badge/Upstream-NVIDIA%20Cosmos-76b900?logo=nvidia&logoColor=white)](https://github.com/NVIDIA/cosmos)
[![Models](https://img.shields.io/badge/-Cosmos%203%20models-ffd21e?logo=huggingface&logoColor=white&labelColor=555)](https://huggingface.co/collections/nvidia/cosmos3)
[![Paper](https://img.shields.io/badge/-Technical%20Report-76b900?logo=arxiv&logoColor=white&labelColor=555)](https://research.nvidia.com/labs/cosmos-lab/cosmos3/technical-report.pdf)
[![License](https://img.shields.io/badge/License-OpenMDW--1.1-blue)](https://openmdw.ai/license/1-1/)

[**Try it in your browser**](https://build.nvidia.com/nvidia/cosmos3-nano-reasoner) · [**Quickstart**](#generate-your-first-video) · [**Find your path**](#find-your-path) · [**Model Family**](#models) · [**Cookbook**](COOKBOOK.md)

</div>

---

## About Cosmora

Cosmora is an open-source project built upon NVIDIA Cosmos, exploring the capabilities of world foundation models and Physical AI.

Our focus is on understanding, generating, and simulating realistic physical environments through advanced AI models.

Cosmora brings together technologies and resources for:

- Physical AI and world foundation models
- Synthetic data generation
- Robotics and autonomous systems
- Physics-aware video generation
- World understanding and reasoning
- Real-world environment simulation

Cosmora builds on the NVIDIA Cosmos ecosystem, retaining attribution to its upstream foundations while providing a distinct project identity.

## Demonstrations

<table>
  <tr>
    <td align="center" width="33%">
      <img src="assets/demos/physics_newton_cradle.gif" alt="Physics-aware generation: Newton's cradle">
      <sub><a href="https://nvda.ws/4zTb4mt"><b>Physics-aware generation</b></a><br>A Newton's cradle in motion: momentum transfer rendered with physical fidelity.</sub>
    </td>
    <td align="center" width="33%">
      <img src="assets/demos/transfer_worldscenario.gif" alt="World-scenario transfer">
      <sub><a href="https://nvda.ws/4B2YFxi"><b>World Scenario Transfer</b></a><br>Transforming control layouts into photorealistic driving videos.</sub>
    </td>
    <td align="center" width="33%">
      <img src="assets/demos/policy_screwdriver.gif" alt="Robot manipulation task">
      <sub><a href="https://nvda.ws/4B8JWRl"><b>Robot Action Policies</b></a><br>Robotic manipulation through natural-language instructions.</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="33%">
      <img src="assets/demos/driving_sim_falling_rocks.gif" alt="Autonomous driving simulation">
      <sub><a href="https://nvda.ws/4zTb4mt"><b>Simulation</b></a><br>Synthetic data and simulation for autonomous driving.</sub>
    </td>
    <td align="center" width="33%">
      <img src="assets/demos/fd_egocentric_repair_poses.gif" alt="Action-conditioned world model">
      <sub><a href="https://nvda.ws/3Y3BXH1"><b>Action-conditioned World Models</b></a><br>Forward dynamics from camera observations and hand poses.</sub>
    </td>
    <td align="center" width="33%">
      <img src="assets/demos/reasoner_driving_hazard.gif" alt="World reasoning">
      <sub><a href="https://nvda.ws/4AhsSsp"><b>World Reasoning</b></a><br>Anticipating hazards and interpreting complex real-world scenarios.</sub>
    </td>
  </tr>
</table>

---

## What's New

The following upstream NVIDIA Cosmos releases and resources are tracked by Cosmora.

- **[Oct 2026]** Interactive World Simulation with Cosmos for Physical AI: [Examples](https://huggingface.co/collections/nvidia/cosmos3-examples) · [Cookbook](COOKBOOK.md#simulation) · [Technical Report](https://research.nvidia.com/labs/cosmos-lab/cosmos-simulation/technical-report.pdf).
- **[Jul 2026]** Cosmos3-Edge released, introducing a 4B model tier for on-device deployment.
- **[May 2026]** Cosmos 3 released: [Hugging Face Collection](https://huggingface.co/collections/nvidia/cosmos3) · [Technical Report](https://research.nvidia.com/labs/cosmos-lab/cosmos3/technical-report.pdf).

## What Powers Cosmora?

Cosmora is built upon the NVIDIA Cosmos platform, an ecosystem for developing Physical AI applications across robotics, autonomous vehicles, smart infrastructure, manufacturing, healthcare, and agriculture.

### Cosmos 3: World Foundation Models

Cosmos 3 is a family of omnimodal world models built on a unified Mixture-of-Transformers architecture.

It features two primary model capabilities:

| Model | Inputs | Outputs | Applications |
|---|---|---|---|
| **Reasoner** | Text, vision | Text | World understanding, grounding, task planning, embodied reasoning |
| **Generator** | Text, vision, audio, action | Vision, audio, action | World simulation, future prediction, synthetic data, policy learning |

Cosmora provides an organized entry point to these technologies, their documentation, models, and practical workflows.

## Find Your Path

<table>
  <tr><th align="left" width="46%">I want to...</th><th align="left" width="42%">Explore</th><th align="left">Time</th></tr>
  <tr><td><b>See it work</b> - zero installation</td><td><a href="https://build.nvidia.com/nvidia/cosmos3-nano">Video generation</a>, <a href="https://build.nvidia.com/nvidia/cosmos3-nano-reasoner">visual reasoning</a></td><td>1 min</td></tr>
  <tr><td><b>Generate my first video</b></td><td><a href="#generate-your-first-video">Quickstart</a></td><td>10 min</td></tr>
  <tr><td><b>Run model inference</b></td><td><a href="COOKBOOK.md#inference">Inference recipes</a></td><td>10 min</td></tr>
  <tr><td><b>Serve an API</b></td><td><a href="https://nvda.ws/4hUq6Tm">Serving guide</a></td><td>30 min</td></tr>
  <tr><td><b>Train on custom data</b></td><td><a href="COOKBOOK.md#post-training">Post-training and distillation</a></td><td>Hours</td></tr>
  <tr><td><b>Explore notebooks</b></td><td><a href="COOKBOOK.md">Cookbook</a></td><td>Browse</td></tr>
  <tr><td><b>Evaluate models</b></td><td><a href="https://nvda.ws/4AGwXXC">Evaluation suites</a></td><td>Hours</td></tr>
  <tr><td><b>Check performance</b></td><td><a href="docs/reference/inference_benchmarks.md">Benchmarks</a></td><td>Browse</td></tr>
</table>

## Generate Your First Video

Cosmora uses NVIDIA Cosmos models through the supported inference ecosystem.

Before running the code, request access to [nvidia/Cosmos-1.0-Guardrail](https://huggingface.co/nvidia/Cosmos-1.0-Guardrail) and accept its access conditions.

Once access is granted, authenticate using a Hugging Face read token from the same account.

### 1. Environment Setup

```bash
uv venv --python 3.13 --seed --managed-python && source .venv/bin/activate

uv pip install --torch-backend=auto \
  "diffusers @ git+https://github.com/huggingface/diffusers.git" \
  accelerate av cosmos_guardrail huggingface_hub imageio imageio-ffmpeg \
  torch torchvision transformers

uvx hf@latest auth login
```

### 2. Generate a Video

```python
import torch
from diffusers import Cosmos3OmniPipeline
from diffusers.utils import export_to_video

pipe = Cosmos3OmniPipeline.from_pretrained(
    "nvidia/Cosmos3-Nano",
    torch_dtype=torch.bfloat16,
    device_map="cuda"
)

video = pipe(
    prompt="A mobile robot navigates a warehouse aisle and stops at a shelf."
).video

export_to_video(video, "first_video.mp4", fps=24)
```

The first run downloads the model checkpoint. The Cosmos3-Nano model contains 16B parameters and requires substantial GPU resources.

For additional generation options, image and audio modes, and other backends, see the [audiovisual cookbooks](https://nvda.ws/49eFoNL) and [environment setup guide](https://nvda.ws/4hUq6Tm).

## Models

Cosmos 3 provides three base models for different deployment requirements.

| Base Model | Size | Hardware | Best For |
|---|---|---|---|
| [Cosmos3-Super](https://huggingface.co/nvidia/Cosmos3-Super) | 64B | H200 / B200 / GB200 | Highest-quality generation and synthetic data |
| [Cosmos3-Nano](https://huggingface.co/nvidia/Cosmos3-Nano) | 16B | RTX Pro 6000 / H100 / B200 | Balanced performance and quality |
| [Cosmos3-Edge](https://huggingface.co/nvidia/Cosmos3-Edge) | 4B | Jetson AGX Orin / Thor / RTX Pro 6000 | Edge deployment and real-time applications |

### FP8 Checkpoints

- [Cosmos3-Nano-FP8](https://huggingface.co/nvidia/Cosmos3-Nano-FP8)
- [Cosmos3-Super-FP8](https://huggingface.co/nvidia/Cosmos3-Super-FP8)

FP8 reduces model weight storage. Activation precision depends on the serving backend and exported runtime configuration.

### Example Checkpoints

The following are upstream NVIDIA post-trained examples.

| Example Checkpoint | Base | Application |
|---|---|---|
| [Cosmos3-Nano-Sim-Auto](https://huggingface.co/nvidia/Cosmos3-Nano-Sim-Auto) | Nano | Closed-loop driving simulation |
| [Cosmos3-Nano-Transfer-Auto](https://huggingface.co/nvidia/Cosmos3-Nano-Transfer-Auto) | Nano | Multi-view driving synthetic data |
| [Cosmos3-Nano-Sim-Bimanual](https://huggingface.co/nvidia/Cosmos3-Nano-Sim-Bimanual) | Nano | Interactive robot policy simulation |
| [Cosmos3-Nano-Sim-Transfer](https://huggingface.co/nvidia/Cosmos3-Nano-Sim-Transfer) | Nano | Depth, segmentation, edge and blur transfer |
| [Cosmos3-Super-Text2Image](https://huggingface.co/nvidia/Cosmos3-Super-Text2Image) | Super | Text-to-image generation |
| [Cosmos3-Super-Text2Image-4Step](https://huggingface.co/nvidia/Cosmos3-Super-Text2Image-4Step) | Super | Accelerated text-to-image generation |
| [Cosmos3-Super-Image2Video](https://huggingface.co/nvidia/Cosmos3-Super-Image2Video) | Super | Image-to-video generation |
| [Cosmos3-Super-Image2Video-4Step](https://huggingface.co/nvidia/Cosmos3-Super-Image2Video-4Step) | Super | Accelerated image-to-video generation |
| [Cosmos3-Nano-Policy-DROID](https://huggingface.co/nvidia/Cosmos3-Nano-Policy-DROID) | Nano | DROID robot policy |
| [Cosmos3-Edge-Policy-DROID](https://huggingface.co/nvidia/Cosmos3-Edge-Policy-DROID) | Edge | Edge-deployable DROID robot policy |

For full input/output specifications, generation settings, and supported action embodiments, see the [model reference](docs/reference/models.md).

## Platform Ecosystem

Cosmora builds upon and connects to the wider NVIDIA Cosmos ecosystem.

| Project | Purpose |
|---|---|
| **Cosmora** | This project: an organized entry point to Physical AI and world models |
| [NVIDIA Cosmos](https://github.com/NVIDIA/cosmos) | Upstream world foundation models and resources |
| [Cosmos Framework](https://nvda.ws/4zRE0Md) | Model training, optimization, SFT, LoRA, distillation and RL |
| [Cosmos Curator](https://github.com/NVIDIA/cosmos-curator) | Distributed data curation, annotation, filtering and deduplication |
| [Cosmos Evaluator](https://github.com/NVIDIA/cosmos-evaluator) | Automated evaluation of generation and reasoning outputs |

Supported inference ecosystems include Diffusers, Transformers, vLLM, vLLM-Omni, SGLang, TensorRT-LLM, and NIM.

See the [environment setup guide](https://nvda.ws/4hUq6Tm) for backend instructions.

## Community & Contributions

We welcome developers, researchers, students, and Physical AI enthusiasts interested in exploring and improving this project.

- **Questions and ideas:** GitHub Discussions.
- **Bugs and issues:** GitHub Issues.
- **Documentation:** Help improve guides and examples.
- **Contributions:** Submit pull requests with clear descriptions of your changes.

For upstream NVIDIA Cosmos development and contributions, visit [NVIDIA/cosmos](https://github.com/NVIDIA/cosmos).

## Limitations & Safety

World foundation models can produce artifacts in long, high-resolution, or physically complex outputs, including temporal inconsistencies, object morphing, and physically implausible dynamics.

Safety-critical applications require additional testing, validation, and system-level safety analysis.

Cosmos generation workflows include guardrails by default. Refer to the [environment setup guide](https://nvda.ws/4hUq6Tm) for details.

## Citation

If you use the underlying Cosmos 3 research, please cite the original NVIDIA research:

```bibtex
@techreport{nvidia2026cosmos3,
  title  = {Cosmos 3: Omnimodal World Models for physical AI},
  author = {{NVIDIA Cosmos Team}},
  year   = {2026},
  url    = {https://research.nvidia.com/labs/cosmos-lab/cosmos3/technical-report.pdf}
}
```

## License & Attribution

Cosmora preserves the licensing and attribution requirements of its upstream NVIDIA Cosmos materials.

The upstream source code and models are released under the [OpenMDW-1.1 License](https://openmdw.ai/license/1-1/).

When redistributing applicable Model Materials, retain the license agreement and all relevant copyright and origin notices.

This project may include or download third-party open-source software. Each dependency may have its own licensing conditions. Review the applicable licenses before use or redistribution.

**Upstream project:** [NVIDIA/cosmos](https://github.com/NVIDIA/cosmos)

**License:** [OpenMDW-1.1](https://openmdw.ai/license/1-1/)

---

<div align="center">

**Cosmora — Exploring the World Through AI.**

Built upon the NVIDIA Cosmos ecosystem.

</div>
