
# AGENTS.md — Cosmora

This is the landing repository for Cosmora: the README, the [model reference](docs/reference/models.md), the [Cosmora Cookbook](COOKBOOK.md), and the [Cosmora Developer Index](DEVELOPER_INDEX.md).

Cosmora organizes resources, documentation, and workflows for exploring world foundation models and Physical AI, building upon NVIDIA Cosmos and the wider ecosystem.

For generation, reasoning, transfer, NIM, action, or simulation inference, start in [skills/](skills/) and open the matching `SKILL.md`. Cosmos 3 evaluation recipes live in `evaluation/cosmos3/`.

The post-training and quantization entries in the cookbook lead to [NVIDIA Cosmos Framework](https://nvda.ws/4zRE0Md), which also provides the runtime and environment setup.

## Where things go

- Find inference skills in `skills/<name>/`. The matching entries under `.agents/skills/` (Codex) and `.claude/skills/` (Claude Code) are relative symlinks to that directory.
- Model facts (sizes, inputs, outputs, generation settings) belong in `docs/reference/models.md`.
- The recipe catalog is `COOKBOOK.md`.
- Use the [Cosmora Developer Index](DEVELOPER_INDEX.md) to discover tools, datasets, and research for building world models with NVIDIA Cosmos or your own models. Browse Data, Train, Accelerate, Deploy, or Dataset highlights.
- Follow the links in the Developer Index to upstream documentation for model support, setup, and licensing terms.
- Keep Cosmora-specific implementations, integrations, and documentation clearly distinguishable from upstream NVIDIA components.

## Keep in sync

- The example-checkpoint table appears in both `README.md` (Models) and `docs/reference/models.md` (Family). Change its rows in both files in the same commit.
- `COOKBOOK.md`: one short name per recipe; industry tags (`ANY`, `AV`, `ROB`, `INFRA`, `MFG`, `AG`, `MED`) and GPU-budget tags (`S`, `M`, `L`, `XL`) only from its legend; each URL once, in the link block at the bottom.
- README "What's New" entries go newest first, as `- **[Mon YYYY]** …`.
- Preserve upstream model identifiers, API names, environment variables, checkpoint names, and technical paths unless a documented compatibility requirement calls for a change.
- Retain NVIDIA copyright notices, SPDX identifiers, and applicable OpenMDW-1.1 licensing terms when working with covered NVIDIA materials.
- Do not imply that Cosmora is developed, sponsored, or endorsed by NVIDIA.

## Links

- Link files in this repository with relative paths.
- A link to a branch (`/blob/<branch>/…`) breaks once the branch is merged and deleted.
- Prefer stable upstream documentation and repository links for external resources.

## Pull requests

- Target `main`, keep one logical change per pull request, and describe what changed and why.
- Identify whether a contribution modifies original Cosmora code, upstream NVIDIA material, or third-party components.
- Preserve relevant attribution and licensing information in every contribution.
- Include testing or validation details when applicable.
