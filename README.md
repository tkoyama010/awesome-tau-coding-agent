# Awesome Tau Coding Agent ![Awesome](https://awesome.re/badge.svg)

> A curated list of awesome stuff related to Tau, the small, readable coding agent from Hugging Face.

Tau is a terminal coding agent written in Python. It is split into three
readable layers — `tau_ai`, `tau_agent` and `tau_coding` — so it works both as a
daily tool and as a teaching example of how coding agents are built.

This list is a collection of tools, projects, images, and resources conforming to the [Awesome Manifesto](https://github.com/sindresorhus/awesome/blob/main/awesome.md)

Contributions _very welcome_ but first see [Contributing](CONTRIBUTING.md).

## Contents

- [Community](#community)
- [Documentation](#documentation)
- [Extensions](#extensions)
- [Learning](#learning)
- [Official](#official)
- [Ports and alternative frontends](#ports-and-alternative-frontends)
- [Related Topics](#related-topics)

## Community

- [Tau Discord](https://link.alejandro-ao.com/tau-discord) - Community chat for questions, extensions, and roadmap discussion.

## Documentation

- [Architecture overview](https://twotimespi.dev/internals/architecture/) - How `tau_coding`, `tau_agent`, and `tau_ai` fit together.
- [CLI reference](https://twotimespi.dev/reference/cli/) - Every flag and subcommand, including print mode and `--cwd`.
- [Concepts](https://twotimespi.dev/concepts/) - Sessions, events, tools, and context in Tau's own vocabulary.
- [Configuration reference](https://twotimespi.dev/reference/configuration/) - Settings files, `~/.tau/catalog.toml`, and project overrides.
- [Custom frontends](https://twotimespi.dev/internals/custom-frontend/) - Drive the harness from your own UI instead of the built-in TUI.
- [Extensions guide](https://twotimespi.dev/guides/extensions/) - Write, install, and trust Python extensions.
- [RPC reference](https://twotimespi.dev/reference/rpc/) - Talk to a Tau session over JSON-RPC.
- [Skills and prompts](https://twotimespi.dev/guides/skills-and-prompts/) - Reusable skills and prompt templates.
- [The agent loop & events](https://twotimespi.dev/internals/agent-loop/) - The turn loop and the typed event stream that everything renders from.
- [Themes](https://twotimespi.dev/guides/themes/) - Custom TUI themes.

## Extensions

- [Tau example extensions](https://github.com/huggingface/tau/tree/main/examples/extensions) - Official samples for tools, hooks, permission gates, and sidebar status.
- [tau-rtk](https://github.com/tkoyama010/tau-rtk) - RTK extension for Tau coding agent — rewrites bash commands for token savings.
- [tau-web-access](https://github.com/tkoyama010/tau-web-access) - Web search and content extraction extension for Tau coding agent.

## Learning

- [Introducing Tau: An Educational Coding Agent](https://www.youtube.com/watch?v=4ItFgQI2NOM) - Hugging Face walkthrough of what Tau is and why it exists.
- [Tau — All the Agents](https://alltheagents.org/agents/tau/) - Profile of Tau with layer breakdown and release history.
- [Tau: The Open-Source Agent You Read Like a Textbook](https://kondasamy.com/blog/2026/tau-coding-agent-architecture-dissection/) - Architecture dissection of the three-layer split.
- [tau-coding-agent source analysis](https://github.com/zjyHeart/tau-coding-agent-source-analysis) - Chinese source-code architecture analysis of Tau.

## Official

- [Tau](https://github.com/huggingface/tau) - The coding agent itself: source, issues, and the phase-by-phase build journal in `dev-notes/`.
- [Tau on PyPI](https://pypi.org/project/tau/) - The `tau` package, installable with `uv tool install tau`.
- [Tau on conda-forge](https://github.com/conda-forge/tau-ai-feedstock) - conda-forge feedstock; the conda package is still named `tau-ai`.
- [Tau website](https://twotimespi.dev/) - Documentation, guides, and installers.
- [Roadmap](https://github.com/huggingface/tau/issues/1) - Implementation roadmap tracked in a single issue.

## Ports and alternative frontends

- [omega](https://github.com/EndoTheDev/omega) - Self-hosted AI agent platform in Go that started as a Pi/Tau port.
- [tau.nvim](https://github.com/emilpriver/tau.nvim) - Native LLM coding agent built for Neovim.
- [tau-agent](https://github.com/vercel-labs/tau-agent) - Coding agent demo built on `vercel-labs/ai-python`.
- [taurlm](https://github.com/alangeb/taurlm) - Tau-style coding agent reduced to a Python REPL with no tool calling.
- [taurust](https://github.com/biggs-100/taurust) - Rust port of the Tau coding agent with a gentle-shell terminal experience.
- [Unknown6656/tau-coding-agent](https://github.com/Unknown6656/tau-coding-agent) - Small script to run a coding agent inside an isolated container.

## Related Topics

- [Aider](https://github.com/Aider-AI/aider) - AI pair programming in your terminal.
- [Claude Code](https://github.com/anthropics/claude-code) - Anthropic's terminal coding agent.
- [Codex CLI](https://github.com/openai/codex) - OpenAI's local coding agent.
- [Gemini CLI](https://github.com/google-gemini/gemini-cli) - Google's open-source terminal agent.
- [Goose](https://github.com/block/goose) - Open-source, extensible AI agent that runs locally.
- [OpenCode](https://github.com/sst/opencode) - Open-source terminal coding agent.
- [Pi](https://github.com/badlogic/pi-mono) - The minimalist coding agent Tau is a Python port of.
- [τ-bench](https://github.com/sierra-research/tau-bench) - Benchmark for tool-agent-user interaction; unrelated to Tau despite the shared name.
- [τ²-bench environment](https://huggingface.co/docs/openenv/environments/tau2) - The τ²-bench customer-service environment on Hugging Face.
