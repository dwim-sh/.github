<div align="center">
  <img src="https://dwim.sh/hero.png" width="200" alt="dwim logo: a small robot sitting cross-legged, eyes closed, at peace">

# dwim

**A coding agent that runs on your own GPU.**

The agent, the model, and the engine that runs it, in one Rust program:
no API key, no server, and nothing leaves your machine.

[GitHub](https://github.com/dwim-sh/dwim) · [Model: Qwen3.8-27B](https://huggingface.co/Qwen/Qwen3.8-27B) · [Website](https://dwim.sh/)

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

The model (16 GB) is downloaded on first use. `dwim "what changed in the
last commit?"` answers one thing and exits.

- **A real coding agent.** A shell where the model runs commands, reads their
  output, and keeps going until the task is done. It follows your project's
  `AGENTS.md`.
- **Qwen3.8-27B.** At four bits, 16 GB, on a machine with 32 GiB of memory
  or more, decoding several tokens at a time with the drafter its file
  ships.
- **Its own inference engine.** No llama.cpp, no CUDA. Metal on macOS, Vulkan
  everywhere else, and a CPU reference the GPU kernels are tested against.

MIT licensed · [github.com/dwim-sh/dwim](https://github.com/dwim-sh/dwim)
