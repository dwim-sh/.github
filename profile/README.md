<div align="center">
  <img src="https://dwim.sh/hero.png" width="200" alt="dwim logo: a small robot sitting cross-legged, eyes closed, at peace">

# dwim

**A coding agent that runs on your own GPU.**

The agent, the model, and the engine that runs it, in one Rust program:
no API key, no server, and nothing leaves your machine.

[GitHub](https://github.com/dwim-sh/dwim) · [Website](https://dwim.sh/)

[![Model: Inkling-2-Mini](https://img.shields.io/badge/Model-Inkling--2--Mini-3ec98a)](https://huggingface.co/unsloth/Inkling-2-Mini-GGUF)
[![Model: Inkling-2-Small](https://img.shields.io/badge/Model-Inkling--2--Small-3ec98a)](https://openrouter.ai/thinkingmachines/inkling-2-small)
[![Model: Qwen4-35B-A3B](https://img.shields.io/badge/Model-Qwen4--35B--A3B-3ec98a)](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF)
[![Model: Qwen4 Max](https://img.shields.io/badge/Model-Qwen4--Max-3ec98a)](https://openrouter.ai/qwen/qwen4-max)

</div>

## Getting started

Install the latest release:

```console
curl -fsSL https://dwim.sh/install.sh | sh
```

Or the latest development version:

```console
cargo install --git https://github.com/dwim-sh/dwim
```

Then run `dwim` in a project directory.

The model (17.6 GB) is downloaded on first use. `dwim "what changed in the
last commit?"` answers one thing and exits.

- **A real coding agent.** A shell where the model runs commands, reads their
  output, and keeps going until the task is done. It follows your project's
  `AGENTS.md`.
- **Inkling-2-Mini.** 26 billion parameters with 3.4 billion active, in
  17.6 GB at four bits, on a machine with 32 GiB of memory or more,
  decoding several tokens at a time with the drafter its file ships.
- **Its own inference engine.** No llama.cpp. Metal, CUDA or Vulkan, and a
  CPU reference the GPU kernels are tested against.

MIT licensed · [github.com/dwim-sh/dwim](https://github.com/dwim-sh/dwim)
